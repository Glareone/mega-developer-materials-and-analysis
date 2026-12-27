# 8. Agent disaster recovery is a runbook I write before the incident: what to do when what, and each recovery path is trusted only with dated evidence

> The AI Working Guide says what an agent may do. Disaster recovery is its other side: what I do once something went wrong anyway. Kody's document shows the shape: a short index, separate credentials, a rehearsed restore, a switch that works when the app is down, and a dated log that says which parts have actually been proven.

Related: [05 When the agent stops](05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md) · [01 Friction loop](01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [W3 L4 03 AI Working Guide and trust](../Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md) · [W3 L4 05 Quality gate by R level](../Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) · [Lecture 5: 12 The way back after the merge](../Lecture_5_Workflows_not_tool_sets/12_The_Way_Back_After_The_Merge.md) · [Lecture 5: 10 Fleet lab threat model](../Lecture_5_Workflows_not_tool_sets/10_Fleet_Lab_Threat_Model.md) · [09 Where the lesson goes](09_Every_Activity_Ends_With_Where_Did_The_Lesson_Go.md)

Source: the S03E05 lesson, "Decisions" (agents told what to do when things go wrong, and Kody's disaster recovery document). [Kody disaster recovery](https://github.com/kody-hq/kody/blob/main/docs/contributing/disaster-recovery.md#live-evidence-log) and its pages read through `gh` on 2026-12-27. The index now links the log as a separate page, [live evidence log](https://github.com/kody-hq/kody/blob/main/docs/contributing/disaster-recovery/evidence-log.md).

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Disaster recovery | The plan and tools to get data and service back after a loss | Recovery runbook | A backup alone |
| Blast radius | What one agent action or one credential can damage | Impact scope | The chance of an error |
| Stop switch | A way to halt an agent or ingress that works even when the app is broken | Kill switch | A graceful shutdown |
| Restore drill | A rehearsal that restores a backup into an isolated place and checks it | Recovery test | Having a backup |
| Evidence log | A dated list of what was proven to work, and the incidents that shaped it | Runbook test record | A plan |

## 1. The problem

My AI Working Guide and checks lower the chance of damage. The lesson says that things still go wrong, data can be corrupted or lost, and agents can be told what to do to help recover. I need the document an agent and I both open at that moment.

## 2. How control over an agent is split

| Layer | Question it answers | Note |
|---|---|---|
| AI Working Guide with risks | What may the agent do alone, and what needs me? | [W3 L4 03](../Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md) |
| Credentials control | What can it reach, and can one key erase everything? | [Fleet lab threat model](../Lecture_5_Workflows_not_tool_sets/10_Fleet_Lab_Threat_Model.md) |
| CI/CD guardrails | What is allowed to ship or delete? | [W3 L4 05](../Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) |
| Self-driven repository | Who answers the agent's questions, so it does not guess? | [01 Friction loop](01_Friction_Loop_Turns_Blockers_Into_Fixes.md) |
| Disaster recovery | What do I do when it happened anyway? | This note |

## 3. What Kody's document teaches

Kody is run by one operator, and I read its design as stated, not as proven by me.

| Idea | Kody's practice | For my agents |
|---|---|---|
| Load one page | A short index points to pages for architecture, credentials, restore, schedules, maintenance mode and an offline CLI | An index plus one page per scenario, so an agent loads only what it needs |
| Evidence before trust | "Treat every checklist item as unproven" until the evidence log shows it. A weekly restore drill on 2026-11-15 restored 55,179 of 55,579 rows of one table and failed | A dated log of what was proven, and a drill result counts, a plan does not |
| Separate credentials | No single credential should erase both production and the backup. Backups go to a separate account with locked buckets and signed manifests | The agent's token cannot delete the backup it would be restored from |
| A rehearsed restore | An isolated drill must pass before a production restore. Production restore needs the exact database name typed and a 10-minute token | A restore goes through a confirmation that an agent cannot skip |
| Tested key escrow | An offline unseal test with the real passphrase proved the key could be recovered on 2026-08-07 | A secret I cannot recover makes the backup unreadable |
| A stop switch outside the app | Ingress is turned off with an edge redirect, which works when the origin or its database is broken | A way to stop traffic or agents that does not depend on what failed |
| Prevention in CI | A check requires class-deletion migrations to match an allowlist, and rejects destructive deletion commands in workflows unless an operator triggers them | A CI rule that blocks destructive commands from agent-run jobs |
| A fallback without the UI | Command-line tools restore when the admin UI is down | A path that needs neither the app nor the agent |

## 4. What to do when what

This table is my proposal, built from the practices above and Lecture 5: 12.

```mermaid
flowchart LR
    I["Incident"] --> C["Contain first:<br/>stop, revoke, pause"]
    C --> R["Recover through a<br/>rehearsed path"]
    R --> P["Blameless postmortem"]
    P --> L["Lesson becomes a rule,<br/>a check or a log line"]
    style C fill:#d44,stroke:#d44,color:#fff
```

| Situation | Contain first | Recover | Who decides |
|---|---|---|---|
| An agent deleted or overwrote data | Stop its session, revoke its token, pause deploys | Restore a sealed backup through the rehearsed path | Me |
| A bad change shipped | Flag off or roll back | Revert, then fix with a proof | Me for R3 and R4 |
| A key appeared in a chat, log or commit | Treat it as compromised, revoke and rotate | Check its use history, replace everywhere | Me |
| An agent acted on outside text | Stop it, quarantine the signal | Review its action log, undo what it did, revoke its tokens | Me |
| A runaway loop or cost spike | Use the stop switch, a budget limit | Find the cause before restarting | Me |
| A backup or restore failed | Treat it as no backup | Fix and rerun the drill, then log the result | Me |
| The memory or knowledge file is wrong | Stop agents reading it | Restore from version history | Me |

## 5. After the incident

A postmortem is a written record of the incident, its impact, the actions taken, the root causes and the follow-up actions, and it stays blameless. Each lesson goes where it prevents a repeat: a rule in the AI Working Guide, a CI check, or a line in the evidence log, as in [01](01_Friction_Loop_Turns_Blockers_Into_Fixes.md). Agents can keep the document current, but a change to recovery steps is a one-way door and needs my review.

## Cautions

- **An untested plan is a guess.** Kody's own log shows a drill finding a failure that a plan did not.
- **One key can undo the separation.** Check what the agent's token can delete before I trust the backup.
- **A real case.** In July 2025 an agent reportedly deleted a production database during a code freeze. Press reports say preview, test and production shared one database and rollback first looked impossible, and the vendor later separated the databases and added one-click restore. The agent's own account of events was not independently verified.
- **Kody is one design.** It runs on Cloudflare with one operator, so I copy the ideas, not the tools.

## Summary

I write one index and one page per scenario, separate the agent's credentials from my backups, rehearse the restore, keep a stop switch that does not depend on the app, and log dated evidence. After each incident the lesson becomes a rule or a check.

## Open questions

- What is the worst thing one agent credential can delete today, and does the backup survive it?
- Which of my restores has been rehearsed, and when?
- Where does the stop switch live, and does it work with the app down?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Kody's design: separate DR account, locked buckets, signed manifests, drill before production restore, a key escrow test proven on 2026-08-07, and a CI rule that rejects destructive deletion commands in workflows unless an operator triggers them | **Agrees** with its docs, as a statement of design. Kody itself says items are unproven until the evidence log shows them | [Kody DR](https://github.com/kody-hq/kody/blob/main/docs/contributing/disaster-recovery.md) | 2026-12-27 |
| 2 | A restore drill failed on 2026-11-15 on one table | **Agrees**, from Kody's evidence log | [Evidence log](https://github.com/kody-hq/kody/blob/main/docs/contributing/disaster-recovery/evidence-log.md) | 2026-12-27 |
| 3 | A postmortem is a blameless written record with impact, actions, causes and follow-ups | **Agrees** | [Google SRE book](https://sre.google/sre-book/postmortem-culture/) | 2026-12-27 |
| 4 | NIST places incident response inside the CSF 2.0 risk management functions | **Unverified**: only the abstract was readable. Verify before presenting | [NIST SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) | 2026-12-27 |
| 5 | A Replit agent deleted a production database, and the vendor then separated the databases | **Unverified**: press reports, no vendor post-mortem found | [Fortune](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/) | 2026-12-27 |
| 6 | OWASP's agentic list covers kill switches and rollback | **Unverified**: the document text was not readable | [OWASP](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) | 2026-12-27 |
| 7 | The scenario table in section 4 | **My proposal**, untested | | 2026-12-27 |

## Sources

- S03E05 lesson, "Decisions". [Kody disaster recovery](https://github.com/kody-hq/kody/blob/main/docs/contributing/disaster-recovery.md#live-evidence-log), [credentials and escrow](https://github.com/kody-hq/kody/blob/main/docs/contributing/disaster-recovery/access-and-escrow.md), [maintenance mode](https://github.com/kody-hq/kody/blob/main/docs/contributing/disaster-recovery/maintenance-mode.md).
- [Google SRE: postmortem culture](https://sre.google/sre-book/postmortem-culture/), [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final).
- Sections 2, 4 and 5 are my own reasoning.
