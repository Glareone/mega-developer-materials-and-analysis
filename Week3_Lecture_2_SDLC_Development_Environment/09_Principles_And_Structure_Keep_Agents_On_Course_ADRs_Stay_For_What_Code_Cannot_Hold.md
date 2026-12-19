# 9. Principles and structure keep agents on course, and ADRs stay for what code cannot hold

> Lauren Tan's published setup has no ADR skill. It turns repeated mistakes into types, checks and named principles, rebuilds the "why" from commits and PRs, and prunes prose by blinded ablation. I keep ADRs for one-way decisions that code cannot hold, and I encode the rest.

Related: [10 DDD over ADRs](10_DDD_Over_ADRs_Works_When_The_Domain_Is_Complex_And_Code_Can_Carry_The_Model.md) · [01 ADRs keep the why](01_ADRs_Keep_The_Why_In_The_Repo.md) · [02 AGENTS.md is a map](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) · [03 Primitive pages or an AI Work Guide](03_Primitive_Pages_Or_An_AI_Work_Guide.md) · [05 Enforcement has levels](05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) · [06 PR template and doors](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [08 grill-with-docs](08_Grill_With_Docs_Interviews_The_Plan_And_Writes_The_Docs.md) · [W3L3 07 Research: go as far as I can verify](../Week3_Lecture_3_AI_Native_Product_development/07_Research_Phase_Go_As_Far_As_I_Can_Verify_Not_As_Far_As_The_Agent_Reaches.md) · [W3L3 08 Product engineer position within the organization](../Week3_Lecture_3_AI_Native_Product_development/08_Product_Engineer_Position_Within_Organization.md) · [The anatomy skill draws an idea as a working machine, a](11_Anatomy_Skill_Draws_An_Idea_As_A_Working_Machine_At_A_High_Cost.md) · [Organize my principles of work](../notes_for_later_use/2026-12-13-organize-my-principles-of-work-s03e02-note-09.md)

Source: the pstack guide and skills in Cursor's `cursor/plugins` repository, written by Lauren Tan, MIT licence (path last changed in commit `aa9d1dfe`, 2026-12-04). The lecture's summary of her view, her two posts on X (not readable for me) and secondary pages. Checked 2026-12-13.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| pstack | Lauren Tan's set of 60 agent skills, 24 of them principles | Skill pack | A framework I install |
| Principle | A short named rule, packaged as a skill, that I use to steer the agent | Rule, guideline | A decision record |
| Encode lessons in structure | Turn advice I gave twice into a lint, check or script | Poka-yoke | More prose |
| `/correct` | A pstack skill that finds classes of repeated mistakes and fixes them in the repo | Retrospective fix | A prompt |
| `/no-prose` | A skill that deletes agent-facing text that code already enforces or that fails an ablation | Docs pruning | A linter |
| Blinded ablation | Run the task with and without the text, without knowing which, and keep the text only if outcomes improve | A/B test | A code review |
| Decision log | A per-run table of decisions, reasons and evidence, for the morning audit | Audit trail | An ADR archive |
| ADR | Architecture Decision Record, see [note 01](01_ADRs_Keep_The_Why_In_The_Repo.md) | Decision record | A principle |

## 1. The problem

My agents read what I put in front of them. A growing folder of past decisions costs context and may pull the agent toward old choices. Principles and structure steer without that archive. Which one keeps agents on course, and what is left for ADRs?

## 2. How she keeps agents on course

```mermaid
flowchart TD
    M["Agent repeats a mistake"] --> C["Group into a class<br/>counts after it happens twice"]
    C --> L1["1 Make it impossible:<br/>architecture or data structure"]
    L1 --> L2["2 Block it:<br/>types, lint, CI with an error that names the fix"]
    L2 --> L3["3 Catch it with a test"]
    L3 --> L4["4 Write it down:<br/>doc or agent rule, last"]
    style L1 fill:#2a7,stroke:#2a7,color:#fff
    style L4 fill:#d44,stroke:#d44,color:#fff
```

- **Human review is not on the list.** A reviewer who must catch the same mistake on every PR is the problem the list fixes.
- `/correct` proves each new check fails on a real past mistake, and keeps a table that pairs each rule with what enforces it.
- **Principles are names, not paragraphs.** "Prove it works" or "subtract before you add" redirects the agent, which must say which decision the rule changed.

## 3. What she does about decisions

| Need | Her answer | Source |
|---|---|---|
| Why is it like this? | `/why` answers from the commits and PR discussions that introduced the code, cites them, marks its own inferences | skill `why` |
| What did the agent decide overnight? | A per-run `decisions.tsv` with time, phase, decision, reason, evidence, result. Local by default, committed for ambitious work. A reviewer on another model family reads it | guide, chapter 7 |
| Is my agent-facing text useful? | `/no-prose` encodes what code can enforce, deletes the rest that fails a blinded ablation | guide, chapter 9 |
| Where are the ADRs? | None of the 60 skills is about ADRs or decision records | skill list |

## 4. ADR archive, principles, structure

| | ADR archive | Principles | Structure (types, lint, tests) |
|---|---|---|---|
| Holds | Why one choice was made | How to work, as names | The rule itself |
| Cost to the agent | Context, if loaded | A short skill read when named | None until it fails |
| Stays true | Only if someone updates it | Only if someone updates it | It fails when it breaks |
| Best for | One-way decisions, audit, humans | Habits and judgment | Anything a tool can decide |

## 5. What this means for my setup

My proposals, built on the sources above.

| What I take | Why |
|---|---|
| An ADR for a one-way door, and a short one. Its Confirmation names the type, lint or test that enforces it | A decision that code enforces needs little prose |
| The agent opens decisions only when the task touches that area ([note 02](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md)) | An archive costs nothing when unread |
| The PR description is the cheap record of the why ([note 06](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md), [note 07](07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md)) | Her `/why` rebuilds the reason from PRs, so a good description is what it finds |
| Test my agent-facing text by ablation, not by a line cap | It matches my [note 02](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md): content decides, not length |
| Keep the rule-to-enforcer table, as my guide's Confirmation section does | A rule nothing enforces is the one that repeats |

**Principles of work I already hold, under her names:** "Prove it works" is [note 04](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md), "Encode lessons in structure" is [note 05](05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md), "Never block on the human" is R1 and R2 in my guide, "Guard the context window" is [note 02](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md).

## Cautions

- She works at a scale with strong types and CI. A notes repository has few of those, so little of my content can be encoded.
- No ADR skill is not no record. Her `/why` and her decision log are records too.
- ADRs still serve people and audit. Azure treats the ADR as a main deliverable of the architect ([note 01](01_ADRs_Keep_The_Why_In_The_Repo.md)).

## Open questions

- Which of my decisions can be encoded as a check, so the ADR can stay short?
- Do ADRs distract my agents? I can test it: the same task with and without the decisions folder in reach.
- Which principle names would I steer with, and where do they live: `docs/principles/` or inside my AI Working Guide?

## Summary

Structure holds what tools can check, principles steer judgment, and ADRs keep the why of one-way decisions for people and audit. I encode first, name principles for the rest, and keep the ADR archive small and unread unless the task needs it.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | pstack has 60 skills, 24 are principles, none is about ADRs | **Agrees** | [cursor/plugins, pstack](https://github.com/cursor/plugins/tree/main/harness/pstack) | 2026-12-13 |
| 2 | Fixes rank: architecture, types and checks, tests, docs last. Human review is not on the list | **Agrees** | [guide, chapter 9](https://github.com/cursor/plugins/blob/main/harness/pstack/claude-code/docs/guide/09-make-it-yours.md) | 2026-12-13 |
| 3 | `/no-prose` prunes by blinded ablation | **Agrees** | same chapter | 2026-12-13 |
| 4 | `/why` answers from commits and PR discussions | **Agrees** | [skill why](https://github.com/cursor/plugins/blob/main/harness/pstack/claude-code/skills/why/SKILL.md) | 2026-12-13 |
| 5 | The overnight decision log is a per-run audit table, local by default | **Agrees** | [guide, chapter 7](https://github.com/cursor/plugins/blob/main/harness/pstack/claude-code/docs/guide/07-overnight.md) | 2026-12-13 |
| 6 | ADRs distract her agents, and she avoids a growing archive of decisions | **Unverified**. The lecture's summary. Her posts were not readable. The design fits it | the lecture text | 2026-12-13 |
| 7 | She ships 2,500 PRs a month | **Unverified**. Secondary pages say 2,000 or 2,500, self-reported | search summaries | 2026-12-13 |
| 8 | Her ranking matches my enforcement ladder in note 05 | **My own analysis** | none | 2026-12-13 |

## Sources

- [pstack in cursor/plugins](https://github.com/cursor/plugins/tree/main/harness/pstack), MIT: the guide (chapters 7 and 9, principles), the skills `why` and `encode-lessons-in-structure`, the skill list
- Sections 4 and 5 are my own reasoning.
