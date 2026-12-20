# Queue: Claude (PC) — Run B, tiny-studio-loops

Owner: Claude Code on PC. Reviewer: Codex on Mac (see [codex-mac.md](codex-mac.md)).
Contract: [`docs/contract.md`](../contract.md). Product spec: [`SPEC.md`](../../SPEC.md).

| PR | Stage | Branch | Status |
|----|-------|--------|--------|
| #1 | Stage 1: written contract + queue files | `docs/contract` | **Open, waiting for Codex review** |
| #2 | Stage 2: implementation | `feat/app` (planned) | Not started (blocked on PR #1 merge) |

---

## PR #1: Stage 1 contract

Status: open, waiting for review.

- [x] Read `SPEC.md` and `.github/workflows/pages.yml` (only files in this repo)
- [x] `docs/contract.md`: architecture & static Pages deployment (no build step, relative paths, subpath `/tiny-studio-loops/`, service worker, namespaced `localStorage`)
- [x] State machine: gating `NAV-1..15`, phases & edit locks, revisits, Start Over, schema v1 + migration rules `VER-1..5`
- [x] Engines, card catalog, 20-day budget math, S/M/L sizing, dependencies, required set, ordering, cut list, commit & build-run invariants (`BUD-*`, `ORD-*`, `CUT-*`, `COMMIT-*`, `BUILD-*`)
- [x] Runner and Collector mechanics, constants, controls, level editors, 2-player hot-seat, 10-level pack, saving, cut effects table (§6)
- [x] Greybox vs styled looks (§7)
- [x] Problem catalog, M8 self-playtest, 3 testers, M11 fixes (§8)
- [x] Mobile/a11y invariants (§9), Web Speech & Web Audio (§10), store card & launch (§11)
- [x] Test plan with IDs: unit / static / e2e / viewport (§14)
- [x] Queue files (this one and `codex-mac.md`)
- [ ] Codex review done (see `codex-mac.md`)
- [ ] Review comments addressed in follow-up commits on `docs/contract`
- [ ] Merged to `main`

## PR #2: Stage 2 implementation

Status: not started. Starts after PR #1 is merged. Every item below links to contract IDs; tests carry those IDs in their names.

- [ ] Scaffold per §2.2 (`index.html`, `src/`, `styles/`, `sw.js`, `manifest.webmanifest`, `package.json` without `build`)
- [ ] State: schema, validator, store with injected storage, migrations, corrupt/future-version handling (`STATE-*`, `VER-*`, `PER-*`)
- [ ] Router + timeline + gating + phases + Start Over (`NAV-*`)
- [ ] Milestones M1–M6 screens and validators (§5)
- [ ] Cards, board, budget, ordering, cut list, build run (§4)
- [ ] Game sim: Runner + Collector, fixed timestep, collisions, controls (touch + keyboard) (§6)
- [ ] Greybox and styled renderers, parts kit, palettes, backgrounds (§7)
- [ ] M8 self-playtest, M9 art board + before/after, M10 testers, M11 fixes + store card + launch (§5, §8, §11)
- [ ] Speech and audio wrappers with fallbacks (§10)
- [ ] Mobile layout & a11y (§9)
- [ ] Offline service worker (§2.3)
- [ ] Unit tests §14.1 green
- [ ] Static tests §14.2 green
- [ ] E2E tests §14.3 green on webkit-iphone and chromium-iphone
- [ ] Viewport tests §14.4 green at 360 / 390 / 430
- [ ] Manual iPhone Safari playthrough noted in PR description
- [ ] Codex review done, comments addressed
- [ ] Merged to `main`; Pages deploy checked at `https://ctrlaltshel.github.io/tiny-studio-loops/`

## Log

- 2026-12-20: PR #1 opened with contract and queue files.
