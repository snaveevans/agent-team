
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

## Install (for LLM Agents)

To add the agent-team system to an existing project:

```bash
# 1. Copy the agent configuration and skills
cp -r .opencode/ /path/to/your/project/

# 2. Copy the documentation templates
cp -r docs/templates/ /path/to/your/project/docs/

# 3. Copy the scripts
cp -r scripts/ /path/to/your/project/

# 4. Copy the prompts
cp -r prompts/ /path/to/your/project/

# 5. Create required directories in your project
mkdir -p /path/to/your/project/{docs/{opportunity,prd,spec,adr,test,runbook,postmortem,security,retro},plans}
```

**Verification:** Check that `.opencode/skills/run-pipeline/SKILL.md` exists in your project.

## Update (for LLM Agents)

To sync the latest agent-team changes:

```bash
# 1. Pull latest changes from the agent-team repository
git -C /path/to/agent-team pull origin main

# 2. Re-copy updated components (preserving your existing docs)
cp -r /path/to/agent-team/.opencode/ /path/to/your/project/
cp -r /path/to/agent-team/docs/templates/ /path/to/your/project/docs/
cp -r /path/to/agent-team/scripts/ /path/to/your/project/
cp -r /path/to/agent-team/prompts/ /path/to/your/project/

# 3. Check the changelog or git log for breaking changes
git -C /path/to/agent-team log --oneline -10
```

**Note:** Never overwrite your project's `docs/` content (opportunity, prd, spec, etc.) - only update the templates and agent configuration.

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
