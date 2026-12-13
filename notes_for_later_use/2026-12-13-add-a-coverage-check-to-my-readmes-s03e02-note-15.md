# Add a coverage check to my READMEs

Date: 2026-12-13
Topic: Zoom levels with counts, so that no topic is missed when moving between high and low level
Lecture: S03E02 Translating intent into agent work, part "Visual explanation"

Related: [S03E02 15 One map with zoom levels](../Week3_Lecture_2_SDLC_Development_Environment/15_One_Map_With_Zoom_Levels_Counts_And_A_Lens_Lets_Me_Move_Between_Levels.md) · [Reminders index](README.md)

I want to come back and decide on a small coverage check: for each folder, compare the files with the rows of its `README.md` and report any mismatch. Then try the three levels on one work codebase: the system page, one module page, and a "what touches this" list. Writing a script in the repository needs my yes.

```mermaid
flowchart LR
    F["Files in a folder"] --> C{"Same as README rows?"}
    R["Rows in the README"] --> C
    C -->|no| X["Report the gap"]
    C -->|yes| OK["Covered"]
    style X fill:#d44,stroke:#d44,color:#fff
```

Open: which codebase at work, and where would the check run?
