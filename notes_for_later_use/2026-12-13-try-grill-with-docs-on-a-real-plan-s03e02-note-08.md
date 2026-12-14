# Try grill-with-docs on a real plan

Date: 2026-12-13
Topic: Matt Pocock's grill-with-docs skill: a round-based interview that writes a glossary and a few ADRs while it goes
Lecture: S03E02 Translating intent into agent work, part "ADRs and docs"

Related: [S03E02 08 grill-with-docs](../Week3_Lecture_2_SDLC_Development_Environment/08_Grill_With_Docs_Interviews_The_Plan_And_Writes_The_Docs.md) · [S03E02 01 ADRs keep the why](../Week3_Lecture_2_SDLC_Development_Environment/01_ADRs_Keep_The_Why_In_The_Repo.md) · [Reminders index](README.md)

I had not heard of this concept, and I want to come back to it. Read the tweet that pointed me to it, then try the skill on one real plan with my yes to the install. See whether the interview sharpens my notes or only slows them, whether the glossary holds terms I would keep, and whether I would keep superseded ADRs or delete them as the skill does.

```mermaid
flowchart LR
    T["Read the tweet"] --> P["Pick one fuzzy plan"]
    P --> I["Install with my yes"]
    I --> R["Run with a second yes"]
    R --> C{{"Sharper plan, or just slower?"}}
    C --> D["Adopt, adapt or drop"]
    style C fill:#d44,stroke:#d44,color:#fff
```

Where the topic already appears:

| Where | What it holds |
|---|---|
| [S03E02 08](../Week3_Lecture_2_SDLC_Development_Environment/08_Grill_With_Docs_Interviews_The_Plan_And_Writes_The_Docs.md) | How the skill works, what it writes, how it differs from my ADRs |
| [S03E02 01](../Week3_Lecture_2_SDLC_Development_Environment/01_ADRs_Keep_The_Why_In_The_Repo.md) | My ADR template and the superseding rule |

Open: what the tweet says, and whether `x-grill-docs` is this skill.
