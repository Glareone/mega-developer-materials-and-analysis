# Try split-and-merge context exploration

Date: 2026-12-13
Topic: Chain, tree and graph of thoughts, self-reflection and self-querying, applied to exploring context with subagents
Lecture: S03E02 Translating intent into agent work, part "Steering"

Related: [S03E02 19 Chain, tree and graph of thoughts](../Week3_Lecture_2_SDLC_Development_Environment/19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) · [Shared method](2026-12-13-shared-method-for-experiments-on-notes-19-21-s03e02.md) · [Reminders index](README.md)

I want to come back and try the six steps of section 4 on one real question: obvious questions, a list of modules, one subagent per module with evidence paths, a merge that flags conflicts, one inversion pass, and a final answer with evidence. Compare it with a single prompt on the same question: calls, time, and whether the answer changed. Subagents and model calls need my yes.

## What I test, in plain words

I ask one question about this repo, one whose answer I can check, and I get the answer five ways. Then I compare how many facts are right, how many are wrong, and what each way costs.

| Way | What happens |
|---|---|
| 1. One prompt | I ask once |
| 2. Think step by step | The model writes its steps, then answers |
| 3. Search and read | The agent loops: it looks at files, then reasons, then looks again (ReAct) |
| 4. Split and merge, summaries | One helper per module reads its part, and a merge step joins their short summaries |
| 5. Split and merge, evidence | Same as 4, but each helper returns file paths as proof |

- H1: ways 4 and 5 find more correct facts than way 1.
- H3: way 5 is more correct than way 4, because the paths can be checked.

Method: see the shared method. Note 21 gives the tools that check the answers: [21 Agent verifies, Browserbase, Agent Computer](../Week3_Lecture_2_SDLC_Development_Environment/21_Agent_Verifies_Browserbase_AgentComputer.md).

```mermaid
flowchart LR
    Q["One real question"] --> B["Branch: subagent per module"]
    B --> M["Merge and flag conflicts"]
    M --> I["Inversion pass"]
    I --> C{{"Better than one prompt?"}}
    style C fill:#d44,stroke:#d44,color:#fff
```

Open: which question first, and how many rounds before the merge repeats itself?
