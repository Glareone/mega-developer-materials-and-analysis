# Trial a cloud browser and a cloud computer against Playwright

Date: 2026-12-13
Topic: Browserbase and Agent Computer as environments where the agent verifies its work
Lecture: S03E02 Translating intent into agent work, part "Tools"

Related: [S03E02 21 The agent verifies the job](../Week3_Lecture_2_SDLC_Development_Environment/21_Agent_Verifies_Browserbase_AgentComputer.md) · [S03E02 20 Arena, swarm and LangGraph](../Week3_Lecture_2_SDLC_Development_Environment/20_Arena_Swarm_ToT_GoT_And_LangGraph.md) · [S03E02 19 Chain, tree and graph of thoughts](../Week3_Lecture_2_SDLC_Development_Environment/19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) · [S03E02 18 Lab](../Week3_Lecture_2_SDLC_Development_Environment/18_Lab_Interactive_Experiments_Agent-First_Approach.md) · [Shared method](2026-12-13-shared-method-for-experiments-on-notes-19-21-s03e02.md) · [Reminders index](README.md)

I want to come back and run one trusted Playwright spec locally, through Browserbase's free tier and inside one Agent Computer machine, then compare time, flakiness, traces and cost. This needs vendor accounts and my explicit yes. At work, only approved providers and no Restricted Data.

## Hypotheses

- H4: the same spec behaves the same locally and in a cloud browser.
- H5: an agent with a verification tool catches a seeded bug that it misses without one.

The runs, measures and pass conditions are in section 5 of note 21. Notes 19 and 20 depend on this: a branch of a tree can only be scored if the agent can verify it, and the lab of note 18 needs an environment per try. Method: see the shared method.

```mermaid
flowchart LR
    S["One trusted spec"] --> L["Local"]
    S --> B["Browserbase"]
    S --> C["Agent Computer"]
    L --> D{{"Worth moving?"}}
    B --> D
    C --> D
    style D fill:#d44,stroke:#d44,color:#fff
```

Open: which block do I hit first: no display, parallelism or a login wall?
