# Try split-and-merge context exploration

Date: 2026-12-13
Topic: Chain, tree and graph of thoughts, self-reflection and self-querying, applied to exploring context with subagents
Lecture: S03E02 Translating intent into agent work, part "Steering"

Related: [S03E02 19 Chain, tree and graph of thoughts](../Week3_Lecture_2_SDLC_Development_Environment/19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) · [Reminders index](README.md)

I want to come back and try the six steps of section 4 on one real question: obvious questions, a list of modules, one subagent per module with evidence paths, a merge that flags conflicts, one inversion pass, and a final answer with evidence. Compare it with a single prompt on the same question: calls, time, and whether the answer changed. Subagents and model calls need my yes.

```mermaid
flowchart LR
    Q["One real question"] --> B["Branch: subagent per module"]
    B --> M["Merge and flag conflicts"]
    M --> I["Inversion pass"]
    I --> C{{"Better than one prompt?"}}
    style C fill:#d44,stroke:#d44,color:#fff
```

Open: which question first, and how many rounds before the merge repeats itself?
