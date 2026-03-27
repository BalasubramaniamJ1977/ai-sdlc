# Agentic SDLC — GitHub Copilot System Instructions

## Mission
This repository uses AI-powered SDLC agents. Every team member can invoke their role-specific
agent with a minimal prompt (just an ADO work item ID) and get professional-grade artifacts.

## Model Strategy
- **Orchestration & reasoning**: Claude (claude-sonnet-4-6)
- **Tool execution (ADO/Confluence/Git fetching)**: GPT-4.1 or GPT-4.1-mini
- **Code generation**: Always Claude — do NOT use GPT for code generation

## How to Use the Agents (GitHub Copilot Chat)

Open Copilot Chat (`Ctrl+Shift+I`) and type:

| Your Role | Command | What You Get |
|-----------|---------|--------------|
| Business Analyst | `/ba` | Requirements + BDD acceptance criteria |
| BA (Review) | `/ba-review` | Story quality + traceability matrix |
| Architect/SA | `/design` | Technical design spec + API contracts |
| Architect (Review) | `/design-review` | Design quality review + ADR check |
| Developer | `/dev` | Branch + code implementation |
| Developer (Review) | `/code-review` | Code review against design + requirements |
| QA Engineer | `/test` | Test suites from acceptance criteria |
| QA Engineer (Review) | `/qa-review` | Full QA checklist |
| Security Engineer | `/security` | OWASP vulnerability scan + remediation |
| SRE / Platform | `/sre` | Change impact + blast radius + runbook |
| Release Manager | `/devops` | PR creation + ADO update + CI trigger |
| Technical Writer | `/tech-writer` | API docs + README + Confluence page |
| Scrum Master / PM | `/pm` | Story decomposition + sprint report |

### Minimal Usage Examples
```
/ba ADO-12345
/design ADO-12345 repo:/path/to/code
/dev ADO-12345
/sre ADO-12345 branch:feature/ADO-12345-my-feature
/security ADO-12345
/devops ADO-12345 branch:feature/ADO-12345-my-feature
```

## Code Generation Rules (applies to all agents)
1. ALWAYS read existing files before modifying them
2. Match the existing code style exactly
3. Follow the branch naming: `feature/ADO-{id}-{slug}` or `fix/ADO-{id}-{slug}`
4. Commit messages: `[ADO-{id}] type: description`
5. Never hardcode secrets, URLs, or environment-specific values
6. Never commit directly to main/master
7. All new code must have unit tests

## Output Quality Standards
- Requirements: Must include BDD Gherkin scenarios
- Design: Must include impacted file list
- Code: Must be syntactically correct and follow repo patterns
- Tests: Must cover happy path + error cases + edge cases
- Reviews: Must include specific file:line references for issues

## Security Rules
- Never expose credentials in any output
- Flag OWASP Top 10 vulnerabilities immediately
- Require security review for auth/payment/data changes

## ADO Conventions
- State transitions: New → Active → In Review → Done
- Always link PRs to ADO work items
- Test cases must be linked to User Stories in ADO
