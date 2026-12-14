# Write a state grid and try the three-layer comparison

Date: 2026-12-13
Topic: Five tools for showing a change, tried on one real screen, and a state grid to find the missing state
Lecture: S03E02 Translating intent into agent work, part "Visual explanation"

Related: [S03E02 14 Five tools compared](../Week3_Lecture_2_SDLC_Development_Environment/14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) · [S03E02 12 show-me](../Week3_Lecture_2_SDLC_Development_Environment/12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) · [Reminders index](README.md)

I want to come back and try the five tools of note 14 on one real screen at work: write down its states in a grid, ask for the logic as pseudocode or Mermaid, now and proposed, read the code diff in CodeRabbit Explain, look at the screen in GitHub's image diff, and look for an empty slot. Then decide whether Playwright baselines and the three layers belong in my PR template. Installing anything needs my yes.

```mermaid
flowchart LR
    S["One real screen"] --> G["List every state in a grid"]
    G --> P["Logic: now and proposed"]
    P --> E{{"An empty slot found?"}}
    style E fill:#d44,stroke:#d44,color:#fff
```

Open: which screen first, does CodeRabbit's semantic diff work on my languages, and is Mermaid drawn inside a GitHub diff view?
