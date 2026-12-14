# Prototype a tree controller in LangGraph

Date: 2026-12-13
Topic: Arena and swarm as a tree and graph of thoughts, the agent changes they need, and a LangGraph controller
Lecture: S03E02 Translating intent into agent work, part "Steering"

Related: [S03E02 20 Arena, swarm, ToT, GoT and LangGraph](../Week3_Lecture_2_SDLC_Development_Environment/20_Arena_Swarm_ToT_GoT_And_LangGraph.md) · [S03E02 19 Chain, tree and graph of thoughts](../Week3_Lecture_2_SDLC_Development_Environment/19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) · [Shared method](2026-12-13-shared-method-for-experiments-on-notes-19-21-s03e02.md) · [Reminders index](README.md)

I want to come back and prototype the controller of note 20 on one question: a ledger in state, a `Send` per branch, a rubric and a judge, a round cap, an aggregate node and code checks. Compare it with a single prompt and with `/arena` or `/swarm` on the same question: cost, time and quality. Running it needs model calls and my yes. At work, only approved providers.

## What I test, with the swarm and arena details

- H2: a tree of attempts with a judge beats one attempt on a costly design choice.
- H6: a swarm that splits a question into slices covers it better than one worker, and a race gives a better single answer than one try.

Task: one real design choice with a rubric written before the run, and one coverage question across modules.

| Condition | What the skills do | What I record |
|---|---|---|
| One attempt | A single agent answers | Rubric score, cost |
| `/arena` | Same brief to N candidates, each with its own output place. A read-only judge from another vendor scores them. I pick a base and graft the best parts | Rubric score, which parts were grafted, cost |
| `/swarm` partition | One slice per worker. Each reports PASS, ISSUES or BLOCKED with evidence. The parent returns one table | Slices covered, issues proven, gaps |
| `/swarm` race | Identical briefs, with a rule declared before the run: first pass, rank all or best-of | Which rule, the winner's score |
| My controller | The LangGraph design of note 20 | Same as above, plus the trace |

Details from the swarm skill that I check in the run:
- A worker's result without the commit and the method its brief names is dropped, and the worker is respawned once. After a second miss it is a gap, and a gap is not a pass.
- A dropped worker means I go on with N minus 1 and say so.
- The skill starts workers in the cloud by default and uses local only when a worker needs my computer. For work code I must confirm where workers run before I try it.
- The report is one consolidated table, not raw dumps.

Method: see the shared method. The tools that run the checks: [21 Agent verifies, Browserbase, Agent Computer](../Week3_Lecture_2_SDLC_Development_Environment/21_Agent_Verifies_Browserbase_AgentComputer.md).

```mermaid
flowchart LR
    Q["One real question"] --> C["Controller in LangGraph"]
    C --> R["Result and trace"]
    R --> D{{"Better than one prompt or arena?"}}
    style D fill:#d44,stroke:#d44,color:#fff
```

Open: ledger in state or in a file, and which question first?
