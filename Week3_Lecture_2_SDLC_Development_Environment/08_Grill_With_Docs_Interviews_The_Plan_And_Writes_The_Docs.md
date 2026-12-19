# 8. grill-with-docs interviews the plan and writes the glossary and ADRs as it goes

> Matt Pocock's skill runs a round-based interview about a plan and writes agreed terms into `GLOSSARY.md` and the few hard decisions into `docs/adr/`. Its three-gate ADR rule is close to my one-way door. Its ADR format is far smaller than mine, and it deletes superseded ADRs, which differs from Fowler and Azure.

Related: [01 ADRs keep the why](01_ADRs_Keep_The_Why_In_The_Repo.md) · [06 PR template and doors](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [02 AGENTS.md is a map](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) · [Week 3, L1: 10 Map the topic, explain it back](../Week3_Lecture_1_Product_Engineering/10_Mind_Map_And_Explain_It_Back.md) · [Principles and structure keep agents on course, and ADR](09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) · [DDD over ADRs works when the domain is complex and the ](10_DDD_Over_ADRs_Works_When_The_Domain_Is_Complex_And_Code_Can_Carry_The_Model.md) · [Try grill-with-docs on a real plan](../notes_for_later_use/2026-12-13-try-grill-with-docs-on-a-real-plan-s03e02-note-08.md)

Source: the skill files and docs in `mattpocock/skills` (main at `7dd7987c`, MIT licence, read 2026-12-13). The tweet that pointed me to it could not be read, so I do not know what it says. I read the skill as `grill-with-docs`. I did not install or run it. Checked 2026-12-13.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| grill-with-docs | A skill, started by typing `/grill-with-docs`, that interviews me about a plan and writes docs as it goes | Design interview | A code review |
| grilling | The interview procedure the skill delegates to | Socratic questioning | Asking everything at once |
| Design tree | Every decision branches into the decisions that hang off it | Decision tree | A diagram I draw |
| Frontier | The decisions whose prerequisites are settled, so they can be asked now | Open branches | The whole tree |
| domain-modeling | The skill that writes the glossary and ADRs | Domain language work | The interview |
| GLOSSARY.md | A file of the project's own terms, each with words to avoid | Ubiquitous language | A spec |
| ADR | Architecture Decision Record, see [note 01](01_ADRs_Keep_The_Why_In_The_Repo.md) | Decision record | A design doc |
| Stateful | Leaves files on disk, not only a conversation | Persistent | A long chat |

## 1. The problem

A plan is fuzzy and its words are not settled. An agent either asks everything at once or assumes. What stays afterwards is a chat that I clear.

## 2. How it works

```mermaid
flowchart TD
    G["/grill-with-docs<br/>a one-line SKILL.md"] --> I["grilling<br/>the interview"]
    G --> D["domain-modeling<br/>the writing"]
    I --> R["Round: ask the whole frontier,<br/>numbered, each with a recommended answer"]
    R --> A["I answer, the tree reshapes"]
    A --> E{"Frontier empty?"}
    E -->|no| R
    E -->|yes| C["I confirm the shared understanding"]
    D --> W1["Term resolved: write GLOSSARY.md now"]
    D --> W2["Hard, surprising, real trade-off: offer an ADR"]
    style C fill:#2a7,stroke:#2a7,color:#fff
    style W2 fill:#d44,stroke:#d44,color:#fff
```

- **Facts are the agent's job, decisions are mine.** A sub-agent with a fresh context looks up facts, and the agent does not act until I confirm.
- **Each question is worded so that "yes" accepts the recommended answer.**
- **Files are created lazily,** only when there is something to write.

## 3. What it writes

| What resolved | Where it lands |
|---|---|
| A project term | `GLOSSARY.md`, at once, with `_Avoid_` words |
| A decision that is hard to reverse, surprising without context and a real trade-off | `docs/adr/`, numbered `0001-slug.md` |
| Everything else I decided | The conversation only |

## 4. Against my practice

| | grill-with-docs | Mine |
|---|---|---|
| Interview | Rounds with recommended answers | My "Listen" step in [AGENTS.md](../AGENTS.md), without a tree |
| When an ADR | All three gates: hard to reverse, surprising, a real trade-off | One-way door in [note 06](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md), and the lecturer's "when not to write" |
| ADR size | Title and one to three sentences. Considered Options and Consequences only when they add value | Full template, with requirements and a confirmation |
| Numbering | Sequential `0001` | `YYMMDD` date prefix |
| A decision changes | Write a new ADR, list the old approach in its options, **delete the old ADR**. Git keeps it | Keep the old one, mark it `superseded by`, link both ([Fowler](https://martinfowler.com/bliki/ArchitectureDecisionRecord.html), [Azure](https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record)) |
| Glossary | A root file with words to avoid | A Glossary section in each note |

## 5. What its own docs warn about

- **File writing can silently not happen** when the skill runs inside another orchestration layer. The bug is filed and unfixed.
- **Partial loading:** `SKILL.md` delegates to two skills. If one is missing, I get the interview without the paper trail, or every question at once.
- **Most decisions stay in the conversation.** Later steps can soften precise answers, so I re-read any spec against my own answers.
- **The value of the glossary is disputed.** One objection is that a term and its plain-English expansion give the same result for the model, so the gain goes to humans.

## 6. Where it could fit

My idea, not tested: before I write a note, as the structured version of my "Listen" step. Before a one-way PR, to settle intent. For ADRs, as the trigger that decides whether one is needed.

## Cautions

- I have not run it. Installing it needs a command and my yes.
- The ADR format here is small on purpose. Mine is larger, and the difference is a trade-off between risk and effort.

## Open questions

- What does the tweet say, and is `x-grill-docs` this skill?
- Would I keep superseded ADRs, or delete them as it does?
- Would the interview improve my notes, or only slow them?

## Summary

grill-with-docs turns a fuzzy plan into settled words and a few ADRs through rounds of recommended answers. I take the three gates and the habit of looking up facts myself. I keep my fuller ADR and my append-only history.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The skill delegates to `grilling` and `domain-modeling` | **Agrees** | [SKILL.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/grill-with-docs/SKILL.md) | 2026-12-13 |
| 2 | The interview works in rounds over a frontier, with a recommended answer per question | **Agrees** | [grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md) | 2026-12-13 |
| 3 | An ADR needs all three gates | **Agrees** | [domain-modeling](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/SKILL.md) | 2026-12-13 |
| 4 | The glossary file is `GLOSSARY.md`. Some pages still say `CONTEXT.md` | **Outdated** in those pages | [GLOSSARY-FORMAT](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/GLOSSARY-FORMAT.md) | 2026-12-13 |
| 5 | A superseded ADR is deleted | **Differs** from Fowler and Azure, which keep and link it | [ADR-FORMAT](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/ADR-FORMAT.md), note 01 | 2026-12-13 |
| 6 | The file-writing bug and the dependency-loading problem | **Agrees**, reported in the project's own docs. Not reproduced | [docs](https://github.com/mattpocock/skills/blob/main/docs/engineering/grill-with-docs.md) | 2026-12-13 |
| 7 | The tweet's content | **Unverified**. Not read | [the tweet](https://x.com/mattpocockuk/status/2107560148243812772) | 2026-12-13 |

## Sources

- [mattpocock/skills](https://github.com/mattpocock/skills), MIT: `grill-with-docs`, `grilling`, `domain-modeling` (SKILL.md, ADR-FORMAT.md, GLOSSARY-FORMAT.md) and the docs page for `grill-with-docs`
- Section 6 and the comparison in section 4 are my own reasoning.
