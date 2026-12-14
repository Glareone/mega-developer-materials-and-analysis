# Add product context that the code cannot show

Date: 2026-12-13
Topic: Context about the product that an agent cannot read from the code: direction, progress, what the team is working on, and business decisions
Lecture: S03E02 Translating intent into agent work, part "Product context"

Related: [S03E02 02 AGENTS.md is a map](../Week3_Lecture_2_SDLC_Development_Environment/02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) · [S03E02 03 Primitive pages or an AI Work Guide](../Week3_Lecture_2_SDLC_Development_Environment/03_Primitive_Pages_Or_An_AI_Work_Guide.md) · [W3L1 02 Connect the agent to the data](../Week3_Lecture_1_Product_Engineering/02_Connecting_Agent_To_The_Data.md) · [Reminders index](README.md)

The lecturer's point: coding agents explore a codebase well, but know little about external services, platforms, tools and internal knowledge bases. From code alone they learn only the current state of a product, not its direction, what the team is already working on, or the strategic business decisions to consider. His question is how the agent learns to explore context beyond code and to decide in line with the product vision and business objectives.

I find this useful, and it is the reason to create extra context. It is not about how the application works. It is about how progress goes and what the product vision is. I want to come back and decide where that context lives (next to `docs/`, as a small set of pages behind the AGENTS.md map), who keeps it current, and which parts the agent reads on demand and which it must always know.

```mermaid
flowchart LR
    C["The code<br/>current state"] --> A["Agent"]
    P["Product context<br/>vision, progress, current work,<br/>business decisions"] -.->|"missing today"| A
    style P fill:#d44,stroke:#d44,color:#fff
```

Where the topic already appears:

| Where | What it holds |
|---|---|
| [S03E02 02](../Week3_Lecture_2_SDLC_Development_Environment/02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) | A short map with pages one hop away |
| [S03E02 03](../Week3_Lecture_2_SDLC_Development_Environment/03_Primitive_Pages_Or_An_AI_Work_Guide.md) | Where rules and procedures live |
| [W3L1 02](../Week3_Lecture_1_Product_Engineering/02_Connecting_Agent_To_The_Data.md) | Access against context, just-in-time retrieval |

Open: does the product context belong in the repository or in a tracker the agent reads through a connection, and how do I keep progress notes from going stale?
