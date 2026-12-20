# Tiny Studio — Behavior & Architecture Contract (v1)

Status: **Stage 1 contract** (PR #1). Stage 2 (PR #2) implements this contract and its test plan.
Source of truth for product intent: [`SPEC.md`](../SPEC.md). Deployment: [`.github/workflows/pages.yml`](../.github/workflows/pages.yml).

Conventions:

- **MUST / MUST NOT / SHOULD / MAY** are used in the RFC 2119 sense.
- Every rule has an ID (e.g. `ARCH-3`). Tests in §14 reference these IDs.
- Where SPEC.md says numbers are "proposed", this contract fixes them. Values this contract adds that SPEC.md does not state are marked **(contract-proposed)**; they are tuning knobs and may change after the first real playthrough, but only by editing this file in the same PR as the code change.
- "Kid" = the player of Tiny Studio (age 7–9). "Game" = the kid's game assembled from their plan. "App" = Tiny Studio itself.
- All sizes in CSS px. On iPhone, 1 CSS px = 1 pt, so "60px" satisfies the SPEC's "at least 60pt".

---

## 1. Scope

In scope (v1 web prototype): the 11-milestone studio flow, the task board/budget/cut list, two playable game templates (Runner, Collector) in a greybox and a styled look, three simulated testers, a store card and launch, read-aloud, sound cues, offline use, one saved project in `localStorage`.

Out of scope (SPEC.md "Out of scope"): other game types, free drawing or importing pictures, real code, online play, sharing/exporting games, cloud sync, more than one saved project, other languages, native apps, teacher/parent dashboard, accounts, ads, analytics.

- `SCOPE-1` The app MUST NOT make any network request other than fetching its own same-origin static files. No CDNs, web fonts from other origins, analytics, telemetry, or ads.
- `SCOPE-2` The app MUST NOT ask for or store any personal information (no accounts, no email, no real names beyond what the kid types into free-text game fields, which never leave the device).
- `SCOPE-3` All gameplay and studio logic MUST be deterministic: no `Math.random()` in logic modules. Any variety (remix levels, tester notes) is derived from project state.

---

## 2. Architecture & static deployment

### 2.1 Deployment target

The site is deployed by `.github/workflows/pages.yml` on every push to `main`. That workflow:

1. If `package.json` exists **and** has a `scripts.build` entry, runs `npm ci || npm install`, `npm run build`, and publishes `dist/` or `build/`.
2. Otherwise publishes the repository root as-is via `rsync`, excluding `.git`, `.github`, `node_modules`, `_site`, and adds `.nojekyll`.

The site is served at `https://ctrlaltshel.github.io/tiny-studio-loops/` (a **subpath**).

- `ARCH-1` Tiny Studio is a **plain static site with no build step**. `package.json` (needed for tests) MUST NOT define `scripts.build`. The repo root is the published site. (Rationale: path 2 above; zero toolchain risk on Pages.)
- `ARCH-2` `pages.yml` MUST NOT be modified by Stage 2. A separate test workflow MAY be added under `.github/workflows/` but is not required.
- `ARCH-3` Every URL the app references (scripts, styles, manifest, icons, service worker, `fetch`, `import`) MUST be **relative** (`./src/main.js`, `src/...`, `../`). No URL may start with `/` or contain a scheme/host. This keeps the app working at `/tiny-studio-loops/`, at `/`, and from `file://`-like local servers.
- `ARCH-4` Routing MUST be hash-based (`#/home`, `#/m/1` … `#/m/11`, `#/play`). The app MUST never rely on the server for any path other than `index.html` and the static files, so reloads on any route never 404.
- `ARCH-5` Since `.nojekyll` is added, file and directory names MAY start with `_`, but SHOULD NOT (to keep `file://` and other hosts happy).
- `ARCH-6` Files published that are not part of the app (`SPEC.md`, `docs/`, `tests/`, `package.json`) are harmless and allowed. The app MUST NOT load them.

### 2.2 File layout (normative for Stage 2)

```
index.html                 # single page; <script type="module" src="./src/main.js">
manifest.webmanifest       # start_url "./", scope "./", display "standalone"
sw.js                      # service worker at repo root (scope = ./)
styles/app.css
icons/icon.svg             # plus apple-touch-icon.png (180x180) SHOULD exist
src/main.js                # boot: load state, register SW, mount router
src/content/*.js           # static data: engines, cards, catalog, glossary, starter levels, testers, palettes, sounds
src/logic/*.js             # PURE modules (no DOM, no window): cards, board, budget, gating, validate, assemble, testers, storecard
src/state/schema.js        # defaults, validator
src/state/migrate.js       # migrations map
src/state/store.js         # load/save/reset; injected storage (window.localStorage in browser)
src/game/*.js              # sim (pure, fixed timestep), runner.js, collector.js, render-grey.js, render-styled.js, input.js
src/platform/speech.js     # Web Speech wrapper (injected speechSynthesis)
src/platform/audio.js      # Web Audio wrapper (injected AudioContext ctor)
src/ui/*.js                # screens, timeline, board, wireframe editor, level editor, dialogs
tests/unit/*.test.mjs      # node:test
tests/static/*.test.mjs    # node:test
tests/e2e/*.spec.mjs       # @playwright/test
tests/serve.mjs            # static server that mounts the repo at /tiny-studio-loops/
package.json               # "type": "module"; scripts: test, test:unit, test:static, test:e2e, serve. NO build.
```

- `ARCH-7` Modules under `src/logic/`, `src/content/`, `src/state/` (except the storage binding) and the simulation parts of `src/game/` MUST be importable in Node ≥ 20 without a DOM. Platform objects (storage, speechSynthesis, AudioContext, clock) are injected.
- `ARCH-8` No inline `<script>` blocks and no `eval`. A `<meta http-equiv="Content-Security-Policy">` SHOULD restrict `default-src 'self'; img-src 'self' data: blob:; style-src 'self'; media-src 'self' data: blob:`.
- `ARCH-9` Total shipped app payload (index, src, styles, icons, manifest, sw) SHOULD be < 500 KB uncompressed. No image assets are required for art: all art is drawn procedurally on Canvas.

### 2.3 Offline support

- `OFF-1` `index.html` registers `./sw.js` via `navigator.serviceWorker.register('./sw.js')` when `'serviceWorker' in navigator` and the page is served over http(s). Registration failures MUST be caught and ignored (app still works online).
- `OFF-2` `sw.js` precaches an explicit list `PRECACHE` of every app file (relative URLs, including `./` and `./index.html`) into a cache named `tiny-studio-loops-v<APP_VERSION>` on `install`, and on `activate` deletes **only** caches whose names start with `tiny-studio-loops-` and differ from the current one. (Other apps on the shared `ctrlaltshel.github.io` origin MUST NOT be affected.)
- `OFF-3` Fetch strategy: same-origin GET → cache-first, falling back to network; navigation requests that miss → cached `./index.html`. Non-GET and cross-origin requests are not intercepted.
- `OFF-4` `APP_VERSION` is a single constant shared by `src/main.js` and `sw.js` (string literal duplicated, checked equal by a static test). Every release that changes any precached file MUST bump it.
- `OFF-5` After one successful online load, the whole app (all milestones, the game, speech if the OS provides offline voices, sound) MUST work with the network off.

### 2.4 Persistence keys

The origin `ctrlaltshel.github.io` is shared by every Pages site of the account, so all keys are namespaced:

| Key | Contents | Cleared by Start Over |
|-----|----------|-----------------------|
| `tiny-studio-loops:project` | the one saved project (JSON, §3.6) | yes |
| `tiny-studio-loops:gamesave` | the kid's game's own save (only if the Saving card was built, §6.10) | yes |
| `tiny-studio-loops:settings` | `{ "readAloud": bool, "sound": bool }` | **no** |
| `tiny-studio-loops:project.corrupt` | last unreadable project raw string (for recovery) | yes |

- `PER-1` The app MUST NOT read or write any key outside the `tiny-studio-loops:` prefix.
- `PER-2` The project is saved synchronously after every state-changing action (no debounce longer than 250 ms, and always flushed on `pagehide`/`visibilitychange→hidden`).
- `PER-3` If `localStorage` is unavailable or throws (quota, private mode), the app keeps working with in-memory state and shows a persistent, read-aloud-able banner: "Saving is off in this browser, so your project will be gone if you close this page."

---

## 3. State model, state machine & navigation

### 3.1 Milestones

| # | Id | Name | Board phase |
|---|----|------|-------------|
| 1 | `m1` | Big idea | — |
| 2 | `m2` | Requirements | — |
| 3 | `m3` | Pick an engine | — |
| 4 | `m4` | Characters | — |
| 5 | `m5` | Moves and levels | — |
| 6 | `m6` | UI wireframe | — |
| 7 | `m7` | Plan and build the greybox | board `greybox` |
| 8 | `m8` | Self-playtest | — |
| 9 | `m9` | Art and sound pass | board `art` |
| 10 | `m10` | Outside playtest | — |
| 11 | `m11` | Fix and launch | board `fixes` |

### 3.2 Milestone status & gating

Each milestone has a stored flag `finished[n]` (the kid pressed **Finish milestone** while its validator passed) and a computed `valid[n] = validate_n(state)` (§5 per-milestone validators).

- `NAV-1` `done(n) := finished[n] && valid[n]`.
- `NAV-2` `unlocked(n) := n == 1 || (done(1) && … && done(n−1))`. A milestone that is not unlocked is **locked**.
- `NAV-3` Timeline status shown per milestone: **done** (filled block, check mark), **current** (the lowest-numbered unlocked milestone that is not done; exactly one, or none after launch), **open** (unlocked, not done, not current — only possible when an earlier edit invalidated it), **locked** (lock icon).
- `NAV-4` The **Finish milestone** button is enabled iff `valid[n]` and the milestone is editable (§3.3). When disabled, it is still focusable/tappable and tapping it reads aloud and shows the list of unmet requirements (plain sentences).
- `NAV-5` Tapping a locked milestone or navigating to its hash shows/reads "Finish milestone *k* first." (k = lowest not-done milestone) and routes to `#/home`. Locked routes never render their screen.
- `NAV-6` Pressing Finish on milestone n sets `finished[n] = true` and routes to the timeline (`#/home`) where milestone n animates to done and n+1 becomes current. (Exception: M7/M9/M11 "finish" happens at the end of their build, §4.8.)
- `NAV-7` The kid can open any unlocked milestone at any time (revisit). Done milestones show their saved choices.

### 3.3 Project phases and edit locks

`state.phase` advances only forward:

| Phase | Entered when | Editable milestones | Read-only milestones |
|-------|--------------|--------------------|----------------------|
| `planning` | new project | M1–M7 (board not committed) | — |
| `greyboxBuilt` | M7 build committed | M8 | M1–M7 |
| `artBuilt` | M9 build committed | M10 | M1–M9 |
| `fixesBuilt` | M11 fix build committed | M11 store card | M1–M10, M11 board |
| `launched` | Launch confirmed | none | all |

- `NAV-8` Read-only milestones render their content with inputs disabled and a line: "This is already built. Real studios don't change built work for free." (no Finish button). The game is playable from `#/play` in every phase from `greyboxBuilt` on.
- `NAV-9` While M8 is editable but M9 has been opened (still `greyboxBuilt`), M8 stays editable until the M9 build is committed.
- `NAV-10` Edits in `planning` phase to a done milestone are allowed. After every edit the app recomputes all `valid[n]`. Any later milestone whose validator now fails becomes **open** (its `finished` flag is kept, its data is kept where still meaningful), and everything after it becomes locked by `NAV-2` until it is re-finished. Specific downstream effects:
  - **M1 game type change** is destructive: a confirm dialog ("Changing the game type starts your plan over from Requirements. Your pitch stays.") — on confirm, `m2`…`m7` data reset to defaults, `finished[2..11] = false`. Cancel leaves everything unchanged.
  - M1 pitch/audience edits: no downstream effect.
  - M2 edits: M3 stays done (engine kept; spec-sheet fit recomputed). Board cards are regenerated (§4.3); kid sizes, cuts and order are preserved by card id. A card that becomes **must** is automatically un-cut, with a notice.
  - M3 engine change: board regenerated (engine/BIY cards change); kid sizes preserved.
  - M4 edits: board regenerated (labels/names). M5 validity rechecked (e.g. layout rules).
  - M5 move list or level edits: M6 is rechecked (every listed move needs a placed button); board regenerated (level true sizes follow difficulty).
  - M6 edits: no downstream effect besides the in-game HUD layout.
- `NAV-11` From the M7 board, the kid can jump to M2 ("Change requirements") or M3 ("Change engine"). After editing and re-finishing, M7 resumes with the board preserved.

### 3.4 Start Over

- `NAV-12` **Start Over** is available from the app menu in every phase and on the "newer version" / corrupt-data notices.
- `NAV-13` It requires a two-step confirm: dialog "Start over? Your whole project will be erased. This can't be undone." with buttons **Keep my project** (default focus) and **Erase and start over**.
- `NAV-14` On confirm: remove `tiny-studio-loops:project`, `tiny-studio-loops:gamesave`, `tiny-studio-loops:project.corrupt`; keep `settings`; stop any running game, speech and music; set state to the default new project; route to `#/m/1`. On cancel: no change at all.

### 3.5 Glossary (first-appearance definitions)

- `NAV-15` Each term below, on the first screen where it appears, is shown with its one-line meaning (inline callout) and the meaning is included in the read-aloud. `state.seenTerms` records shown terms; later appearances show the term without the callout (a tappable ⓘ chip ≥60×60 MAY re-show it).

| Term | First at | One plain line |
|------|----------|----------------|
| pitch | M1 | A pitch is one sentence that tells someone what your game is. |
| requirements | M2 | Requirements are the list of things your game has to do. |
| must-have | M2 | A must-have is something the game can't ship without. |
| nice-to-have | M2 | A nice-to-have would be great, but the game still works without it. |
| scope | M2 | Scope is everything you've decided to build. |
| engine | M3 | An engine is the tool that does the hard parts of running a game. |
| spec sheet | M3 | A spec sheet lists what a tool can and can't do. |
| spec | M5 | A spec is a complete list, so nobody has to guess. |
| milestone | M1 (timeline) | A milestone is one big step on the way to finishing. |
| wireframe | M6 | A wireframe is a plan of a screen made with plain boxes. |
| budget | M7 | A budget is how much you can spend. Here you spend days. |
| estimate | M7 | An estimate is your best guess of how long something takes. |
| dependency | M7 | A dependency is a task that has to be done before another one can start. |
| cut list | M7 | The cut list holds things that won't be in this version. |
| greybox | M7 | A greybox is the game made with plain grey shapes, so you can test it first. |
| playtest | M8 | A playtest is when someone plays the game to find what's wrong. |
| bug | M10 | A bug is something in the game that doesn't work the way it should. |
| launch | M11 | Launch means putting your game out for players. |

### 3.6 Project schema (`schemaVersion: 1`)

```js
{
  schemaVersion: 1,
  appVersion: "1.0.0",
  createdAt: "<ISO>", updatedAt: "<ISO>",
  phase: "planning" | "greyboxBuilt" | "artBuilt" | "fixesBuilt" | "launched",
  finished: { m1: false, …, m11: false },
  seenTerms: [ "pitch", … ],
  m1: { gameType: null | "runner" | "collector", pitch: "", audience: null | "<preset id>" | { custom: "<text>" } },
  m2: { features: { jumping: null|"must"|"nice", twoPlayers: …, tenLevels: …, music: …, saving: … } },
  m3: { engine: null | "sparkplug" | "blockyard" | "atlas", reason: null | "<preset id>" | { custom: "<text>" } },
  m4: {
    hero:        { name: "Hero",  speed: null|0|1|2, size: null|0|1|2, lives: null|2|3|4 },
    hazard:      { name: "Spike", speed: null|0|1|2, size: null|0|1|2, patrol: null|"horizontal"|"vertical" /* collector only */ },
    collectible: { name: "Star",  size: null|0|1|2, points: null|1|5|10 }
  },
  m5: {
    moves: { duck: false, dash: false },          // runner optional moves; collector uses { dash }. Core/auto moves are implied (§6.3)
    levels: [ Level, Level, Level ]               // exactly 3, see §6.6/§6.7 Level shape
  },
  m6: { placements: { "<elementId>": { zone: "hud"|"controls", col: int, row: int, size: "small"|"normal"|"wide" } } },
  boards: {
    greybox: Board, art: Board, fixes: Board
  },
  m8: { sessionsPlayed: int, log: [ { issueId: "<catalog id>"|"other", text?: "<custom>", decision: "fix"|"leave" } ] },
  m9: { design: { palette, heroParts: { body, eyes, accessory }, hazardLook, collectibleLook, background, tune, sounds: { collect, hit, win } } },
  m10: { notes: [ { id, testerId, kind: "problem"|"wish"|"praise", ref, decision: null|"fixNow"|"waits"|"saveForUpdate"|"skip" } ] },
  m11: { store: { name: "", pitch: "", screenshot: null|"start"|"action"|"finish" } },
  tuning: [ { fixId: "<problem id>", source: "m8"|"m11" } ],   // applied in order (§8.4)
  launchedAt: null | "<ISO>"
}

Board = {
  sizes: { "<cardId>": 1|2|3 },                 // kid estimates (S/M/L)
  order: [ "<cardId>", … ],                     // kid order (normalized, §4.5)
  cuts:  { "<cardId>": "notMustHave"|"costsTooMuch"|"saveForUpdate"|"notNeeded" },
  committed: false,
  result: null | { spentBefore: int, entries: [ { cardId, planned, actual, startDay, endDay, outcome: "built"|"cutOverflow" } ], spentAfter: int }
}
```

- `STATE-1` Card definitions are **derived** from state by a pure function `deriveCards(state, phase)` (§4.3); only kid inputs (sizes, order, cuts) and committed results are stored.
- `STATE-2` A committed board's `result` is immutable. `spent = Σ actual over all built entries of all committed boards` (M8 fixes cost 0).
- `STATE-3` The stored state passes `validateSchema(state)` (types, enums, ranges) after every action; a test fuzzes action sequences against this (§14).

### 3.7 Loading, versioning & migration

- `VER-1` On boot: read `tiny-studio-loops:project`. Missing → new default project. 
- `VER-2` Unparseable JSON or `validateSchema` failure after migration → copy the raw string to `tiny-studio-loops:project.corrupt`, start a new default project, and show a notice "We couldn't open your saved project, so we started a new one." (The raw copy is overwritten only by a later corrupt load.)
- `VER-3` `schemaVersion < CURRENT` → apply `migrations[v]` (pure `state_v → state_v+1`) in sequence, validate, save. Every schema bump MUST add a migration and a fixture test.
- `VER-4` `schemaVersion > CURRENT` (saved by a newer app) → do NOT overwrite storage. Show "This project was made by a newer Tiny Studio. Reload to update, or start over." with **Reload** and **Start Over** buttons only.
- `VER-5` Missing `schemaVersion` is treated as corrupt (`VER-2`).

---

## 4. Engines, cards, budget, dependencies & cut list

### 4.1 Budget

- `BUD-1` The project budget is **20 days**, displayed as 20 day blocks (two rows of 10 at 390px), filled by spent days and outlined for planned days on the current board.
- `BUD-2` **Invariant:** `spent ≤ 20` at all times, across M7, M9 and M11. `daysLeft = 20 − spent`.
- `BUD-3` Kid sizes: **S = 1, M = 2, L = 3** days. Every non-engine card MUST be sized by the kid before its board can be committed ("Kids size every task card themselves").
- `BUD-4` Each non-engine card has a fixed hidden **true size** ∈ {1,2,3} (tables below), revealed card-by-card during the build.
- `BUD-5` Engine cards (setup, build-it-yourself) have a **printed cost** visible on the card; they are not kid-sized and their true cost equals the printed cost.
- `BUD-6` **Atlas surcharge:** if the engine is Atlas, every non-engine card (greybox, art, fix) costs +1 day, both planned and actual. Atlas setup is 3 and carries no surcharge.
- `BUD-7` `planned(card) = engineCard ? printed : kidSize + surcharge`; `actual(card) = engineCard ? printed : trueSize + surcharge`.
- `BUD-8` M8 self-playtest fixes cost 0 days (greybox changes are cheap tuning). M11 fixes cost days like any card.

### 4.2 Engines

Anything not listed as missing is built in.

| Engine | Setup | Built in | Build-it-yourself (BIY) cards, printed cost |
|--------|-------|----------|----------------------------------------------|
| **Sparkplug** | 1 | side view, gravity, jumping, scrolling, music, ≤5 levels | `biy.twoPlayers` 2 players +3 · `biy.saving` saving +2 · `biy.manyLevels` more than 5 levels +2 *(contract-proposed)* · `biy.topDown` top-down grid & collecting +3 *(contract-proposed; only for Collector)* |
| **Blockyard** | 1 | top-down grid, collecting, level editor, 2 players on one device, saving, ≤20 levels | `biy.gravity` gravity & jumping +4 · `biy.music` music +1 · `biy.sideScroll` side view & scrolling +3 *(contract-proposed; only for Runner)* |
| **Atlas** | 3 | everything | none; every non-engine card +1 day |

- `ENG-1` A BIY card exists on the board iff at least one **included** (not cut) card needs it (needs-map below). BIY cards cannot be cut directly ("This card is here because *X* needs it. Cut *X* instead."); they are auto-cut with reason `notNeeded` when nothing included needs them, and auto-restored when something does.
- `ENG-2` BIY needs-map: `biy.twoPlayers ← feat.twoPlayers`; `biy.saving ← feat.saving`; `biy.manyLevels ← feat.tenLevels`; `biy.topDown ← char.hero` (collector on Sparkplug); `biy.gravity ← move.jump` (runner on Blockyard) and `move.hop` (collector on Blockyard); `biy.music ← feat.music`; `biy.sideScroll ← char.hero` (runner on Blockyard).
- `ENG-3` M3 shows the three spec sheets side by side, each with a per-must-have fit row (✓ built in / "+N days, adds a card") and totals: *extra days for your must-haves* and *extra days for everything*. Choosing any engine is allowed; a poor fit never blocks the kid.
- `ENG-4` M3 requires a reason: one of the presets `coversMustHaves` ("It has my must-haves built in"), `fastest` ("It builds fastest"), `hasEverything` ("It has everything, just in case"), `fitsGameType` ("It fits my game type"), or a custom reason (3–80 chars).
- `ENG-5` Engine fit sanity (worst-case required set, see `BUD-9`): core only (hardest Level 1, no optional must-haves): Sparkplug-Runner 9 days; Blockyard-Collector 9; Blockyard-Runner 16; Sparkplug-Collector 12; Atlas-Runner 15; Atlas-Collector 16 (19 with Hop as a must-have). A unit test asserts these bounds so the core game always fits 20 days.

### 4.3 Card catalog

`deriveCards(state, phase)` returns, for each card: `id, phase, kind, label, deps[], class, trueSize | printed`. **Class** is `core` (game can't run without it; never cuttable), `must` (from an M2 must-have; cuttable only by changing M2), or `optional`.

**Greybox board (M7)** — Runner (R) / Collector (C):

| Card id | Label (kid sees) | Exists when | Class | True size | Deps |
|---------|------------------|-------------|-------|-----------|------|
| `eng.setup` | Set up *Engine* | always | core | printed 1/1/3 | — |
| `biy.*` | per §4.2 | per `ENG-1` | inherits highest class of its needers | printed | `eng.setup` |
| `char.hero` | Hero: *name* | always | core | 2 | `eng.setup`, view BIY if any |
| `char.hazard` | R: Obstacle: *name* / C: Enemy: *name* | always | optional | R 1 / C 2 | `eng.setup`, view BIY if any |
| `char.collectible` | Collectible: *name* | always | R optional / C **core** | 1 | `eng.setup`, view BIY if any |
| `move.jump` | Jump | R | core | 2 | `char.hero`, `biy.gravity` if any |
| `move.duck` | Duck | R, if listed in M5 | optional | 1 | `char.hero` |
| `move.walk` | Walk | C | core | 1 | `char.hero` |
| `move.hop` | Hop | C | must if `jumping=must`, else optional | 2 | `char.hero`, `biy.gravity` if any |
| `move.dash` | Dash | if listed in M5 | optional | R 2 / C 1 | `char.hero` |
| `level.1` | Level 1 (*difficulty*) | always | core | easy 1 / medium 2 / hard 3 | every core/must move card |
| `level.2` | Level 2 | always | optional | by difficulty | `level.1` |
| `level.3` | Level 3 | always | optional | by difficulty | `level.2` |
| `ui.moveButtons` | Move buttons | always | core | 1 | R `move.jump` / C `move.walk` |
| `ui.score` | Score | always | optional | 1 | `char.collectible` |
| `ui.lives` | Lives | always | optional | 1 | R `char.hazard` / C `eng.setup` (timer can cost lives) |
| `ui.pause` | Pause button | always | optional | 1 | `eng.setup` |
| `feat.twoPlayers` | 2 players | always | per M2 | 2 | `char.hero`, `biy.twoPlayers` if any |
| `feat.tenLevels` | 10 levels | always | per M2 | 3 | `level.1`, `biy.manyLevels` if any |
| `feat.saving` | Saving | always | per M2 | 1 | `level.1`, `biy.saving` if any |
| `feat.music` | Music | always | per M2 | 1 | `eng.setup`, `biy.music` if any |

(For Runner, `jumping` is locked to must in M2 and maps to the core `move.jump`; §5.2.)

**Art board (M9)** (all optional; all implicitly depend on M8 being done — the board shows "waits on Self-playtest ✓"):

| Card id | Label | True size | Deps | Exists/needed when |
|---------|-------|-----------|------|--------------------|
| `art.palette` | Color palette | 1 | — | always |
| `art.hero` | Hero parts | 2 | `art.palette`, built `char.hero` | always |
| `art.hazard` | *Hazard* look | 1 | `art.palette`, built `char.hazard` | hazard built, else auto-cut `notNeeded` ("waits on *Obstacle*, which was cut") |
| `art.collectible` | *Collectible* look | 1 | `art.palette`, built `char.collectible` | collectible built, else auto-cut `notNeeded` |
| `art.background` | Background | 2 | `art.palette` | always |
| `sound.collect` | Collect sound | 1 | built `char.collectible` | collectible built, else `notNeeded` |
| `sound.hit` | Hit sound | 1 | built `char.hazard` | hazard built, else `notNeeded` |
| `sound.win` | Level-complete sound | 1 | built `level.1` | always |

**Fix board (M11)**: one card `fix.<problemId>` per M10 problem note marked **Fix now** (deduplicated). All optional, deps `eng.setup` only. True sizes in §8.4.

- `CARD-1` `deriveCards` is pure and total; card ids are stable across regenerations (sizes/cuts/order keyed by id survive edits).
- `CARD-2` Labels use the kid's names from M4 (e.g. "Obstacle: Spike").

### 4.4 Required set

- `BUD-9` `R(phase) = closure(core ∪ must)` under deps (included BIY cards needed by R are in R). R cards are uncuttable. Tapping cut on an R card shows: core → "The game can't run without this."; must → "This is a must-have. To cut it, change your requirements in Milestone 2." with a **Go to Requirements** button (only in `planning`); a non-must card pulled into R → "*Must-have X* needs this."

### 4.5 Ordering

- `ORD-1` The board order is a list of all included cards. A valid order satisfies: (a) every card comes after all its included deps; (b) every R card comes before every non-R card; (c) `eng.setup` is first.
- `ORD-2` The kid reorders with **Move up** / **Move down** buttons (≥60×60) per card (drag MAY be added). A move that would break `ORD-1` is refused: the order is unchanged and a plain reason is shown and read: "*Level 2* waits on *Level 1*, so it can't go first." / "Must-haves get built first, so the game works even if time runs out."
- `ORD-3` `normalizeOrder(stored, cards)` produces a valid order: a stable topological sort with R-before-non-R, using the stored order as priority; new cards are placed at the earliest valid position after their deps within their group. The initial order is the catalog order normalized.
- `ORD-4` A waiting card shows "Waits on: *A*, *B*" listing its unbuilt deps.

### 4.6 Cut list

- `CUT-1` Cutting a card moves it to **Not this version** with a kid-chosen reason: `notMustHave` "Not a must-have", `costsTooMuch` "Costs too much", `saveForUpdate` "Save for an update". (`notNeeded` is system-only.)
- `CUT-2` Cutting a card whose included dependents exist shows a confirm listing them ("Cutting *Level 2* also cuts *Level 3*.") and cuts them all with the same reason. If any dependent is in R, the cut is refused (`BUD-9`).
- `CUT-3` **Bring back** (only before commit) restores a card and any cut deps it needs (confirm listing them).
- `CUT-4` Cut state only changes before the board is committed, except automatic `cutOverflow` during a build (`BUILD-3`).
- `CUT-5` A cut card is really gone from the game (§6.11). Cuts with reason `saveForUpdate` are listed on the store card under "Coming in an update".

### 4.7 Commit preconditions

The **Build it!** button on a board is enabled iff all hold, otherwise it lists what's missing:

- `COMMIT-1` Every included non-engine card is sized.
- `COMMIT-2` Order is valid (`ORD-1`).
- `COMMIT-3` `Σ planned(included) ≤ daysLeft` — shown as "Plan: *P* of *L* days left". If over: "Your plan is *N* days over. Cut cards or change sizes."
- `COMMIT-4` (greybox only) `Σ actual(R) ≤ daysLeft`. If not: "Even your must-haves won't fit in 20 days with *Engine*. Change your requirements (Milestone 2) or your engine (Milestone 3)." with buttons to both. The message never reveals individual true sizes.
- `COMMIT-5` If `daysLeft == 0` on the art or fix board, the board shows "No days left." and a single action **Move everything to Not this version** (reason `costsTooMuch`), after which an empty board may be committed.
- `COMMIT-6` Commit is confirmed ("Start the build? Once it starts, you can't change this board.") and is irreversible.

### 4.8 Build run (day by day)

- `BUILD-1` Cards build sequentially in order. For each included card: if `spent + actual(card) > 20` → `BUILD-3`; else `startDay = spent + 1`, `endDay = spent + actual`, `spent += actual`, outcome `built`.
- `BUILD-2` Each card shows its result vs the kid's estimate: "On time", "*N* day(s) late", or "*N* day(s) early" (`actual − planned`). Late days visibly push later cards along the day blocks.
- `BUILD-3` **Overflow:** the card (necessarily non-R, by `ORD-1(b)` + `COMMIT-4`) is not built: outcome `cutOverflow`, it and its not-yet-built dependents get cut reason `costsTooMuch`, and a dialog says "Out of days! *X* needs *N* days but only *M* are left, so it goes to Not this version." The build continues with the next card (which may still fit).
- `BUILD-4` Animation: one day block per 500 ms (100 ms with `prefers-reduced-motion` → instant); a **Skip to the end** button. The result is computed up front by the pure `runBuild(board, cards, spentBefore)` and only displayed progressively; closing the app mid-animation keeps the committed result.
- `BUILD-5` After the run, the build summary shows built cards, overflow cuts, days spent this board, and days left; **Finish milestone** sets `finished[n]` and advances `phase`.
- `BUILD-6` **Proof obligation (unit-tested):** with `ORD-1` and `COMMIT-4`, every R card is built, and `spent ≤ 20` after every step for every reachable board state.

---

## 5. Milestone screens (behavior & validators)

Every milestone screen: heading "Milestone *n*: *Name*", one-line goal, content, the **Finish milestone** button, a **Read to me** button (§10), and Back to timeline. Every choice is a large button group (`role="radiogroup"` or toggle buttons with `aria-pressed`), never tiny native radios.

### 5.1 M1 Big idea
- Pick game type: **Runner** ("The screen scrolls. Your hero jumps or ducks past obstacles and grabs collectibles to reach the end.") or **Collector** ("Top-down on a grid. Your hero grabs items before a timer runs out while an enemy patrols."). Explains "A game type sets limits."
- Pitch: single-line text input, 10–90 chars after trim, no line breaks, must end with `.`, `!` or `?`. A **Help me start** button fills "A *runner* game where " (kid continues).
- Who it's for: presets `myAge` "Kids my age", `younger` "Younger kids", `friends` "My friends", `family` "My family", `everyone` "Everyone", or custom (3–40 chars).
- `M1-V` valid iff gameType set, pitch valid, audience set.

### 5.2 M2 Requirements
- Five feature cards: `jumping` "Jumping", `twoPlayers` "2 players", `tenLevels` "10 levels", `music` "Music", `saving` "Saving your progress"; each sorted into **Must-have** or **Nice-to-have** bins (tap card then tap bin, or two buttons on each card).
- Runner: `jumping` is locked to must-have with the line "Runners need jumping. That's a limit your game type sets."
- `M2-V` valid iff every feature is sorted, at least one must-have and at least one nice-to-have ("Requirements are not wishes: some things must be in, others are nice.").
- The screen explains that "10 levels" means 3 levels you design plus 7 remix levels the app makes from yours (§6.9).

### 5.3 M3 Pick an engine — see §4.2, `ENG-3`, `ENG-4`. `M3-V` valid iff engine and reason set.

### 5.4 M4 Characters
Defined by what they do (looks come in M9). All rule choices are required (no preselection); names default but are editable (1–16 chars).

| Character | Rules |
|-----------|-------|
| Hero | speed: slow / medium / fast (0/1/2) · size: small / medium / big · lives: 2 / 3 / 4 |
| Runner obstacle | speed: still / rolls slowly / rolls fast (0/1/2) · size: small / medium / big |
| Collector enemy | speed: slow / medium / fast (0/1/2) · size: small / medium / big · patrol: side to side / up and down |
| Collectible | size: small / medium / big · points: 1 / 5 / 10 |

`M4-V` valid iff all rule fields set and names non-empty.

### 5.5 M5 Moves and levels
- **Moves (the spec):** each move is a row with what it does and its key/button. Runner: Jump (always listed, locked), Duck (toggle), Dash (toggle). Collector: Walk (always listed, locked), Hop (always listed — it's the `jumping` feature; marked must or nice from M2), Dash (toggle).
- **Levels:** three levels on a grid (Runner §6.6, Collector §6.7), each with a difficulty easy/medium/hard. Each level has **Use a starter layout** (per difficulty, from `src/content`) and **Clear**.
- `M5-V` valid iff every level passes its layout validator, and difficulties ramp: `d1 ≤ d2 ≤ d3` and `d3 > d1` ("Difficulty should ramp up: each level as hard or harder, and the last one harder than the first.").
- Non-blocking warning: a level with fewer hazards than the level before it ("Level *n* has fewer obstacles than Level *n−1*. Is it really harder?").

### 5.6 M6 UI wireframe — see §9.3 (layout grid) for geometry.
- Elements to place: `score`, `lives`, `pause`, and one button per listed move (Runner: `btn.jump`, `btn.duck`?, `btn.dash`?; Collector: `dpad` (3×3 block of 4 arrows), `btn.hop`, `btn.dash`?).
- Placement: tap an element in the tray, then tap a slot (its top-left). Size toggle per button: **Small** (½ slot), **Normal** (1×1), **Wide** (2×1). Score and Lives are 2×1 info boxes (not tappable in-game). D-pad is 3×3 and fits only the controls zone.
- Live flags (shown on the boxes in red outline + text list, read aloud on change): "*A* and *B* overlap.", "*A* is too small to tap.", "*A* doesn't fit on the screen.", "*A* isn't placed yet."
- `M6-V` valid iff every element is placed and there are zero flags.

### 5.7 M7 Plan and build the greybox — §4. Sub-steps shown as tabs within the board: **Size** → **Order** → **Cut to fit** → **Build**. `M7-V` valid iff greybox board committed and run complete.

### 5.8 M8 Self-playtest — §8.1–8.3. `M8-V` valid iff `sessionsPlayed ≥ 1` and at least one log entry has `decision: "fix"` (SPEC: art unlocks only after at least one logged fix). M9's lock text: "Art unlocks after you log at least one fix from your playtest."

### 5.9 M9 Art and sound pass
1. **Design** (all choices from fixed kits, no free drawing): palette (4 presets), hero parts (body ×3, eyes ×3, accessory ×4 incl. none), hazard look (shape ×3), collectible look (shape ×3), background (3 per template), music tune (2, only if `feat.music` built; free choice, not a card), sound cues (3 presets per event).
2. **Board**: art cards (§4.3) sized, ordered, cut to fit `daysLeft`, built (§4.8).
3. **Before / after**: two canvases side by side (each ≥ 170px wide at 390px) rendering the same frame of Level 1 — left greybox, right styled — captioned "Same game, two looks. The art went on things that were already tested."
- `M9-V` valid iff the art board is committed and run complete.

### 5.10 M10 Outside playtest — §8.5. `M10-V` valid iff every problem/wish note has a decision.

### 5.11 M11 Fix and launch — §8.4 fix board, then §11 store card and launch. `M11-V` valid iff fix board committed and store card valid; finishing = Launch.

---

## 6. The playable game

### 6.1 Assembly

- `GAME-1` `assembleGame(state, look)` (pure) returns a `GameConfig` from **built** cards only (committed board entries with outcome `built`), M4 rules, M5 layouts, M6 placements, M9 design (styled look only), and effective tuning (§8.4). Nothing that was cut or never built appears.
- `GAME-2` `look = "grey"` before the art board is committed and always in M8; `look = "styled"` afterwards (M9 before/after right panel, M10, M11, launched, `#/play`).
- `GAME-3` The simulation runs at a fixed timestep of 1/60 s (accumulator; max 5 steps per frame; pauses when the tab is hidden), independent of rendering, and is deterministic given config and input sequence.
- `GAME-4` Rendering uses one `<canvas>` sized to its CSS box × `devicePixelRatio` (capped at 3). Units below are **tiles**; pixels per tile are derived from the canvas size.
- `GAME-5` Collision is axis-aligned box overlap with strictly positive overlap on both axes (touching edges do not collide).

### 6.2 Shared rules

- Lives start at the hero's `lives` (+ tuning). A hit costs 1 life and grants 1.5 s invulnerability (hero blinks at 8 Hz). At 0 lives → **Game over**.
- Score starts at 0; each collectible adds its `points`.
- Levels play in order. Level complete → "Level *n* done!" card with **Next level** → next level (lives carry over). After the last level → **You win!** with final score.
- Game over → **Try again**: restarts from Level 1 with full lives and score 0, unless `feat.saving` is built (§6.10).
- In-canvas, always (template parts, not wireframe elements): level indicator "L*n*" top-left; Collector timer top-right.
- Pause: with `ui.pause` built, the Pause button (and P / Escape) toggles a pause overlay with **Resume** and **Stop playing**. `visibilitychange→hidden` always auto-pauses the sim (platform safety); with no Pause card the overlay on return shows only **Resume**.
- The studio bar above the game (not part of the kid's game) always has **Stop playing** and the Sound toggle, so the kid can always exit even with no Pause card.

### 6.3 Moves & controls

| Move | Template | Touch | Keyboard | Effect |
|------|----------|-------|----------|--------|
| Jump | Runner | Jump button (press) | Space, ↑, W | If on ground: vertical velocity `v0 = √(2·g·apex)`; ignored in the air (no double jump) |
| Duck | Runner | Duck button (hold) | ↓, S (hold) | While held and on ground: hero height = 0.7; ignored in the air (applies on landing if still held). Jump while ducking stands and jumps |
| Dash | Runner | Dash button | X, Shift | 0.5 s at ×1.8 run speed; obstacles touched during dash are smashed (removed, no hit); cooldown 4 s from dash start (button shows cooldown, `aria-disabled`) |
| Walk | Collector | D-pad (4 arrows, hold to repeat) | arrows, WASD | Move one tile per step; holding continues; last-pressed direction wins; walls/edges block |
| Hop | Collector | Hop button | Space | 0.6 s airborne (drawn raised + shadow): enemy contact ignored; cooldown 1.0 s after landing |
| Dash | Collector | Dash button | X, Shift | 1.0 s with step time ×0.5; cooldown 3 s from start |

- `CTRL-1` Touch controls use Pointer Events (`pointerdown`/`pointerup`/`pointercancel`/`pointerleave`), support multi-touch (e.g. hold Duck while pressing Dash), and call `preventDefault` on `pointerdown` to avoid synthetic clicks/zoom.
- `CTRL-2` Controls for moves that weren't built do not exist: no button is rendered (slot stays empty) and their keys do nothing.
- `CTRL-3` Keyboard listeners are active only on the game screen; keys are documented on a "Keys" line visible when a fine pointer is detected (`matchMedia('(pointer: fine)')`).

### 6.4 Runner constants

| Quantity | Value |
|----------|-------|
| View | 12 × 6 tiles; ground line at 1 tile from the bottom; hero's left edge drawn 3 tiles from the view's left edge |
| Level length | 32 editor columns × 2 tiles = 64 tiles; level complete when hero left edge x ≥ 62 (goal flag at editor column 31) |
| Run speed (hero speed 0/1/2) | 4 / 5 / 6 tiles/s, × difficulty (easy 1.0, medium 1.1, hard 1.2) × remix bonus (§6.9) × dash |
| Gravity `g` | 30 tiles/s² |
| Jump apex | 2.0 tiles (× 1.2 per `shortJump` fix) |
| Hero width (size 0/1/2) | 0.6 / 0.75 / 0.9 |
| Hero height standing (size 0/1/2) | 1.1 / 1.3 / 1.5; ducking 0.7 (all sizes) |
| Low obstacle (size 0/1/2) | width 0.8; height 0.5 / 0.75 / 1.0; sits on the ground |
| High bar | width 0.8; spans heights 1.0–1.6 above ground (duck under it; standing or jumping into it is a hit) |
| Obstacle roll speed (hazard speed 0/1/2) | 0 / 1 / 2 tiles/s toward the hero, starting when within 12 tiles |
| Collectible box (size 0/1/2) | 0.4 / 0.55 / 0.7 square; ground row centered 0.5 above ground; high row centered 2.0 above ground |
| Object x | object's left edge at `2·col + 0.6` tiles |

Integration: semi-implicit Euler (`vy -= g·dt; y += vy·dt`; land when `y ≤ 0`). Test tolerance: simulated apex within ±0.05 tiles of configured apex.

### 6.5 Collector constants

| Quantity | Value |
|----------|-------|
| Grid | 6 × 6 tiles (square canvas) |
| Hero step time (hero speed 0/1/2) | 260 / 200 / 150 ms per tile (× 0.5 during dash); position interpolates linearly between tiles |
| Enemy step time (hazard speed 0/1/2) | 600 / 450 / 300 ms per tile, ÷ remix bonus |
| Enemy patrol | along its axis from its start; reverses at a wall or grid edge; stays put if both sides blocked |
| Hero box (size 0/1/2) | 0.6 / 0.75 / 0.9 square, centered on its position |
| Enemy box (size 0/1/2) | 0.5 / 0.7 / 0.9 square |
| Collectible box (size 0/1/2) | 0.4 / 0.55 / 0.7 square, centered in its tile |
| Timer by difficulty | easy 60 s / medium 45 s / hard 35 s; +10 s per `timerTight` fix; remix j: −j s (min 25 s) |
| Win level | all items collected |
| Timer reaches 0 | lose 1 life and restart the level (items, enemy, hero, timer reset); 0 lives → game over |
| Enemy contact (not hopping, not invulnerable) | lose 1 life, hero returns to start tile, 1.5 s invulnerability |

### 6.6 Runner level layout (M5 editor)

Grid: 32 columns × 2 rows (`ground`, `high`). Cell values: ground row `empty | obstacle | collectible`; high row `empty | bar | collectible`. Tap a tool (Obstacle, Bar, Collectible, Eraser), then tap cells. The editor is an inner horizontal scroller (cells 60×60) with **◀ / ▶** page buttons.

`RLV` validator:
1. Columns 0–1 empty (start zone); column 31 is the goal and not editable.
2. No column has both an obstacle and a bar; no cell holds two things.
3. Any two hazard columns (obstacle or bar) are ≥ 3 columns apart.
4. Bars allowed only if Duck is listed in M5 ("Bars need Duck. Add Duck to your moves or remove the bars.").
5. 0–12 collectibles; at least 1 collectible.

Level shape: `{ difficulty: "easy"|"medium"|"hard", cells: { ground: string[32], high: string[32] } }`.

### 6.7 Collector level layout (M5 editor)

Grid 6×6 (cells 60×60, fits 390px). Tools: Wall, Item, Hero start, Enemy start, Eraser.

`CLV` validator:
1. Exactly one hero start and exactly one enemy start, on non-wall cells, Manhattan distance ≥ 3.
2. 1–12 items, none on a start cell or wall.
3. ≤ 12 walls.
4. Every item is reachable from the hero start (4-neighbour BFS, walls block).

Level shape: `{ difficulty, cells: string[6][6] }` with `"." "#" "*" "H" "E"`.

- `LVL-1` Every starter layout in `src/content` passes its validator (unit test), and starter layouts for runners without Duck contain no bars (the editor uses a bar-free variant when Duck isn't listed).

### 6.8 Two players (hot-seat)

- `GAME-6` Only if `feat.twoPlayers` is built: the play menu offers **1 player** / **2 players**. 2 players = hot-seat on one device: Player 1 plays a full run (until win or game over), then a "Pass to Player 2" screen with **I'm Player 2, start**, then Player 2 plays the same run. Results show both players' levels finished and (if `ui.score` built) scores; winner = more levels finished, then higher score; else "It's a tie!". HUD shows "P1"/"P2" next to score.
- Without the card, there is no player choice.

### 6.9 Levels count and the 10-level pack

- `GAME-7` Built kid levels `k ∈ {1,2,3}` = built `level.n` cards (Level 3 needs Level 2, so built levels are always a prefix).
- `GAME-8` If `feat.tenLevels` is built, total levels = 10: the k kid levels, then remixes j = 1 … 10−k with base `kidLevels[(j−1) mod k]`, remix bonus `1 + 0.04·j`; Runner remix reverses columns 2–30 when j is odd; Collector remix mirrors left↔right when j is odd and applies the timer rule (§6.5). Remix levels must still pass validators (unit test).
- Otherwise total levels = k.

### 6.10 Saving (the kid's game)

- `GAME-9` Only if `feat.saving` is built: the game stores `{ highestLevel, bestScore }` in `tiny-studio-loops:gamesave`, and the play menu offers **Continue from Level *n*** (full lives, score 0) besides **Start from Level 1**; Game over → **Try again** continues from the current level. The best score is shown on the menu if `ui.score` is built.
- Without the card, nothing is written to `gamesave` and every run starts at Level 1.

### 6.11 What cut / not-built cards do (normative)

| Not built | Effect in the game |
|-----------|--------------------|
| `char.hazard` | No obstacles/bars (Runner) or no enemy (Collector) in any level; no hit sound possible |
| `char.collectible` (Runner) | No collectibles; score always 0 (Score UI is cut by dependency) |
| `move.duck` | No Duck button; bars are removed from all levels |
| `move.dash` | No Dash button/key |
| `move.hop` | No Hop button/key |
| `level.2` / `level.3` | Fewer levels (1 or 2) |
| `ui.score` | No score shown anywhere (HUD, level card, win screen, 2P results use levels only) |
| `ui.lives` | Lives still apply but aren't shown |
| `ui.pause` | No Pause button or P/Esc |
| `feat.twoPlayers` / `feat.tenLevels` / `feat.saving` / `feat.music` | §6.8 / §6.9 / §6.10 / no music |
| any art card | that thing keeps its grey look (§7) |
| any sound card | that event plays the placeholder blip (§10.2) |

### 6.12 HUD and controls layout at runtime

- `HUD-1` The game screen is a column: studio bar (height 60) → HUD row (6 slots × 1) → canvas → controls zone (6 slots × 3) → safe-area padding. Slot size `s = floor(min(columnWidth, 430) / 6)` (65 at 390px).
- `HUD-2` Every built element is rendered exactly at its M6 slot. Elements for unbuilt cards leave their slot empty. Because M6 forbids Small and overlaps, every runtime button is ≥ s×s ≥ 60×60 and no two HUD/control elements overlap; neither zone overlaps the canvas.
- `HUD-3` The canvas takes the remaining height, keeping aspect (Runner 2:1, Collector 1:1), centered; minimum canvas height 160px, beyond which the page may scroll vertically (never horizontally).

---

## 7. Greybox vs styled looks

- `LOOK-1` **Greybox** (all of M7/M8, and anything without art): background `#E6E6E6`, ground/walls `#5A5A5A`, hero dark-grey rounded rectangle `#3C3C3C` with a lighter "front" notch to show facing, hazards `#7A7A7A` triangles/squares with 2px `#2B2B2B` outline, collectibles `#B0B0B0` circles with `#2B2B2B` outline, goal flag outline. Shapes differ by form, not only shade (contrast ≥ 3:1 against background).
- `LOOK-2` **Styled**, applied per **built** art card:
  - `art.palette`: grey shapes are recolored with palette roles (`hero`, `hazard`, `collectible`, `ground`, `bg`), HUD uses palette accent. Presets *(contract-proposed)*: **Sunny** {bg `#FFF3D6`, ground `#8D5A2B`, hero `#219EBC`, hazard `#D62828`, collectible `#FFB703`}, **Ocean** {`#E0F4FF`, `#1D3557`, `#2A9D8F`, `#E76F51`, `#F4D35E`}, **Forest** {`#EAF4E4`, `#3A5A40`, `#6A4C93`, `#BC4749`, `#F2CC8F`}, **Candy** {`#FFE5F1`, `#6D2E46`, `#7B2CBF`, `#3A86FF`, `#FFBE0B`}.
  - `art.hero`: hero drawn from the parts kit — body (round / square / bean), eyes (dots / big / sleepy), accessory (none / cap / bow / cape) — in palette hero color. Collision boxes never change with looks.
  - `art.hazard`, `art.collectible`: chosen shape (Runner hazard: rock / spike / barrel; Collector enemy: ghost / beetle / robot; collectible: star / gem / coin).
  - `art.background`: Runner hills / city / space; Collector grass / sand / ice — procedural, behind gameplay, low contrast against gameplay objects.
- `LOOK-3` The greybox and styled builds are the same game: `assembleGame(s,"grey")` and `assembleGame(s,"styled")` differ only in the `look` sub-object (unit test).

---

## 8. Playtesting, problems & fixes

### 8.1 Problem catalog

Each problem has an applicability guard, a predicate on the **effective** config (after tuning), M8/M10 wording, and a fix.

| Problem id | Applies when | Predicate (effective config) | Fix effect | M11 true size |
|------------|--------------|------------------------------|------------|----------------|
| `heroTooFast` | Runner, hazard built | heroSpeed = 2 | heroSpeed −1 | 1 |
| `heroTooSlow` | Collector | heroSpeed = 0 | heroSpeed +1 | 1 |
| `shortJump` | Runner | hazard built, hazardSize = 2, apex < 2.4 | apex ×1.2 | 2 |
| `hazardTooFast` | hazard built | hazardSpeed = 2 | hazardSpeed −1 | 1 |
| `tooEasy` | hazard built | hazardSpeed = 0 and built levels k = 1 | hazardSpeed +1 | 1 |
| `timerTight` | Collector | some built level has timer < 4 s × its item count | +10 s on every level | 1 |
| `hardToSee` | collectible built | collectibleSize = 0 | collectibleSize +1 | 2 |
| `fewLives` | always | lives = 2 | lives +1 | 1 |

Kid wording (M8 "what felt wrong?" list / tester notes) is in `src/content/problems.js` and uses M4 names, e.g. "The *Spike* is too fast to dodge."

### 8.2 M8 self-playtest flow

1. **Play the greybox** (grey look). `sessionsPlayed` increments when a run ends by game over, win, or Stop playing after ≥ 10 s of play.
2. **Log what felt wrong**: list of applicable catalog issues (all guards true, regardless of predicate — the kid discovers which are real) plus **Something else** (custom text 3–80 chars, decision fixed to `leave`, no game effect). For each logged catalog issue, choose **Fix now** (free; appends to `tuning` with source `m8`) or **Leave it**.
3. A logged fix can be undone until the M9 build commits. Each catalog issue may be fixed at most once in M8.
4. Replaying after fixes uses the tuned config (the kid can feel the difference).

- `M8-1` Fixing in M8 costs 0 days (`BUD-8`).
- `M8-2` Problems still true at M10 produce worse tester notes (§8.5): "Skipping fixes from the self-playtest gives worse tester notes."

### 8.3 Effective config

- `TUNE-1` `effective = applyTuning(base, state.tuning)` applies fixes in order; index-valued fields clamp to their range (0–2; lives 2–5). A fix applied when its predicate is false still applies (and may create a new problem, e.g. slowing an already medium hero).

### 8.4 M11 fix board

- `FIX-1` One `fix.<problemId>` card per problem note marked **Fix now** in M10 (deduped). True sizes from §8.1 (+1 Atlas). Built fixes append to `tuning` with source `m11`; cut fixes become "waits for an update".
- `FIX-2` Overflow rule `BUILD-3` applies; `COMMIT-5` when no days are left.

### 8.5 M10: three simulated testers

Testers *(contract-proposed names/personas)*:

| Tester | Persona | Problem focus (priority order) | Wish focus (priority order) |
|--------|---------|--------------------------------|-----------------------------|
| `rio` | Rio, 9, plays a lot of games | `heroTooFast`, `heroTooSlow`, `shortJump`, `hazardTooFast`, `tooEasy` | `move.duck` cut, `move.dash` cut, `move.hop` cut, fewer than 3 levels, `feat.tenLevels` cut |
| `bea` | Bea, 7, new to games | `fewLives`, `timerTight`, `hardToSee` | `ui.lives` cut, `ui.score` cut, `ui.pause` cut |
| `sam` | Sam, 8, plays with a sibling | — | `feat.twoPlayers` cut, `feat.music` cut, `feat.saving` cut, any art card not built, any sound card not built |

- `TEST-1` Notes are a pure function `testerNotes(state)` of the effective styled config and board outcomes. Each tester gives exactly **one praise** (first matching from their praise list, e.g. Rio "The jump feels great!" if Jump built and `shortJump` false; Bea "I always knew what to do." if `ui.lives` and `ui.score` built; Sam "It looks and sounds awesome!" if ≥ 4 art/sound cards built; fallback "I liked playing your game!") plus **up to two** issue notes: true problems in their focus first, then wishes, in priority order.
- `TEST-2` Stars per tester = `max(1, 5 − 2·problems − wishes)`, shown as 1–5 stars.
- `TEST-3` M10 shows each tester card (persona, stars, notes; all read aloud). Decisions: problem notes → **Fix now** / **Wait for an update**; wish notes → **Save for an update** (listed on the store card) / **Skip**. Praise needs no decision. Decisions editable until the fix board commits.
- `TEST-4` Verifiable effect: after M11 fixes are built, the launch screen recomputes `testerNotes` and shows "Before fixes ★★★ → After fixes ★★★★★" per tester; a fixed problem's note is gone and the fix's effect is measurable in `assembleGame` (e.g. lives 2 → 3).
- `TEST-5` Testers never mention things the game never had a chance to have (guards), and never mention a problem that is false on the effective config.

---

## 9. Mobile-first layout & accessibility invariants

Target: iPhone Safari, 390×844 CSS px (visible viewport as small as 390×664 with toolbars). Supported width range: 360–430 px (content column max 430 px, centered on wider screens; desktop works with keyboard).

### 9.1 Global

- `A11Y-1` `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`. User zoom MUST NOT be disabled.
- `A11Y-2` **Tap targets:** every interactive element (`button`, `a[href]`, `input`, `select`, `textarea`, `[role=button]`, `[role=radio]`, `[role=tab]`, `[tabindex="0"]`, level-editor cells, timeline nodes, board Move up/down) has a rendered box ≥ 60×60 px when visible. Text inputs: height ≥ 60, width ≥ 60.
- `A11Y-3` **No horizontal overflow:** at 360, 390 and 430 px wide, `document.documentElement.scrollWidth ≤ window.innerWidth` on every screen. Only the runner level editor and the board card list MAY scroll horizontally inside their own container (`overflow-x: auto`).
- `A11Y-4` **No overlap:** no two visible interactive elements' boxes intersect (tolerance 0.5 px), on every screen, including the game HUD/controls.
- `A11Y-5` **touch-action:** `canvas`, game control buttons and the D-pad: `touch-action: none`; level-editor scrollers: `touch-action: pan-x pan-y`; everything else: `touch-action: manipulation` (kills double-tap zoom delay). `-webkit-user-select: none` and `-webkit-touch-callout: none` on game controls. No `:hover`-only affordances.
- `A11Y-6` Safe areas: padding uses `env(safe-area-inset-*)`. The game screen uses `100dvh` (fallback `100vh`) and never puts controls under the home indicator.
- `A11Y-7` Body text ≥ 18px, buttons ≥ 18px, line-height ≥ 1.4; text contrast ≥ 4.5:1; focus ring visible (`:focus-visible`, ≥ 3px).
- `A11Y-8` Semantics: one `<h1>` per screen, focused on route change; toggles use `aria-pressed`; choice groups use `role="radiogroup"`/`role="radio"` + `aria-checked`; disabled-but-explanatory buttons use `aria-disabled="true"` (still tappable to hear why); status messages go to an `aria-live="polite"` region; the canvas has `role="img"` and an `aria-label` summarizing state ("Level 1. Score 5. 3 lives.").
- `A11Y-9` `prefers-reduced-motion`: build animation instant, no blinking faster than 3 Hz (invulnerability blink becomes a steady outline).
- `A11Y-10` Every action works by keyboard (Tab/Enter/Space), including the wireframe and level editors (arrow keys move a cell cursor, Enter places).

### 9.2 App chrome

Top app bar (height 60): **Timeline** button, milestone title, **Read to me** (🔊), **Settings** (opens a panel with Read aloud on/off, Sound on/off, Start Over). All ≥ 60×60.

### 9.3 Wireframe/HUD grid geometry

- HUD row: 6 columns × 1 row; controls zone: 6 columns × 3 rows; slot `s` from `HUD-1`.
- Footprints: Score 2×1, Lives 2×1, Pause 1×1, move button 1×1 (Normal) / 2×1 (Wide) / ½×½ drawn in a 1×1 slot (Small → always flagged), D-pad 3×3 (controls zone only).
- Overlap = two elements claim the same slot. Off-screen = footprint exceeds the zone.

---

## 10. Read-aloud & sound

### 10.1 Web Speech read-aloud

- `SPK-1` `speech.js` wraps an injected `speechSynthesis`-like object. Availability = `'speechSynthesis' in window && typeof SpeechSynthesisUtterance === 'function'`.
- `SPK-2` What is read ("every line of text"): on entering a screen (if Read aloud is on and the screen was entered by a user gesture) — the heading, the goal line, glossary callouts on first appearance, body text, the current values of choices, the list of choice labels ("Choices: Runner. Collector."), validation messages, and the primary button label. Dialogs read their text and button labels when they open. Tester notes, build-run results, overflow dialogs, M6 flags, M8/M10 notes, store card, and game messages ("Level 1. Go!", "Level 1 done!", "Game over", "You win!") are read when shown.
- `SPK-3` Tapping a choice/option button (selection, not navigation) speaks its label (and its one-line description if it has one). Focusing a text input speaks its prompt.
- `SPK-4` **Read to me** always reads the whole current screen (even when Read aloud is off). Each new utterance first calls `speechSynthesis.cancel()` (no queue pile-up). Navigation cancels speech.
- `SPK-5` Settings: Read aloud on/off (default on) persisted in `settings`. Off = no automatic speech; Read to me still works.
- `SPK-6` Utterance `lang = "en-US"`, `rate = 0.9`, `pitch = 1`; default voice; text comes from the DOM's accessible text so on-screen and spoken words match (emoji stripped).
- `SPK-7` **Fallback:** if unavailable, Read to me and the toggle are rendered disabled-with-reason ("Read-aloud isn't available in this browser."), no errors are thrown, and the app is fully usable. Utterance `error` events are caught and ignored. During gameplay, speech never blocks input.
- `SPK-8` iOS: the first `speak()` happens inside a user-gesture handler (the welcome **Start** button), which unlocks later speech.

### 10.2 Web Audio sound cues

- `SND-1` `audio.js` lazily creates one `AudioContext` (or `webkitAudioContext`) on the first `pointerdown`/`keydown`/`touchend` (capture listener on `document`), and calls `resume()`; listeners removed after success. No audio is attempted before unlock.
- `SND-2` Events: `collect`, `hit`, `win` (level complete). Greybox and unbuilt sound cards → **placeholder blip** (square 440 Hz, 60 ms, gain 0.08). Built cards → the chosen preset *(contract-proposed)*:
  - collect: **Ding** (sine 880→1320 Hz, 120 ms), **Pop** (triangle 600→300 Hz, 80 ms), **Sparkle** (sine 1200, 1500, 1800 Hz, 3 × 50 ms)
  - hit: **Bonk** (square 220→110 Hz, 150 ms), **Buzz** (sawtooth 140 Hz, 200 ms), **Thud** (sine 120→60 Hz, 180 ms)
  - win: **Ta-da** (triangle 523, 659, 784 Hz, 3 × 120 ms), **Rising** (sine 400→1000 Hz, 400 ms), **Fanfare** (square 392, 523, 659, 784 Hz, 4 × 100 ms)
  Each with a 5 ms attack and exponential release to avoid clicks; master gain 0.25.
- `SND-3` Music (only if `feat.music` built): greybox = placeholder 4-note loop (square, gain 0.04); styled = chosen tune **Bouncy** or **Chill** (8-note loops, scheduled with `AudioContext.currentTime`). Plays only during gameplay; stops on pause, Stop playing, hide, mute.
- `SND-4` Sound toggle (default on, persisted, also in the game studio bar): off → master gain 0, music stopped, no new nodes scheduled.
- `SND-5` **Fallback:** no AudioContext → sound toggle disabled-with-reason ("Sound isn't available in this browser."), every play call is a silent no-op, no errors. `visibilitychange→hidden` suspends the context; visible resumes it if sound is on.

---

## 11. Store card & launch (M11)

- `STORE-1` Fields: **Game name** (2–24 chars, required, with 3 suggestion buttons built from M4 names, e.g. "*Hero*'s Big Run"), **Pitch** (prefilled from M1; same rule as M1), **Screenshot** (choose 1 of 3 frames: `start`, `action`, `finish`).
- `STORE-2` Screenshots are rendered live from `assembleGame(state,"styled")` Level 1 (Runner: camera at editor column 0 / 12 / 24 with hero on the ground; Collector: initial state / half the items removed / one item left). Only the choice id is stored, never image data.
- `STORE-3` Auto fields: "For: *audience*"; "Features:" built `feat.*` names and level count ("3 levels", "10 levels", "2 players", "Saves your progress", "Music"); "Coming in an update:" cards cut with `saveForUpdate`, fix cards not built, and wish notes marked Save for an update (deduped); "Price: Free"; "Made with Tiny Studio". No personal data.
- `STORE-4` **Launch** is enabled when the fix board is committed and store fields are valid; it asks for confirmation ("Launch *Name*? After launch your game is finished — you can still play it any time."), then sets `phase = launched`, `finished.m11 = true`, `launchedAt`.
- `STORE-5` Launch screen: the full timeline filled, the store card, before→after tester stars (`TEST-4`), **Play my game**, and **Start a new project** (= Start Over flow, `NAV-13`).

---

## 12. Error handling

- `ERR-1` No uncaught exceptions on any screen in tests (`pageerror` listener fails e2e).
- `ERR-2` Invalid hash routes → `#/home`.
- `ERR-3` If game assembly fails (should be impossible), show "Something went wrong building your game." with **Back to timeline**; never a blank screen.

---

## 13. Traceability to SPEC.md

| SPEC item | Contract |
|-----------|----------|
| 11 milestones, timeline fills in | §3.1–3.2, §5 |
| real terms with one plain line | §3.5 |
| engines table, Atlas trap | §4.2, `COMMIT-4`, `ENG-3` |
| 20-day budget, kid S/M/L sizing, true size runs late | `BUD-*`, `BUILD-2` |
| dependencies incl. art waits on enemy and on self-playtest | §4.3, `ORD-*` |
| cut list reasons, must-have needs M2 change | `CUT-*`, `BUD-9`, `NAV-11` |
| consequences carry forward | `ENG-1`, `M8-2`, §6.11 |
| Runner/Collector templates, cuts really gone | §6 |
| grey until M9, parts kit, no free drawing | §7, §5.9 |
| before/after at M9 | §5.9 |
| 3 simulated testers | §8.5 |
| store card: name, pitch, screenshot | §11 |
| web prototype: iPhone, touch, 60pt, Web Speech, Web Audio, offline, localStorage one project, no accounts/ads/analytics | §2, §9, §10, `SCOPE-*` |
| art unlocks after ≥ 1 logged fix | `M8-V` |

---

## 14. Automated test plan (Stage 2 MUST implement and pass)

Commands: `npm test` = `node --test tests/unit tests/static` (no browser, no network); `npm run test:e2e` = Playwright against `node tests/serve.mjs` which serves the repo **under `/tiny-studio-loops/`** (and 404s everything else, mimicking Pages). Both must pass before PR #2 is marked ready.

### 14.1 Unit tests (`tests/unit`, node:test, pure modules)

| ID | Covers | Assertion |
|----|--------|-----------|
| U-CARD-1 | `CARD-1` | `deriveCards` for every template × engine × feature-sort combination (2 × 3 × 2⁵) returns stable unique ids, deps that exist, classes per §4.3 |
| U-CARD-2 | `ENG-1/2` | BIY cards exist exactly when an included card needs them; auto-`notNeeded` when dependents are cut; restored on bring-back |
| U-BUD-1 | `BUD-6/7` | planned/actual formulas incl. Atlas surcharge and engine printed costs |
| U-BUD-2 | `ENG-5` | worst-case required-set actual cost per template × engine within stated bounds and ≤ 20 |
| U-BUD-3 | `BUILD-6` | property test (seeded PRNG in the test only, ≥ 2,000 random valid boards across all phases): every R card built, `spent ≤ 20` after every step, overflow only on non-R cards |
| U-BUD-4 | `BUILD-1/2` | late/early/on-time computation and start/end days for a fixed fixture |
| U-BUD-5 | `BUILD-3` | overflow cuts card + its dependents with `costsTooMuch`, later smaller card still builds |
| U-BUD-6 | `COMMIT-1..5` | each precondition blocks with the right message id; Atlas + all-must collector triggers `COMMIT-4` |
| U-ORD-1 | `ORD-1/2` | refuses dep-breaking and R-after-non-R moves with reason ids; accepts valid moves |
| U-ORD-2 | `ORD-3` | `normalizeOrder` is a valid order, stable, idempotent, honors stored priority |
| U-CUT-1 | `CUT-2/3`, `BUD-9` | cascade cut, refuse cutting R, bring-back restores deps, must cut → M2 message |
| U-NAV-1 | `NAV-1/2/3` | gating table for fixtures at each milestone; exactly one current |
| U-NAV-2 | `NAV-10` | each downstream-effect rule (M1 type change reset, M2 must→board, M5 moves→M6 invalid, M3 engine→BIY) |
| U-NAV-3 | §3.3 | edit locks per phase; actions on read-only milestones are rejected by the reducer |
| U-NAV-4 | `NAV-14` | Start Over removes exactly the 3 keys, keeps settings |
| U-VER-1 | `VER-1..5` | missing → default; corrupt JSON → backup + default; future version → no write; migration chain fixture (a synthetic v0 fixture → v1) |
| U-STATE-1 | `STATE-3` | random action sequences (seeded) keep `validateSchema` true and `spent ≤ 20` |
| U-VAL-1 | §5 validators | M1 pitch rules, M2 bins + runner lock, M4 required fields, M5 ramp, M6 flags (overlap, small, off-screen, unplaced) |
| U-LVL-1 | `RLV`, `CLV`, `LVL-1` | validators on hand-made good/bad layouts; all starter layouts valid; remix levels valid |
| U-ASM-1 | `GAME-1`, §6.11 | each row of the cut-effects table produces the stated config difference |
| U-ASM-2 | `LOOK-3` | grey vs styled configs differ only in `look` |
| U-ASM-3 | `GAME-7/8` | level counts for k = 1..3 with/without ten-level pack |
| U-SIM-1 | §6.4 | runner apex 2.0 ± 0.05 and 2.4 ± 0.05 after `shortJump`; duck height passes under bar for every hero size; standing hits bar; dash smashes |
| U-SIM-2 | §6.4/6.2 | scripted input run: jump over every obstacle in a starter level → level complete, lives unchanged; no input → lives decrease, game over at 0 |
| U-SIM-3 | §6.5 | collector step timing, enemy patrol reversal, hop immunity, timer expiry costs a life and resets, collect-all wins |
| U-SIM-4 | `GAME-3` | same inputs → identical state hash (determinism) |
| U-SIM-5 | `GAME-5` | touching edges do not collide; 0.01 overlap does |
| U-TUNE-1 | `TUNE-1` | fix application order and clamping |
| U-TEST-1 | `TEST-1/2/5` | tester notes for fixtures: perfect game (3 praises, 5★ each), M8-skipped problems appear, cut features become wishes, guards respected |
| U-TEST-2 | `TEST-4`, `FIX-1` | building a fix card removes its note and raises stars; config changes measurably |
| U-STORE-1 | `STORE-1/3` | field validation, auto-feature list, "Coming in an update" contents |
| U-SPK-1 | `SPK-4/5/7` | with a fake synth: cancel before speak, toggle respected, Read to me ignores toggle; with `undefined` synth: all calls no-op, no throw |
| U-SND-1 | `SND-1/4/5` | with a fake AudioContext: nothing created before unlock; mute → no nodes; missing ctor → no-op; built vs placeholder cue selection |

### 14.2 Static tests (`tests/static`, node:test, file system only)

| ID | Covers | Assertion |
|----|--------|-----------|
| S-1 | `ARCH-3` | every `src=`, `href=`, `import`/`import()` specifier, `fetch(`, manifest URL and `PRECACHE` entry is relative (no leading `/`, no `http(s):`, no `//`) |
| S-2 | `OFF-2` | every file in `PRECACHE` exists; every file under `src/`, `styles/`, `icons/` plus `index.html`, `manifest.webmanifest` is in `PRECACHE` |
| S-3 | `OFF-4` | `APP_VERSION` identical in `sw.js` and `src/main.js` |
| S-4 | `ARCH-1/2` | `package.json` has no `scripts.build`; `pages.yml` unchanged from main (hash check) |
| S-5 | `SCOPE-1` | no `http://`/`https://` URLs in shipped files except in comments; no `analytics`, `gtag`, `XMLHttpRequest` to other origins |
| S-6 | `SCOPE-3` | no `Math.random` in `src/logic`, `src/game` (sim), `src/content` |
| S-7 | `PER-1` | every `localStorage` key literal starts with `tiny-studio-loops:` |
| S-8 | `A11Y-1`, `ARCH-8` | `index.html` viewport meta exact, no `user-scalable=no`/`maximum-scale=1`, no inline scripts, CSP meta present |
| S-9 | `ARCH-7` | importing each pure module in Node doesn't touch `window`/`document` |

### 14.3 DOM smoke & flow tests (`tests/e2e`, Playwright)

Projects: **webkit-iphone** (viewport 390×844, `deviceScaleFactor: 3`, `isMobile: true`, `hasTouch: true`, Safari UA) and **chromium-iphone** (same). Fixture states are injected with `page.addInitScript` writing `tiny-studio-loops:project` before load; base URL `http://localhost:<port>/tiny-studio-loops/`.

| ID | Assertion |
|----|-----------|
| E-1 | Loads at the subpath with zero console errors, zero `pageerror`, zero failed requests, zero requests to other origins |
| E-2 | Full happy-path playthrough by taps only (Runner + Sparkplug, then Collector + Blockyard): M1→M11 → Launch; timeline shows 11 done |
| E-3 | Reload mid-milestone restores exactly (same route, same inputs); Start Over two-step confirm erases and returns to M1; Cancel keeps everything |
| E-4 | Locked milestone hash routes redirect to home with the "Finish milestone *k* first" message |
| E-5 | M7: Atlas + many must-haves shows `COMMIT-4` message with links to M2/M3; cutting a must shows the M2 message; dependency-breaking move is refused with reason |
| E-6 | Cut Duck → in `#/play` no Duck button exists and ↓ does nothing; cut Level 3 → game ends after Level 2 with "You win!" |
| E-7 | M8: art (M9) stays locked until one fix is logged; after fix, M9 unlocks |
| E-8 | M9 before/after shows two canvases; greybox pixels sampled at the hero differ from styled when `art.hero` built |
| E-9 | M10 shows 3 testers with notes; fixing a note in M11 and launching shows higher "after" stars |
| E-10 | Offline: after first load and SW activation, `context.setOffline(true)` + reload → app boots and the game plays |
| E-11 | Speech stubbed via init script: entering a screen speaks heading text; tapping a choice speaks its label; toggling Read aloud off stops auto speech; with `speechSynthesis` deleted, Read to me is disabled-with-reason and no errors |
| E-12 | Audio stubbed: no AudioContext before first tap; mute toggle → no oscillators started; with AudioContext deleted, no errors |

### 14.4 Mobile viewport invariant tests (`tests/e2e/layout.spec.mjs`)

Run for **every** route (`#/home`, `#/m/1`…`#/m/11`, `#/play` for both templates, the launch screen, every dialog opened via fixtures) at widths 360, 390 and 430 (height 844, plus 390×664 for the game screen):

| ID | Covers | Assertion |
|----|--------|-----------|
| L-1 | `A11Y-3` | `scrollWidth ≤ innerWidth` |
| L-2 | `A11Y-2` | every visible interactive element ≥ 60×60 (bounding box, after scrolling into view) |
| L-3 | `A11Y-4`, `HUD-2` | no two visible interactive elements intersect; on the game screen HUD/controls don't intersect each other or the canvas |
| L-4 | `A11Y-5` | computed `touch-action` is `none` on canvas & game controls, `manipulation` on other buttons |
| L-5 | `HUD-1/3` | game screen: studio bar, HUD row, canvas, controls stacked in order, all within the viewport at 390×664, controls above safe-area bottom |
| L-6 | `A11Y-8` | exactly one `h1`; it is focused after route change; toggles expose `aria-pressed` |
| L-7 | touch | a `pointerdown` via `page.touchscreen.tap` on Jump makes the hero leave the ground (sim state exposed read-only on `window.__tinyStudioDebug` only when the URL has `?debug=1`) |

### 14.5 Definition of done for Stage 2

- All tests in §14 implemented with the listed IDs in test names, `npm test` and `npm run test:e2e` green on both Playwright projects.
- Manual check on a real iPhone (Safari) of one full playthrough, noted in PR #2.
- Any deviation from this contract is made by editing this file in PR #2 with a rationale line.
