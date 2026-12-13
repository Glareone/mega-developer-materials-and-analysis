# Review the change-visualization tools on 2027-01-13

Date: 2026-12-13
Topic: Which tools for showing a change are proven, which are fresh, and what I decided to pilot
Lecture: S03E02 Translating intent into agent work, part "Visual explanation"

Related: [S03E02 16 Tools for showing a change](../Week3_Lecture_2_SDLC_Development_Environment/16_Show_Diff_Change_Tools.md) · [S03E02 14 Five tools compared](../Week3_Lecture_2_SDLC_Development_Environment/14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) · [Reminders index](README.md)

I want to come back on 2027-01-13 with the review table in section 5 of note 16. Check the pilot of `show-me` against a plain call tree, the CodeRabbit checks on a PR description with the outline, and whether CodeRabbit Explain has a release date and is on my plan. Re-check repository activity on 2027-03-13. Any install needs my yes.

```mermaid
flowchart LR
    P["Pilot show-me on one talk and one PR"] --> R["Review on 2027-01-13"]
    R --> D{{"Better than a plain call tree?"}}
    D -->|yes| A["Adopt or copy into my own skill"]
    D -->|no| W["Drop it and keep Mermaid"]
    style D fill:#d44,stroke:#d44,color:#fff
```

Open: who at work accepts a changed screenshot baseline?
