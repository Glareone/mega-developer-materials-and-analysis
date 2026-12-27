# 10. Feedback structures for agents: let the agent use the app and see what happens, in the sandbox and in production, with production read-only

> Agents need real-time data about the system, and software rarely offers it. I decide what an agent must see, then extend the system to deliver it. In the sandbox the agent drives the app and observes it. In production it only reads signals. Both feed proof and trust.

Related: [04 Verification skills](04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [05 Verification evidence](05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) · [06 Background agents](06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md) · [08 Product engineer position](08_Product_Engineer_Position_Within_Organization.md) · [Research 02: four proposals, proposal C](../real_researchers/01_Why_Clients_Pay_For_A_Personalized_Agent/02_Four_Proposals_To_Make_The_Agent_Worth_Paying_For.md) · [W3 L5 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md)

Source: S03E03 lesson, section "Feedback" and its figure 9, and the vendor pages linked in the fact-check, read 2026-12-19. I ran nothing.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Drive | The agent acts in the app: click, type, sign in | Browser automation | Calling the app's API only |
| Observe | The agent reads the result: screenshots, logs, recordings | Telemetry | A log file nobody reads |
| Proof | Before and after evidence that the agent attaches, with the checks that passed | Evidence | The agent's own report |
| Signal | A read-only fact from production: error, session replay, user feedback | Production telemetry | A command |
| Test user and fake services | Safe accounts and stand-ins so the sandbox acts without touching real data | Test fixtures | A copy of production data |

## 1. The problem

An agent that can only read code cannot tell whether the app works. The lesson says the data it needs rarely exists, so I decide what is needed and rebuild or extend the system to provide it, for agents and not for me. It stresses this is more than a logger.

## 2. The model

![The agent drives and observes the app in a sandbox, attaches proof, and reads production signals read-only](img/signals-and-events.png)

```mermaid
flowchart LR
    A["Agent"] -->|"drive: click, type, sign in"| S["App in the sandbox"]
    S -->|"observe: screenshots, logs, recordings"| A
    A -->|"attaches"| P["Proof: before and after, checks passed"]
    S -->|"ships"| L["Live app, read-only"]
    L -->|"signals: errors, replays, feedback"| A
    style P fill:#2a7,stroke:#2a7,color:#fff
    style L fill:#d44,stroke:#d44,color:#fff
```

**Important:** the split between acting in the sandbox and only reading in production, and proof attached to the change. **Not important:** the exact tool for each box, which depends on my stack.

| Place | The agent may | It sees |
|---|---|---|
| Sandbox | Act on the app, with a test user and fake services | Screenshots, logs, recordings |
| Production | Read only | Logs and errors, session replays, user feedback |

## 3. Why it matters for trust

The lesson links these structures to trust: they let agents verify their own work, and I judge the proof, not the code ([note 05](05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md): an agent's own report is not proof). The production side closes the loop. A signal becomes a new edge case for the plan ([note 06](06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md)) and a new check for the feature map.

## 4. What I would build first

| Step | Why |
|---|---|
| List what an agent needs to answer "did it work" for one feature | The lesson says to decide the information first |
| Give it a way to drive that feature and capture a screenshot and logs | The sandbox half |
| Connect one production signal read-only, such as errors | The signal half |
| Set a schedule that lets the agent review logs and improve the tools | The lesson: start small, then schedules |
| Add scheduled security and anomaly checks: the lesson names the security-audit skill and an error tracker such as Sentry that reports issues to agents | Named by the lecture. I did not read the skill |

## 5. Link to my research

The same structure is something I can offer a client: hooks on the events of their product, signals read-only, writes only through governed tools ([proposal C](../real_researchers/01_Why_Clients_Pay_For_A_Personalized_Agent/02_Four_Proposals_To_Make_The_Agent_Worth_Paying_For.md)).

## Cautions

- Production signals hold user data. Replays and feedback need masking and access rules before an agent reads them.
- "Read-only" has to be enforced by credentials, not by the prompt.

## Summary

I build feedback for the agent as a product feature: drive and observe in the sandbox, read signals in production, attach proof. Start small and add schedules.

## Open questions

- Which single signal gives the most value first for my own projects?
- How much of a session replay may an agent read?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Agents need real-time data and the system must be extended to deliver it | **Lecture-specific (opinion)**. Anthropic's best practices make a related point (give the agent a check to run), not the same claim | [Claude Code best practices](https://code.claude.com/docs/en/best-practices) | 2026-12-19 |
| 2 | Tools exist to give agents error data and recorded test runs | **Agrees**: Sentry offers an MCP server for searching errors and triaging issues, and Playwright records traces of each action | [Sentry MCP](https://docs.sentry.io/product/sentry-mcp/), [Playwright traces](https://playwright.dev/docs/trace-viewer-intro) | 2026-12-19 |
| 3 | Production access for the agent should be read-only | **Lecture-specific (opinion)**, a least-privilege practice I would apply | none | 2026-12-19 |
| 4 | Session replay tools can be read by an agent | **Unverified.** Verify before presenting | none | 2026-12-19 |

## Sources

- My own reasoning, not a sourced claim: Sections 4 and 5.

- S03E03 lesson, [Sentry MCP](https://docs.sentry.io/product/sentry-mcp/), [Playwright trace viewer](https://playwright.dev/docs/trace-viewer-intro), [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
