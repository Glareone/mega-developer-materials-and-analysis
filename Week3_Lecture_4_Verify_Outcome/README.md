# Week 3, Lecture 4: Verifying product outcomes

> I match the evidence to the risk and the kind of change, capture it from the real build so the agent's report is not the evidence, and write the ticket so the agent can be checked against it.

Source: the S03E04 lesson text and transcript, kept in `lecture_records/`. Related: [Week 3, Lecture 3: AI-native product development](../Week3_Lecture_3_AI_Native_Product_development/README.md) · [Week 3, Lecture 2: Translating intent into agent work](../Week3_Lecture_2_SDLC_Development_Environment/README.md) · [root README](../README.md)

## What this lecture covered

```mermaid
flowchart LR
    A["Acceptance:<br/>agreement, evidence, done"] --> V["Verification:<br/>an agentic lab,<br/>routines, clips"]
    V --> D["System diff:<br/>see what changed"]
    D --> R["Review:<br/>agents, then learnings"]
    R --> G["Quality gates:<br/>deterministic checks"]
    G --> H["Human approval<br/>at the one-way door"]
    style A fill:#d44,stroke:#d44,color:#fff
    style G fill:#d44,stroke:#d44,color:#fff
```

## Notes

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [01](01_PR_Changes_And_R1-R4_Level_Of_Trust.md) | Evidence matches the risk and the kind of change, and it is captured from the real build | The confidence curve and three levels, the acceptance table, how agents forge proof (ImpossibleBench, EvilGenie, mutation checks), when I review and when I delegate, how deep I read a PR from broad to narrow (system diff) | evidence, system diff, one-way door, acceptance table, reward hacking, mutation check, missing tool |
| [02](02_JIRA_Ticket_What_To_Add_And_Why.md) | A ticket written for an agent holds Gherkin criteria, a split Definition of Done and the door | A Jira ticket template, Cucumber's Gherkin rules, what Atlassian reports, bad and good ticket | ticket, Gherkin, Definition of Done, out of scope, door |
| [03](03_AI_Working_Guide_And_Trust.md) | The AI Working Guide levels say who acts, the confidence curve says how much proof, and the higher one wins | My R1 to R4 against the curve, where they disagree, evidence for R4 advice, what I add to the guide | AI Working Guide, R1 to R4, authority, door, cost |
| [04](04_System_Diff_Skill.md) | The system-diff skill turns one PR into a page I can decide from, and a script checks what a script can | The five-layer page, the flow with a checker and a cold read, six design choices worth keeping, where it connects to my earlier notes on showing a change | system diff, skill, broad to narrow, checker, cold read |
| [05](05_Quality_Gate_By_R_Level.md) | The quality gate is the same for every change, and the R level decides what I add on top | Kody's gate and its house rules, the gate by R level, the two loops that keep it useful, the same checks in Python, C# and TypeScript | quality gate, final check, house rule, R1 to R4, ruff, mypy, dotnet format |

## Review reminders

| File | Name | What to review | Keywords | Note |
|---|---|---|---|---|
| [2026-12-20-adjust-my-project-process-to-evidence-by-risk-s03e04-note-01.md](../notes_for_later_use/2026-12-20-adjust-my-project-process-to-evidence-by-risk-s03e04-note-01.md) | Adjust my real project's process to evidence by risk | Map R1 to R4 to the levels, add evidence per level and the door to the ticket, add the acceptance table to the PR, keep evidence out of the agent's hands, and a small test where an agent drafts the guide's evidence chapter and the change steps from my last PRs | evidence, risk level, door, Gherkin, acceptance table | 01 |
| [2026-12-20-use-system-diff-on-my-repos-s03e04-note-04.md](../notes_for_later_use/2026-12-20-use-system-diff-on-my-repos-s03e04-note-04.md) | Use the system-diff skill on my repos | Check upstream for a newer version, run it on this repo's lecture branch, then on three work PRs of different levels and compare with the raw diff | system diff, skill, PR review, level | 04 |
| [2026-12-20-adjust-my-r1-r4-matrix-s03e04-note-03.md](../notes_for_later_use/2026-12-20-adjust-my-r1-r4-matrix-s03e04-note-03.md) | Adjust my R1 to R4 matrix | R3 for multi-service changes confirmed by an engineer, R4 for one-way changes (migration, onboarding, offboarding) that a feature flag cannot cover, and the five questions to settle first | R1 to R4, one-way door, contract, feature flag | 03 |
| [2026-12-20-write-a-polyglot-quality-gate-script-s03e04-note-05.md](../notes_for_later_use/2026-12-20-write-a-polyglot-quality-gate-script-s03e04-note-05.md) | Write a quality gate script for Python, C# and TypeScript | Pin the packages per language, write one script that runs the base gate side by side with one verdict, add the R-level extras, and prove each check fails on a deliberately broken example | quality gate, ruff, mypy, dotnet format, pip-audit, final check | 05 |
