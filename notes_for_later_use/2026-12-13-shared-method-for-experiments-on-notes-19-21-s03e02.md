# Shared method for experiments on reasoning patterns and verification

Date: 2026-12-13
Topic: One method for the three experiments on notes 19, 20 and 21
Lecture: S03E02 Translating intent into agent work, parts "Steering" and "Tools"

Related: [try-split-and-merge-context-exploration-s03e02-note-19](2026-12-13-try-split-and-merge-context-exploration-s03e02-note-19.md) · [prototype-a-tree-controller-in-langgraph-s03e02-note-20](2026-12-13-prototype-a-tree-controller-in-langgraph-s03e02-note-20.md) · [trial-cloud-browser-and-cloud-computer-against-playwright-s03e02-note-21](2026-12-13-trial-cloud-browser-and-cloud-computer-against-playwright-s03e02-note-21.md) · [Reminders index](README.md)

The claims in notes 19 to 21 come from papers, vendor posts and docs. None is measured on my tasks. Each reminder above holds its own hypothesis, task and measures. This file holds only what the three share.

```mermaid
flowchart TD
    T["One task with a known answer or a seeded bug"] --> C["Conditions chosen by the reminder"]
    C --> R["Repeat each condition 5 times, same model and commit. Flakiness checks use 10"]
    R --> M["Measure: correct facts, false claims, tokens, time, cost"]
    M --> D{{"Does the extra cost buy a measurable gain?"}}
    style D fill:#d44,stroke:#d44,color:#fff
```

| Part | Rule |
|---|---|
| Score | Code checks first. A judge model second, from another vendor, checked against my own scoring of a sample |
| Cost | Tokens and wall time per condition, so I can say what a gain costs |
| Controls | Same model, same commit, a rubric written before the run, and one run with no bug to count false alarms |
| Run count | 5 per condition. A pass-rate or flakiness check needs more samples, so note 21 uses 10 for that one comparison |
| Stop rule | If the single prompt matches the tree on three tasks, I keep the simple one |

## Rules for myself

- Each run calls a model, so I need my explicit yes and an approved provider.
- No Restricted Data in any task.
- Vendor accounts for Browserbase or Agent Computer need my yes as well.

Open: who scores the sample?
