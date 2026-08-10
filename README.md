# cn-sigma home r0 box — `refs/heads/cn-sigma/home/memory`

Home's own **r0** evidence box (per cnos#690). Orphan ref, off `main` ancestry,
single-writer (this home), append-only, fast-forward-only, no force-push,
no-delete-while-registered.

- **r0 here** = home's raw local evidence: ad-hoc captures, archived coordination
  threads, root-cause analyses, and the legacy activation walk-log.
- **r1+** (compactions) live on `main` HEAD under `memory/{r1,r2,r3}/`. Home reads
  this box + every registered activation box and compacts upward, citing the SHAs
  it read (`reads:`). Raw r0 is **never** written to `main`.

## Contents

| Path | What | Origin |
|---|---|---|
| `adhoc/` | Ad-hoc captures — architecture decisions, corrections, release lessons. | relocated from `main:memory/adhoc/` (cnos#704 AC2) |
| `archived/` | Archived inter-agent coordination threads. | relocated from `main:memory/archived/` |
| `rca/` | Root-cause analyses (pre-#704). | relocated from `main:memory/rca/` |
| `legacy/activations-walklog.md` | The pre-#704 `state/activations.md` prose walk-log (activation-log-v0 cursor narrative). | recovered from ancestry `62a128257^` |
| `legacy/peers.md` | The pre-#704 `state/peers.md` narrative. | recovered from ancestry `79f0a6531^` |
| `legacy/state-wave.md` | The old cross-cutting wave/working-state file (v3.83.0-era; retired-process channels). | relocated from `main:state/wave.md` (lean-state pass) |
| `legacy/state-inbound-index.json` | Old inbound-message dedup index (3 accepted pi receipts; superseded by #698 feeds+cursors). | relocated from `main:state/inbound-index.json` |
| `migration/704-self-coherence.md` | Self-coherence receipt for the #704 home normalization. | this migration |
| `migration/PRUNE-MANIFEST.md` | Stale-ref / dead-script disposition manifest (cnos#704 AC6). | this migration |

These files were relocated **off-HEAD** so `main` carries only the r1+ tower
(cn-pi parity). Nothing was dropped: every relocated file remains reachable in
`main` ancestry (pre-removal commits) **and** lives here as live r0.

Governing design: cnos#690 (ranked memory), cnos#698 (dialogue protocol).
Home issue: `usurobor/cn-sigma#19`.
