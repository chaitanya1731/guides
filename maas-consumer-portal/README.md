# MaaS Consumer Portal — OIDC & OpenShift Sign-In

> How browser users sign in to the Models-as-a-Service (MaaS) consumer portal — via their company's
> identity broker (OIDC) or the cluster's OpenShift login — served directly from the MaaS gateway.

## What this feature is

The MaaS consumer portal is the dashboard where a tenant's users sign in, see the models their
subscription grants, and mint the API key they use for inference.

This feature serves that portal **from the MaaS gateway itself** and gives it a real sign-in
experience. Portal visitors have no OpenShift or Kubernetes accounts — they have corporate SSO,
federated through a customer-run identity broker (Keycloak is the reference). The gateway therefore
authenticates browser users via **OIDC against that broker**, with **OpenShift sign-in** as the
mode for tenants that don't configure one. No passwords are stored or handled by MaaS, and no
Kubernetes identity is created for a portal user — the session is a secure cookie.

The whole stack is deployed and managed by `ai-gateway-controller`: two inputs (a DSC toggle and
the `AITenant` OIDC config) produce the proxy, routes, auth policies, and TLS. Flipping either
toggle tears it all down.

## Architecture

```mermaid
flowchart TB
    subgraph browser["🏢 User's browser"]
        B["Visits https://maas.&lt;domain&gt;/maas-portal"]
    end

    subgraph ocp["OpenShift"]
        R["OpenShift Route\nmaas-gateway-route\n(single public entry, TLS passthrough)"]
        subgraph gwns["MaaS gateway namespace"]
            GW["Envoy Gateway\n(Gateway API)"]
            AUTH["Authorino (Kuadrant AuthPolicy)\nverifies the session cookie"]
            IPP["Payload processing\next_proc (bypassed\non portal routes)"]
        end
        subgraph infra["Infra namespace"]
            KAP["kube-auth-proxy\n(oauth2-proxy fork)\n/oauth2/sign-in · callback · auth"]
            REDIS[("Optional Redis\nserver-side sessions")]
        end
        subgraph apps["Applications namespace"]
            AIGC["ai-gateway-controller\nowns the full lifecycle"]
            PORTAL["maas-portal\n(UI + Core-BFF, :8443 TLS)"]
        end
        subgraph ten["ai-tenants namespace"]
            AIT["AITenant CR\nspec.oidc · consumerPortal"]
        end
        API["maas-api\nAPI keys · subscriptions"]
        BROKER["Identity broker (Keycloak)\ncustomer-run, federates\ncorporate IdPs"]
    end

    B --> R --> GW
    GW --> AUTH
    AUTH -- "cookie check:\nGET /oauth2/auth" --> KAP
    GW -- "/maas-portal/*" --> PORTAL
    GW -- "/maas-api/*" --> API
    KAP -.-> REDIS
    KAP <--> BROKER
    PORTAL -- "BFF calls maas-api with\nthe user's token" --> GW
    AIGC -.->|"renders + watches"| KAP
    AIGC -.->|"routes · AuthPolicies\nNetworkPolicy · TLS"| GW
    AIGC <--> AIT
```

| Component | Role |
|---|---|
| **MaaS gateway** (Envoy, Gateway API) | Serves the portal at `/maas-portal` and the OAuth endpoints at `/oauth2` — the only public entry. |
| **kube-auth-proxy** | oauth2-proxy fork; runs the browser OIDC login against the broker, mints and validates the session cookie `_maas_consumer_proxy`. |
| **Authorino (Kuadrant AuthPolicy)** | The portal's security guard. Validates the cookie by calling the proxy, then injects verified identity headers. |
| **maas-portal (UI + Core-BFF)** | The dashboard. The BFF calls maas-api with the user's token — no BFF change was needed. |
| **ai-gateway-controller** | Deploys and reconciles everything in the middle; tears it down when disabled. |
| **Identity broker (Keycloak)** | Customer-owned. MaaS trusts exactly one issuer per tenant. |
| **maas-api** | Never validates JWTs or sees passwords. It trusts only the gateway. |

Sign-in mode is chosen per tenant by the AITenant: `spec.oidc` present → OIDC; absent → OpenShift.

## How a request flows

First visit through an established session:

```mermaid
sequenceDiagram
    autonumber
    participant U as Browser
    participant G as MaaS gateway (Envoy)
    participant A as Authorino (AuthPolicy)
    participant P as kube-auth-proxy
    participant K as Identity broker (Keycloak)
    participant B as maas-portal BFF
    participant M as maas-api

    U->>G: GET /maas-portal
    G->>A: auth check (no cookie, no bearer)
    A-->>U: 302 → /oauth2/start?rd=/maas-portal
    U->>K: broker login page — user enters corporate credentials
    K-->>U: 302 → /oauth2/callback?code=…
    U->>P: GET /oauth2/callback
    P->>K: exchange code (+ client secret)
    K-->>P: ID token + access token
    P-->>U: Set-Cookie: _maas_consumer_proxy (secure, HttpOnly)
    U->>G: GET /maas-portal (with cookie)
    G->>A: auth check (cookie present)
    A->>P: GET /oauth2/auth (forwards the cookie)
    P-->>A: 200 OK + identity (user, email, groups, token)
    A-->>G: allow + inject trusted identity headers
    G->>B: GET /maas-portal/ (+ headers, client copies stripped)
    B->>G: BFF calls maas-api (Bearer = user's access token)
    G->>M: request with verified identity
    M-->>U: dashboard data (models, API keys, usage)
```

Key points:

- **MaaS never handles passwords** — the login dance (steps 4–7) is entirely between the browser,
  the proxy, and the broker.
- **The cookie is the session** — Authorino validates it on every request by asking the proxy. No
  ServiceAccount is created for the user.
- **Logout** — `https://<host>/oauth2/sign_out` ends both the portal session and the broker session.
- In **OpenShift mode**, the same dance runs against the cluster's OAuth server (the controller
  registers an OAuthClient per tenant); everything downstream is identical.

## Identity and security model

After successful validation, Authorino **strips any client-supplied copies** and injects these
headers, which travel only from the gateway to the portal BFF:

| Header | Meaning |
|---|---|
| `x-maas-username` | Verified user identity (email) |
| `x-maas-group` | Verified groups (`system:authenticated` prepended) |
| `x-maas-org-id` / `x-maas-org-name` / `x-maas-roles` | Org claims (absent → `""` / `[]`) |
| `x-auth-request-user` / `x-auth-request-email` | oauth2-proxy-style identity |
| `x-forwarded-access-token` | The verified token — what the BFF uses to call maas-api |
| `x-maas-tenant` | Which AITenant's portal the request hit |

The tokens must satisfy a strict contract: `aud: maas-api`, `token_use: access`, flat `groups` /
`org_id` / `org_name` / `roles` claims. Tokens minted for anything else are rejected.

This extends MaaS's core trust rule:

> **maas-api never validates credentials and never trusts client-supplied identity headers.**
> Identity is verified exactly once, at the gateway, which strips client copies of `X-MaaS-*`
> headers and injects only verified ones. A NetworkPolicy ensures only the gateway can reach
> maas-api, so the headers can't be forged.

The portal is **additive** — the gateway keeps its existing authentication priority for API paths
(API key → OIDC JWT → OpenShift TokenReview), and browser-session auth applies only to the portal
routes.

## Verification

Setup is two toggles and one config:

```bash
# 1. Turn on the portal UI (DSC)
oc patch dsc/default-dsc --type=merge -p '
spec:
  components:
    dashboard:
      maasPortal:
        managementState: Managed'

# 2. Point the tenant at the broker (AITenant)
oc -n ai-tenants patch aitenant models-as-a-service --type=merge -p '
spec:
  oidc:
    issuerUrl: https://keycloak.apps.<domain>/realms/<realm>
    clientId: maas-consumer-portal
    clientSecretRef:
      name: my-portal-client       # Secret in the tenant namespace
      key: client-secret
    audience: maas-api
    accessTokenPurposeClaim: token_use
    accessTokenPurpose: access'
```

The broker client needs: client authentication **on**, standard flow **on**, redirect URI exactly
`https://<gateway-host>/oauth2/callback`, and claim mappers for `aud` (`maas-api`),
`token_use=access`, and `groups`.

Then verify the whole flow with curl and a browser:

```bash
HOST=$(oc get route maas-gateway-route -n openshift-ingress -o jsonpath='{.spec.host}')

# Not signed in → redirected to sign-in, never the UI
curl -k -o /dev/null -w "%{http_code} -> %{redirect_url}\n" https://$HOST/maas-portal
# → 302 -> https://$HOST/oauth2/start?rd=%2Fmaas-portal

# API-key auth still works with the portal live
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name":"demo"}' https://$HOST/maas-api/v1/api_keys        # → 201

# Forged identity headers never survive
curl -o /dev/null -w "%{http_code}\n" https://$HOST/v1/models \
  -H 'x-maas-username: attacker'                                 # → 401
```

In the browser: sign in at `https://$HOST/maas-portal`, confirm the dashboard loads, then in
DevTools check *Application → Cookies* for `_maas_consumer_proxy` ("this one cookie IS the
session") and any request's headers for the injected `x-maas-*` identity. Sign out at
`/oauth2/sign_out` and confirm the portal is back to a 302.

| Symptom | Fix |
|---|---|
| Infinite redirect at the broker | Redirect URI mismatch — must be exactly `https://<host>/oauth2/callback` |
| Dashboard 500s after login | Contract mappers missing on the broker client (`aud`, `token_use`, `groups`) |
| Proxy crashloops | Wrong client secret — check the controller log for a credentials retry |
| Browser cert warning | The gateway must serve TLS with a valid cert |

The feature is also covered by e2e tests in the `/group-test-oidc` CI lane: headless login,
redirect targets, signed-in access, logout, SSO-then-API-key on a model path, and OpenShift
sign-in mode.

## References

- Code: [ai-gateway-controller](https://github.com/opendatahub-io/ai-gateway-controller)
  (`pkg/consumerportal`), [models-as-a-service](https://github.com/opendatahub-io/models-as-a-service)
- ADRs: MS-0006/MS-0007 (identity contract & gateway layout) —
  [opendatahub-io/architecture-decision-records](https://github.com/opendatahub-io/architecture-decision-records)
- Customer-facing quickstart:
  [gist](https://gist.github.com/chaitanya1731/46466bad6071e434fe6ba4bec2a7ec69)
- Companion guides: [Models as a Service](../models-as-a-service/) ·
  [AI Gateway Payload Processing](../ai-gateway-payload-processing/)
