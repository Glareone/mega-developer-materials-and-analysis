# Build my first lab

Date: 2026-12-13
Topic: A lab (single file, app or module) with scenarios, computed checks and artifacts, to shorten the agent loop
Lecture: S03E02 Translating intent into agent work, part "Lab"

Related: [S03E02 18 A lab](../Week3_Lecture_2_SDLC_Development_Environment/18_Lab_Interactive_Experiments_Agent-First_Approach.md) · [Reminders index](README.md)

I want to come back and pick one behaviour I judge by hand today, and build a small lab for it: scenarios as data, a run button, computed checks, a run record and a transcript in a fixed place. Candidates: the AI Working Guide risk levels, and the PR description checks. Then decide whether a good scenario moves into an eval. Calls to a model need an approved provider and my yes, and scenarios stay synthetic.

```mermaid
flowchart LR
    B["A behaviour I judge by hand"] --> S["Scenarios as data"]
    S --> R["Run, checks, record"]
    R --> L{{"Is the loop seconds long?"}}
    L -->|yes| E["Move key scenarios into an eval"]
    style L fill:#d44,stroke:#d44,color:#fff
```

Open: single HTML file or a module first, and where do the artifacts live?
