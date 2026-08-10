# Self-coherence receipt — #704 home normalization (review-fix round)

**Issue:** `usurobor/cn-sigma#19` (home-owned) ← migrated from `usurobor/cnos#704`.
**Doctrine:** cnos#690 (ranked memory), cnos#698 (dialogue protocol).
**Predecessor PR:** #18 (structural shell; superseded). This round applies the β
review of #18 (REQUEST CHANGES: D1–D3, C1–C5, B2).
**Writer:** cn-sigma@home.

## What this round changed (against PR #18 head `ed35583`)

The #18 shell was structurally right but shipped a tree that contradicted its own
docs and left raw r0 on HEAD. This round makes the tree, the docs, and the receipt
agree — and completes the AC2 relocation #18 deferred.

| Change | Before (#18) | After (this branch) |
|---|---|---|
| `main:memory/` | README + r1 + r2 + r3 + **adhoc(233) + archived(10) + rca(4)** | README + r1 + r2 + r3 **only** (cn-pi parity) |
| raw r0 (adhoc 233 + archived 10 + rca 3) | on HEAD | relocated to `cn-sigma/home/memory` box (this ref) |
| 4th rca (`704-home-normalization.md`, the #18 receipt) | on HEAD | superseded by this receipt; **not** relocated; ancestry-only at `ed35583` (see proof below) |
| `cn-sigma/home/memory` box | empty (README only) | holds `adhoc/`, `archived/`, `rca/`, `legacy/`, `migration/` |
| `README.md` router | pointed bodies at deleted `.cn-sigma/` wrapper (404) | unwrapped layout; `spec/`, `memory/{r1,r2,r3}`, `state/` |
| `memory/README.md` | claimed r0 off-HEAD at nonexistent `../_r0-box/` | truthful; r0 → `cn-sigma/home/memory` ref |
| `state/*.yaml` `_r0-box/` pointers | dangling | repointed to the box ref (`legacy/…`) |
| walk-log | claimed relocated, actually only in stripped ancestry | recovered to `legacy/activations-walklog.md` (zero loss) |
| `.cn-sigma/` in live spec/state docs | 18 strings (OPERATOR 10, PERSONA 3, hub 1, activations 4) | 0 live routing pointers |
| log-v0 walk protocol in OPERATOR.md | live (a 2nd comms protocol) | retired; supersession note → #698/#690 (AC7) |

## Zero content loss (proof)

**246 substantive r0 files relocated** — `adhoc` 233 + `archived` 10 + `rca` 3.
These are **dual-reachable**: live on this box **and** reachable in `main` ancestry
at pre-removal commits (`git ls-tree` blob hashes identical — box `adhoc/archived/rca`
trees match `#18:.cn-sigma/threads/*` byte-for-byte). Relocation is
**copy-to-box then strip-from-HEAD**, not delete.

**One rca file is superseded, not relocated (disposition):**
`memory/rca/704-home-normalization.md` — the **prior #18 self-coherence receipt**,
which described a tree that never shipped (the very defect the β review of #18 named,
C1). It is **superseded by this receipt** and intentionally **not** placed on the
box: preserving a known-false receipt as live r0 would re-introduce the incoherence.
It remains recoverable in `main` ancestry at `ed35583` (ancestor of the head). So of
the 4 files under `#18:memory/rca/`, **3 relocate** to `rca/` here; **1 is
superseded** and ancestry-only by design. No substantive r0 is ancestry-only.

The v0 walk-log (124 KB) was recovered from ancestry `62a128257^` and the old
`state/peers.md` from `79f0a6531^`; both now live under `legacy/`.

## AC status (cnos#704 / cn-sigma#19)

| AC | Status | Evidence |
|---|---|---|
| AC1 hub at root, no `.cn-sigma/` wrapper | ✅ | tree unwrapped; 0 live `.cn-sigma/` routing pointers in HEAD docs |
| AC2 sprawl collapsed; HEAD = tower+spec+state+scripts; r0 off-HEAD, no loss | ✅ | `main:memory/` = README+r1+r2+r3; r0 on this box; dual-reachable |
| AC3 registries compact, no heartbeat; walk history off-HEAD | ✅ | `activations.yaml`+`peers.yaml`; cursors off-main on `cn-sigma/home/state` (cn-pi parity, supersedes #704's literal on-HEAD cursors.yaml); walk-log in `legacy/` |
| AC4 home r0 box is orphan single-writer | ✅ | `cn-sigma/home/memory` orphan (no merge-base with main), now populated |
| AC5 PERSONA/OPERATOR normalized identity | ✅ | carried from #18, verified; ref-creation policy present |
| AC6 prune manifest | ✅ | `migration/PRUNE-MANIFEST.md` (this box) |
| AC7 no two live comms protocols | ✅ | log-v0 walk protocol retired in OPERATOR.md with #698/#690 supersession pointer |

## Known caveats

- `state/` still carries `backlog.md`, `inbound-index.json`, `remote-threads.md`,
  `runtime.md`, `wave.md` beyond the cn-pi-lean `activations.yaml`+`peers.yaml`.
  These were not flagged by the β review and are retained (pruning unflagged state
  risks silent drop); a lean-state pass can follow.
- `main` runs no CI (`.github/` retired with the wake/notify process). Justified;
  a home-structure check is filed as a follow-up (B2).
- Historical `.cn-sigma/` strings remain inside `memory/r1/*` reflections — these
  are dated narrative describing the past layout, not live pointers; rewriting them
  would falsify history. Left intact by design.
