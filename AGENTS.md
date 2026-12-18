# AGENTS.md — context for AI agents working in this repo

## What this repo is

`chaitanya1731/guides` — published engineering guides at
**https://chaitanya1731.github.io/guides/**. One directory per project, each containing a single
`README.md` deep-dive written from a **present-tense architecture/documentation point of view**
(what the feature is, how it works, flows, diagrams, verification — not a history of how it was
built or how the design evolved).

Check out at `~/Projects/guides`, branch `main`, remote `origin` = `git@github.com:chaitanya1731/guides.git`.

## Layout

```
guides/                          (main — sources only, no HTML committed)
├── AGENTS.md                    # this file
├── build.sh                     # renders Markdown → self-contained index.html (marked + mermaid via CDN)
├── .github/workflows/pages.yml  # on every push to main: build → publish to gh-pages
├── README.md                    # repo readme; ALSO the guide-index table (keep in sync manually)
└── <project>/
    └── README.md                # the guide (source of truth; Mermaid renders inline on GitHub)
```

`gh-pages` (generated, never edited by hand) is served by GitHub Pages. A push to `main` goes live
in ~1 minute; verify with `curl -s https://chaitanya1731.github.io/guides/<project>/`.

## Adding / editing a guide

1. Edit or create `<project>/README.md`.
2. If new, add a row to the table in the root `README.md` (the landing-page cards are generated
   automatically by `build.sh`; the README table is not).
3. Preview locally: `./build.sh <project>` then open `<project>/index.html` (git-ignored).
4. Commit and push to `main`. CI publishes; no manual step.

### Guide structure conventions (match existing guides)

- Title: `# <Project> — <one-line what it is>`
- First line under the title: a `>` blockquote one-sentence blurb (the landing page card uses it).
- **Few top-level sections (4–6)** — a reader should get the point in ~5 minutes. Typical shape:
  What it is → Architecture (Mermaid diagram + component table) → How a request flows (sequence
  diagram) → Key model/rules → Verification (setup commands + checks + troubleshooting table)
  → References (relative links to companion guides, upstream repos).
- Diagrams are **Mermaid only** — no images. Keep 2–3 per guide max.
- Write for a technical reader who doesn't know the project; plain language, real commands and
  header/table values, no internal ticket chatter, no "we did / later we changed" narrative.

## Git rules (strict — the upstream repos enforce DCO)

- Every commit ends with `Signed-off-by: Chaitanya Kulkarni <chkulkar@redhat.com>` (use
  `git commit -s`). **Never** add Claude/Anthropic attribution trailers (`Co-Authored-By:`) or
  "Generated with" lines.
- One logical change = one clean commit; amend (`git commit --amend -s`) or squash instead of
  stacking fixup commits. Force-push with `--force-with-lease` after amending.
- Push to `origin main` directly (this repo is the user's own; no PR flow).

## Existing guides

| Directory | Topic |
|---|---|
| `maas-consumer-portal/` | MaaS consumer portal OIDC + OpenShift sign-in on the MaaS gateway |
| `models-as-a-service/` | MaaS platform control plane (Gateway API, Kuadrant, KServe) |
| `ai-gateway-payload-processing/` | Envoy ext_proc plugins for LLM traffic (IPP) |
| `odh-konflux-central/` | Konflux CI/CD for ODH/RHOAI and how MaaS integration tests run |

## Source material for MaaS topics

Deep research notes live in `~/Projects/ai-gateway-controller/.cursor/data/ai-grid/` (numbered
plans, analysis, demo guides, `00-START-HERE.md` is the handoff index). They contain history,
decisions and gotchas — distil into the present-tense guide format; don't copy the narrative.

## Verification before done

- `./build.sh` runs clean and the new/changed `index.html` builds.
- After push: `curl -s -o /dev/null -w "%{http_code}" https://chaitanya1731.github.io/guides/<project>/`
  → 200, and the landing page shows the card.
