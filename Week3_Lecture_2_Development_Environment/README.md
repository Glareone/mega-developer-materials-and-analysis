# Week 3, Lecture 2: Translating intent into agent work

> The repo carries intent for the agent: a short entry map, and decisions it can read.

Source: the S03E02 lesson slides (ADR template, AGENTS.md map). Related: [Week 3, Lecture 1: Product engineering](../Week3_Lecture_1_Product_Engineering/README.md) · [root README](../README.md)

## What this lecture covered

```mermaid
flowchart LR
    A["AGENTS.md<br/>a short map"] --> D["docs/<br/>one hop away"]
    A --> G["AI Work Guide and<br/>primitive pages"]
    D --> DEC["decisions/<br/>ADRs"]
    D --> ARC["architecture/"]
    D --> RUN["runbooks/"]
    style A fill:#d44,stroke:#d44,color:#fff
```

## Notes

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [01](01_ADRs_Keep_The_Why_In_The_Repo.md) | ADRs keep the why in the repo, and the consequences are the part that matters | The lecturer's 23-line template against MADR 4.0.0 and mine, the docs layout, what I changed and why | ADR, MADR, decisions, docs structure, consequences, decision log |
| [02](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) | AGENTS.md is a map, and I limit its content, not its line count | The lecturer's 20-line map, vendor size guidance, the ETH study, my two-question test | AGENTS.md, CLAUDE.md, context size, progressive disclosure, Claude Code, Codex |
| [03](03_Primitive_Pages_Or_An_AI_Work_Guide.md) | Primitive pages hold one rule each, the AI Work Guide holds the standard operating procedures | Two shapes for agent guidance, a comparison, what information goes in which, guardrails and shared responsibility | primitive pages, AI Work Guide, SOP, guardrails, shared responsibility, escalation |
