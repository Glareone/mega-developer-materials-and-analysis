# Try an interactive review page for a change

Date: 2026-12-13
Topic: A single HTML page that shows a change before it is built, maps my comments to changes and shows open decisions
Lecture: S03E02 Translating intent into agent work, part "Visual explanation"

Related: [S03E02 13 Interactive review page](../Week3_Lecture_2_SDLC_Development_Environment/13_An_Interactive_Review_Page_Lets_The_Human_Judge_A_Change_Before_It_Is_Built.md) · [S03E02 12 show-me](../Week3_Lecture_2_SDLC_Development_Environment/12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) · [Reminders index](README.md)

I want to come back and test this on one small change I need to present: ask the agent for a single page with the rules first, before and after, my comments quoted with their fixes, and a decision list. Check what it costs, whether it helps in a PR for a one-way change, and where such a page may be hosted at work.

```mermaid
flowchart LR
    C["One small change"] --> P["Ask for a review page"]
    P --> R["Read it: are my comments mapped?"]
    R --> V{{"Does it beat a call tree and a diff?"}}
    style V fill:#d44,stroke:#d44,color:#fff
```

Open: is there a smallest version, and how is such a page made?
