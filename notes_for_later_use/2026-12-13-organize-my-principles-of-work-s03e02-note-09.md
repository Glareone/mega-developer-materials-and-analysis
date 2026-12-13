# Organize my principles of work

Date: 2026-12-13
Topic: A small set of named principles that steer agents, and where they live next to the AI Working Guide
Lecture: S03E02 Translating intent into agent work, part "ADRs against principles"

Related: [S03E02 09 Principles and structure](../Week3_Lecture_2_SDLC_Development_Environment/09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) · [S03E02 03 Primitive pages or an AI Work Guide](../Week3_Lecture_2_SDLC_Development_Environment/03_Primitive_Pages_Or_An_AI_Work_Guide.md) · [Reminders index](README.md)

I want to come back and organize my principles of work. Start from the ones I already hold (prove it works, encode lessons in structure, never block on the human, guard the context window, two-way and one-way doors). Pick a short list of names, decide where they live (`docs/principles/` behind the map, or inside my AI Working Guide), give each a line on when to open it and what enforces it, and test whether the agent follows the names.

```mermaid
flowchart LR
    H["Principles I already hold"] --> L["A short list of names"]
    L --> W["Where they live and when to open each"]
    W --> E["What enforces each"]
    E --> T{{"Does the agent follow the name?"}}
    style T fill:#d44,stroke:#d44,color:#fff
```

Where the topic already appears:

| Where | What it holds |
|---|---|
| [S03E02 09](../Week3_Lecture_2_SDLC_Development_Environment/09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) | The ranking, the pstack principles, what I already hold under her names |
| [S03E02 03](../Week3_Lecture_2_SDLC_Development_Environment/03_Primitive_Pages_Or_An_AI_Work_Guide.md) | Primitive pages against the guide |

Open: do principles belong in the guide or in their own pages, and which three would I steer with first?
