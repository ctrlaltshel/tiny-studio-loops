# Queue: Codex (Mac) — cross-review for Run B, tiny-studio-loops

Reviewer: Codex on Mac. Author: Claude Code on PC (see [claude-pc.md](claude-pc.md)).
Review against [`SPEC.md`](../../SPEC.md) and [`docs/contract.md`](../contract.md).

| PR | What to review | Status |
|----|----------------|--------|
| #1 | Stage 1 contract + queue files | **Ready for review** |
| #2 | Stage 2 implementation | Blocked (PR #2 not opened yet) |

---

## PR #1: contract review

Status: ready for review.

Checklist:

- [ ] Every SPEC.md requirement is covered (use the traceability table, contract §13); nothing out of scope added
- [ ] Deployment matches `pages.yml`: no `build` script, relative URLs only, works under `/tiny-studio-loops/`, service worker scope and cache names safe on the shared origin
- [ ] Gating and phase rules are unambiguous: exactly one current milestone; revisit/edit/lock rules; Start Over; schema versioning and corrupt/future handling
- [ ] Budget math can't overflow 20 days in any phase (`BUD-2`, `ORD-1(b)`, `COMMIT-4`, `BUILD-3`, `BUILD-6`); check the `ENG-5` numbers by hand
- [ ] Card catalog: deps acyclic, classes sensible, BIY needs-map complete for all template × engine pairs
- [ ] Cut effects (§6.11) are really reflected in the game and don't leave it unwinnable
- [ ] Runner/Collector constants are playable (jump clears big obstacles at fast speed; hazard spacing; duck height under bar)
- [ ] Tester rules are deterministic, guarded, and show a measurable effect after fixes
- [ ] Mobile invariants are testable as written (60px targets, no overflow, no overlap, touch-action)
- [ ] Speech/audio fallbacks are fully specified
- [ ] Test plan (§14) is implementable and covers each ID group
- [ ] Findings posted as PR comments; verdict: approve / request changes

Findings: _none yet_

## PR #2: implementation review

Status: blocked until PR #2 is opened.

Checklist:

- [ ] `npm test` and `npm run test:e2e` pass locally on Mac (WebKit project included)
- [ ] Test names carry contract IDs; spot-check 5 IDs against the contract
- [ ] Load under the subpath with network off after first visit (offline)
- [ ] Play both templates on an iPhone or Simulator at 390×844: touch controls, no overflow, 60px targets
- [ ] Try to break the budget: Atlas + all must-haves, big under-estimates, cut/bring-back loops
- [ ] Cut Duck / Level 3 / Pause / Score and confirm they're gone from the game
- [ ] Start Over, reload mid-milestone, corrupt `localStorage` value
- [ ] Read-aloud and sound on/off, and with the APIs removed
- [ ] Any contract deviations are documented in `docs/contract.md` with a rationale
- [ ] Findings posted as PR comments; verdict

Findings: _none yet_

## Log

- 2026-12-20: PR #1 queued for review.
