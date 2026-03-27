# Project Context Memory

## What This Is
AI-powered SDLC agents for VSCode. Teams drop this folder into any project repo
and get GitHub Copilot-powered agents for every SDLC role.

## Agent-File Mapping (User Selects Role → Auto-loads these files)

| Role | Agent File | Instructions | Skills | Prompts |
|------|-----------|-------------|--------|---------|
| BA | business_analyst.agent | instructions/ba.instructions | ado_integration + confluence_reader | ba.prompt.md, ba-review.prompt.md |
| Architect | design_analyst.agent | instructions/architect.instructions | code_analysis + confluence_reader | design.prompt.md, design-review.prompt.md |
| Developer | developer.agent | instructions/developer.instructions | git_operations + code_analysis + code_generation | dev.prompt.md, code-review.prompt.md |
| QA | qa.agent + tester.agent | instructions/qa-engineer.instructions | git_operations + ado_integration | test.prompt.md, qa-review.prompt.md |
| Security | security_engineer.agent | instructions/security-engineer.instructions | code_analysis + git_operations | security.prompt.md |
| SRE | sre.agent | instructions/sre.instructions | code_analysis + elk_logging + monitoring + kafka | sre.prompt.md |
| DevOps | devops.agent | (global) | git_operations + ado_integration | devops.prompt.md |
| Tech Writer | tech_writer.agent | (global) | code_analysis + confluence_reader | tech-writer.prompt.md |
| PM | scrum_master.agent | (global) | ado_integration + confluence_reader | pm.prompt.md |

## Model Routing

- **Claude (claude-sonnet-4-6)**: All reasoning, planning, code generation, analysis
- **GPT-4.1**: Tool execution — ADO, Confluence, complex structured extraction
- **GPT-4.1-mini**: Lightweight tool calls — file listing, status updates, simple transforms

## File Type Roles

| Extension | Purpose | Rule |
|-----------|---------|------|
| `.agent` | Who the AI IS (persona, role, expertise) | One per job role |
| `.skills` | What tools the AI CAN USE | One per tool category (ADO, Kafka, ELK) |
| `.instructions` | HOW the AI must behave consistently | One per role, enforces standards |
| `.prompt.md` | WHAT task to perform (repeatable) | One per task type per role |

## SDLC Review Chain

Every change goes through this gate sequence:
1. BA Analysis → requirements + AC
2. Design → tech spec + API contracts
3. Development → code + tests
4. Code Review (optional peer review)
5. Test Generation → test suites
6. QA Review → full quality gate
7. Security Review → vulnerability scan
8. SRE Review → change impact + runbook
9. DevOps → PR + CI pipeline
