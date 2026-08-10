# Prune manifest — cn-sigma #704 (cnos#704 AC6)

Stale branches, PRs, and dead scripts with disposition. **The migration cell
deleted nothing** — δ (cn-omega, Axiom's agent, admin rights) executed the ref
deletions on operator approval; receipt `msg-cn-omega-home-sigma-prune-complete-12`
on `cn-omega/home/dialogue`, 2026-08-05.

## Refs deleted by δ/omega (prior tips recorded for audit)

| Ref | Prior tip | Why |
|---|---|---|
| `refs/heads/feat/wake-walker-v1` | `eedc76c6` | retired wake-walker experiment |
| `refs/heads/feat/wake-notify-walker` | `efe4f061` | retired notify-walker experiment |
| `refs/heads/feat/notify-telegram-script` | `ee8957d8` | dead notify script |
| `refs/heads/feat/cnos-448-migration` | `81055c10` | stale migration branch |
| `refs/heads/coherer-watch` | `ccbda54f` | closed PR #9 head |
| `refs/heads/claude/cn-sigma-activation-gwxlt3` | `f4e11c8d` | stale activation branch |
| `refs/heads/claude/review-context-EbgR2` | `37cdbfb8` | stale review-context branch |
| `refs/cn/msg/sigma/19d5249d681-671a@sigma` | `d7488b98` | out-of-grammar experimental msg ref (ref-pollution; see OPERATOR.md ref-creation policy) |

Post-delete enumeration confirmed none reachable. PR #9 auto-closed on head delete.
Prior tips are audit-only; deletions are not recoverable via ordinary remote names
(operator rollback bundles retain the bytes).

## Dead scripts / workflows removed on-branch

| Path | Disposition |
|---|---|
| `.github/workflows/claude-wake.yml` | removed (#18) — retired wake process |
| `.github/workflows/notify-script-test.yml` | removed (#18) — exercised deleted notify script |
| `.github/workflows/notify-smoke.yml` | removed (#18) — read deleted notification-targets state |
| `.cn-sigma/scripts/*` notify/wake tooling | removed in the #704 pristine-cleanup (reachable in ancestry) |

## Preserved (verified untouched)

`main`, `claude/704-normalize-home` (evidence branch @ `9942fc25`),
`claude/epic-gauss-5fjs9q`, and `cn-sigma/home/{dialogue,memory,state}`.

## Policy established (2026-08-05)

Agents MUST NOT create Git refs outside the ratified #690/#698 grammar
(`cn-<agent>/<locus>/{dialogue,memory,state}`) without operator approval. Refs are
not a routing tool. Recorded in `spec/OPERATOR.md`.
