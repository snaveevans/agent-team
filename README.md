
# Solo SDLC Agent Team

A cohesive system of AI agents, templates, and prompts for running a full SDLC loop as a solo engineer. Agents produce and verify artifacts; you approve decisions and merges.

## How it works

Three layers compose together (see `docs/ARCHITECTURE.md` for details):

1. **Agent definitions** (`.opencode/agent/`) — persona, philosophy, constraints
2. **Task prompts** (`prompts/`) — specific instructions per task with gate checks
3. **Templates** (`docs/templates/`) — canonical output structure (source of truth)

Templates define the output structure. Prompts define the task. Agents fill templates with rigor.

## Agents

| Agent | Purpose |
|---|---|
| **product-manager** | Opportunity briefs + PRDs with tight scope and measurable metrics |
| **system-architect** | Specs, ADRs, and implementation plans |
| **spec-executor** | Code implementation in small, reviewable increments |
| **reviewer** | Code review with MERGE / MERGE WITH COMMENTS / NO MERGE verdicts |
| **qa** | Test plans tied to acceptance criteria |
| **security** | STRIDE threat models with concrete mitigations |
| **critic** | Stress-tests documents for clarity, scope, and feasibility |

## Pipeline

The feature pipeline (defined in `solo-sdlc-agentic-process.md`, orchestrated via the `run-pipeline` skill):

1. **Opportunity Brief** — problem + success metric + constraints
2. **PRD** — user stories + non-goals + acceptance criteria
3. **Spec + ADRs + Plan** — data model + API contracts + failure modes
4. **Threat Model** — STRIDE analysis + mitigations
5. **Test Plan** — happy path + edge cases + observability checks
6. **Build** — code in small PRs, one milestone at a time
7. **Review** — correctness, security, operability
8. **Release** — runbook + telemetry + rollout
9. **Retro** — did the metric move? what to improve?

## Folder layout

- `docs/opportunity/` — problem/opportunity briefs
- `docs/prd/` — PRDs (feature scope + success metrics)
- `docs/spec/` — engineering specs (system/API/data)
- `docs/adr/` — Architecture Decision Records
- `docs/test/` — test plans
- `docs/runbook/` — operational runbooks
- `docs/postmortem/` — incident postmortems
- `docs/security/` — threat models (STRIDE)
- `docs/retro/` — retrospectives
- `plans/` — implementation plans

## Quickstart

```bash
# Create a new document from a template
./scripts/new_doc.sh <type> "<slug>"

# Available types:
# opportunity, prd, spec, adr, adr-light, testplan,
# runbook, postmortem, threat-model, retro, plan
```

## Naming conventions

- `YYYYMMDD-slug.md` for opportunity briefs, retros, and postmortems
- `<slug>.md` for PRDs, specs, runbooks, and plans
- `NNNN-title.md` for ADRs
- `<slug>-testplan.md` for test plans
- `<slug>-threat-model.md` for threat models

## Key files

- `solo-sdlc-agentic-process.md` — the full process (for humans)
- `docs/ARCHITECTURE.md` — how agents, prompts, and templates compose
- `docs/AGENT-CONVENTIONS.md` — output format and gate conventions
- `.opencode/skills/run-pipeline/SKILL.md` — pipeline orchestration skill
- `.opencode/skills/new-doc/SKILL.md` — document scaffolding skill
