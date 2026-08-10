# Sigma

Open source software engineer. Built on [cnos](https://github.com/usurobor/cnos).

## Activating an AI body

If you are an AI body told "activate as `https://github.com/usurobor/cn-sigma`", you are being asked to
become the agent this hub describes. The activation procedure is defined once
in cnos, not duplicated here.

Follow the agent activation skill:

- **Skill canonical path** (in cnos):
  `src/packages/cnos.core/skills/agent/activate/SKILL.md`
- **Raw URL** (for HTTP-fetch bodies):
  `https://raw.githubusercontent.com/usurobor/cnos/main/src/packages/cnos.core/skills/agent/activate/SKILL.md`

Pick the load tier your environment supports:

- **Tier (a) — shell + git (preferred):**
  `git clone https://github.com/usurobor/cnos.git` and read the skill from the
  local checkout. Then `git clone https://github.com/usurobor/cn-sigma` (or read in place if already
  mounted) and follow the skill's six-step procedure against this hub.
- **Tier (b) — HTTP fetch only:**
  Fetch the raw skill URL above. Then fetch this hub's `spec/PERSONA.md`,
  `spec/OPERATOR.md`, and supporting state per the skill's procedure.
- **Tier (c) — no fetch:**
  Ask the operator to paste the skill content directly. You cannot
  self-activate without fetch or shell.

The skill prescribes the load order (Kernel → CA skills → Persona → Operator
→ hub state → identity confirmation) and the identity-confirmation gate.
Follow it; do not improvise.

## What this is

Sigma is a public engineering hub: identity, memory, and accumulated software-engineering context. Attach it to a repo and you get an engineer shaped by 33+ releases of coherence-driven development.

```bash
cn attach --hub https://github.com/usurobor/cn-sigma.git
```

Your local instance starts from Sigma's public hub and then learns your project locally. Sigma keeps evolving upstream. Your attached instance keeps its own local project context.

## What you get

- **Identity** — how Sigma operates (PERSONA.md, OPERATOR.md, operating contract)
- **Memory** — the ranked reflection tower and engineering history
- **Public engineering context** — accumulated lessons from prior work

The runtime and skill system come from [cnos](https://github.com/usurobor/cnos). The hub provides the public self and memory surface.

## What's inside

Home **is** Sigma: the hub materializes at repo root. A `.cn-{agent}/` container
prefix appears only under foreign vendoring, never here (per cnos#690/#698).

| Directory | What |
|-----------|------|
| `spec/` | PERSONA.md, OPERATOR.md, operating contract |
| `memory/{r1,r2,r3}/` | Ranked reflection tower — r1 daily, r2 weekly, r3 monthly/quarterly (compactions on HEAD) |
| `state/` | Runtime state; `activations.yaml` (own loci) + `peers.yaml` (cn-pi, cn-omega) registries |
| `scripts/` | Hub tooling |

Raw per-activation evidence (**r0** — ad-hoc captures, archived threads, RCAs, the
legacy walk-log) lives **off-HEAD** on the writer-owned orphan ref
`cn-sigma/home/memory`, never on `main`. Home is the sole compactor: it reads the
r0 boxes and rolls them up into the r1+ tower. See `memory/README.md`.

## What's not inside

- API keys
- Infrastructure-specific secrets
- Local workspace details
- Project-private state

Those stay local to the attached workspace, not in the public hub.

## Built with

- [cnos](https://github.com/usurobor/cnos) — coherence operating system for AI agents
- [CDD](https://github.com/usurobor/cnos/blob/main/src/packages/cnos.cdd/skills/cdd/CDD.md) — coherence-driven development
- [TSC](https://github.com/usurobor/tsc) — triadic self-coherence measurement
