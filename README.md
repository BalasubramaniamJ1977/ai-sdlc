# 🏭 Agentic SDLC — AI-Powered Software Delivery

> **Drop this folder into any project repo. Every team member gets an AI agent for their role.**

AI-powered SDLC agents for VSCode. Each job role has a dedicated agent that auto-loads
the right persona (`.agent`), tools (`.skills`), behavior rules (`.instructions`), and
task prompts (`.prompt.md`). Just provide an ADO work item ID.

---

## Quick Start (2 minutes)

### 1. Copy to your project
```
Copy this folder (or clone it as a submodule) into your project repo root.
```

### 2. Configure credentials
```bash
cp .env.example .env
# Edit .env with your ADO PAT, Anthropic API key, OpenAI API key, Confluence token
```

### 3. Open in VSCode
```bash
code agentic-sdlc.code-workspace
# Install recommended extensions when prompted
```

### 4. Use your role's agent
Press `Ctrl+Shift+I` to open GitHub Copilot Chat, then type your role's slash command:

```
/ba ADO-12345
```

That's it. The agent handles everything else.

---

## Role → Agent Mapping

Choose your role. Type the command. The agent loads your persona, tools, and task automatically.

| Your Role | Slash Command | What You Get |
|-----------|--------------|--------------|
| **Business Analyst** | `/ba ADO-{id}` | Requirements doc + BDD acceptance criteria |
| **BA (Review)** | `/ba-review ADO-{id}` | Story quality + traceability matrix + sprint readiness |
| **Solutions Architect** | `/design ADO-{id}` | Technical design spec + API contracts + data models |
| **Architect (Review)** | `/design-review ADO-{id}` | API contract review + architecture quality check |
| **Developer** | `/dev ADO-{id}` | Branch + implementation + tests (reads codebase first) |
| **Developer (Review)** | `/code-review ADO-{id}` | Code review against design + requirements |
| **QA Engineer** | `/test ADO-{id}` | Unit + integration + E2E test suites |
| **QA (Gate Review)** | `/qa-review ADO-{id}` | Full quality gate: requirements, code, security, tests |
| **Security Engineer** | `/security ADO-{id}` | OWASP Top 10 scan + secrets detection + threat model |
| **SRE / Platform** | `/sre ADO-{id}` | Blast radius + SLO impact + observability gaps + runbook |
| **Release Manager** | `/devops ADO-{id}` | PR creation + ADO state update + CI trigger |
| **Technical Writer** | `/tech-writer ADO-{id}` | API docs + README + ADR + Confluence page |
| **Scrum Master / PM** | `/pm ADO-{id}` | Story decomposition + sprint report + DoD check |

---

## How It Works

### File Type Architecture

Each agent role automatically loads the right combination of files:

```
User selects role (e.g., BA)
    ↓
agents/business_analyst.agent    ← Who the AI IS (persona: "Senior BA, 10+ years")
    ↓
instructions/ba.instructions     ← How it MUST behave (never assume, always cite source)
    ↓
skills/ado_integration.skills    ← What tools it CAN USE (ADO API, fetch work items)
skills/confluence_reader.skills  ← What tools it CAN USE (read Confluence pages)
    ↓
.github/prompts/ba.prompt.md     ← WHAT task to perform (step-by-step analysis template)
```

| File Type | Purpose | One per |
|-----------|---------|---------|
| `.agent` | Defines **persona** — who the AI is, expertise, tone | Job role |
| `.instructions` | Defines **behavior rules** — always/never rules, quality standards | Job role |
| `.skills` | Defines **tool capabilities** — ADO, Confluence, Kafka, ELK, Git | Tool category |
| `.prompt.md` | Defines **task template** — reusable step-by-step prompt | Task type |

### Model Routing

| Task | Model | Why |
|------|-------|-----|
| Planning, analysis, code generation | **Claude** (claude-sonnet-4-6) | Best at complex reasoning |
| ADO/Confluence/Git API calls | **GPT-4.1** | Fast, cost-effective tool execution |
| File listing, status updates | **GPT-4.1-mini** | Lightweight, cheap |

---

## SDLC Pipeline

The full delivery cycle with all quality gates:

```
ADO Work Item Created
      ↓
[BA Agent] → Requirements + BDD Acceptance Criteria
      ↓
[Architect Agent] → Technical Design Spec + API Contracts
      ↓
[Developer Agent] → Feature Branch + Implementation + Tests
      ↓
[Code Review] → Peer review against design (optional)
      ↓
[QA Agent] → Test Suites generated
      ↓
[QA Review Agent] → Full Quality Gate (PASS / FAIL)
      ↓
[Security Agent] → OWASP scan + secrets detection
      ↓
[SRE Agent] → Change Impact + Blast Radius + Runbook
      ↓
[DevOps Agent] → PR Created + ADO updated + CI triggered
      ↓
Human Reviewer → Approves + Merges PR
      ↓
[Tech Writer] → API docs + Confluence + Changelog updated
```

**Every stage feeds into the next. Only proceed when each gate passes.**

---

## Available Skills (Tool Integrations)

| Skills File | Integrations |
|-------------|-------------|
| `skills/ado_integration.skills` | Azure DevOps work items, test plans, pipelines |
| `skills/confluence_reader.skills` | Atlassian Confluence pages, search |
| `skills/git_operations.skills` | Git branch, commit, PR creation (GitHub/ADO) |
| `skills/code_analysis.skills` | Repo structure, file analysis, dependency mapping |
| `skills/code_generation.skills` | Claude-powered code generation |
| `skills/kafka.skills` | Kafka topics, schema registry, consumer lag |
| `skills/elk_logging.skills` | Elasticsearch/Kibana log search, observability |
| `skills/monitoring.skills` | Prometheus/Grafana/Datadog SLO, alerts, dashboards |

---

## Usage Examples

### Business Analyst
```
/ba ADO-12345
Confluence URLs: https://yourorg.atlassian.net/wiki/spaces/ARCH/pages/123456
Solution Intent: https://yourorg.atlassian.net/wiki/spaces/ARCH/pages/654321
```
→ Produces: `requirements.md` + `acceptance_criteria.feature` + ADO comment

### Developer
```
/dev ADO-12345
```
→ Reads codebase → Creates `feature/ADO-12345-add-payment-service` → Implements + tests → Commits

### SRE Change Impact
```
/sre ADO-12345
Branch: feature/ADO-12345-add-payment-service
Focus: blast-radius
```
→ Produces: Service dependency map + SLO impact + observability gaps + deployment runbook

### Full Pipeline (Orchestrated)
Run agents in sequence. Each agent picks up the previous agent's output from ADO/context:
```
1. /ba ADO-12345
2. /design ADO-12345
3. /dev ADO-12345
4. /test ADO-12345
5. /qa-review ADO-12345
6. /security ADO-12345
7. /sre ADO-12345
8. /devops ADO-12345 branch:feature/ADO-12345-...
```

---

## Configuration

### `.env` file (required)
```bash
# LLM
ANTHROPIC_API_KEY=sk-ant-...    # Claude for orchestration + code
OPENAI_API_KEY=sk-...           # GPT-4.1/mini for tool execution

# Azure DevOps
ADO_ORGANIZATION_URL=https://dev.azure.com/your-org
ADO_PROJECT=YourProject
ADO_PAT=your_ado_pat

# Confluence
CONFLUENCE_URL=https://yourorg.atlassian.net
CONFLUENCE_API_TOKEN=your_token

# Source repo
TARGET_REPO_PATH=/path/to/your/source/repo
```

### VSCode (keyboard shortcut to open tasks)
`Ctrl+Shift+P` → `Tasks: Run Task` → Select agent task

---

## Project Structure

```
.github/
  copilot-instructions.md       ← Global rules for all agents (loaded automatically)
  prompts/
    ba.prompt.md                ← /ba — Business analysis
    ba-review.prompt.md         ← /ba-review — Story quality review
    design.prompt.md            ← /design — Technical design
    design-review.prompt.md     ← /design-review — Design review
    dev.prompt.md               ← /dev — Implementation
    code-review.prompt.md       ← /code-review — Code review
    test.prompt.md              ← /test — Test generation
    qa-review.prompt.md         ← /qa-review — QA gate
    security.prompt.md          ← /security — Security scan
    sre.prompt.md               ← /sre — Change impact
    devops.prompt.md            ← /devops — PR + CI
    tech-writer.prompt.md       ← /tech-writer — Documentation
    pm.prompt.md                ← /pm — PM/Scrum tools

agents/                         ← Persona definitions (.agent)
  business_analyst.agent
  design_analyst.agent
  developer.agent
  tester.agent / qa.agent
  sre.agent
  security_engineer.agent
  tech_writer.agent
  scrum_master.agent
  devops.agent

skills/                         ← Tool capability definitions (.skills)
  ado_integration.skills
  confluence_reader.skills
  git_operations.skills
  code_analysis.skills
  code_generation.skills
  kafka.skills
  elk_logging.skills
  monitoring.skills

instructions/                   ← Behavior rules per role (.instructions)
  ba.instructions
  architect.instructions
  developer.instructions
  qa-engineer.instructions
  sre.instructions
  security-engineer.instructions
  global.instructions
  roles.instructions

.vscode/
  tasks.json                    ← One-click agent launch via Ctrl+Shift+P
  settings.json                 ← File type associations, editor config
  extensions.json               ← Recommended extensions
  snippets/sdlc-prompts.code-snippets  ← Auto-complete for slash commands

config/
  agents_config.yaml            ← Model routing + agent configuration
  models_config.yaml            ← LLM model definitions

.env.example                    ← Template for credentials
agentic-sdlc.code-workspace     ← Open this in VSCode
```

---

## Contributing

To add a new role or skill:
1. Create `agents/new_role.agent` with persona definition
2. Create `instructions/new-role.instructions` with behavior rules
3. Add `skills/new_tool.skills` if new tool integration needed
4. Create `.github/prompts/new-role.prompt.md` with task template
5. Add the slash command to `.github/copilot-instructions.md`
6. Add VS Code task to `.vscode/tasks.json`

---

## License
MIT — use freely, adapt to your team's needs.
#   a i - s d l c  
 