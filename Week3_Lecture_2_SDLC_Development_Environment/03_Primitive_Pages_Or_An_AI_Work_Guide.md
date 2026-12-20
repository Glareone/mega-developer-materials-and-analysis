# 3. Primitive pages hold one rule each, the AI Work Guide holds the standard operating procedures

> I use both. A primitive page is one small rule the agent opens when the task touches it. My AI Work Guide is the book of standard operating procedures, as in a bank: the risks, the guardrails that keep the AI system under human control, who owns what, how to ask, and whom to ask. Rules that must always apply stay in AGENTS.md, and enforcement stays in permissions.

Related: [04 Evidence before done](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [02 AGENTS.md is a map](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) · [01 ADRs keep the why](01_ADRs_Keep_The_Why_In_The_Repo.md) · [my template](../docs/ai_working_guide/template.md) and [first guide](../docs/ai_working_guide/course-knowledge-base.md) · [Week 3, L1: 03 Act, ask or advise](../Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md) · [Lecture 5: 14 Four risks](../Lecture_5_Workflows_not_tool_sets/14_Four_Risks_Before_The_First_Run.md) · [Enforcement has levels, and text is the weakest](05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) · [Principles and structure keep agents on course, and ADR](09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) · [A lab gives me and the agent a seconds-long loop with s](18_Lab_Interactive_Experiments_Agent-First_Approach.md) · [Add product context that the code cannot show](../notes_for_later_use/2026-12-13-add-product-context-beyond-the-code-s03e02-note-02.md) · [Organize my principles of work](../notes_for_later_use/2026-12-13-organize-my-principles-of-work-s03e02-note-09.md) · [W3 L4 03 AI Working Guide levels and the confidence curve](../Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md)

Source: the lecturer's slide "A small map. The rest is one hop away." (his `docs/principles/` pages), my own description of my AI Work Guide, and the pages in Sources. I have not re-read the guide for this note. Checked 2026-12-13.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Primitive page | One short page for one principle, such as `two-way-doors.md`, that says when to open it | Principle page, path-scoped rule, small skill | A tool primitive such as Subscriptions |
| AI Work Guide | My book of standard operating procedures for engineers and agents: risks R1 to R4, guardrails, shared responsibilities, how to ask, whom to ask for confirmation | Handbook, playbook | AGENTS.md, which is the map |
| SOP | Standard operating procedure: a fixed, written way to do a routine or risky task, as in a bank | Procedure, playbook | A runbook, which fixes one system |
| Guardrail | A rail that keeps the AI system inside limits I set, so it stays under human control | Rail, control | A suggestion in prose |
| Shared responsibility | The split of who owns what between the human and the agent | RACI-style split | The agent alone deciding |
| Responsibility | What the agent may decide and do alone | Autonomy level | Permission, which a tool enforces |
| Escalation | Whom the agent asks, and about what, before it acts | Confirmation, approval | A code review |
| Enforcement | A check the harness runs whatever the text says (permissions, hooks, credentials) | Guardrail | A rule written in Markdown |
| Progressive disclosure | The agent reads a small entry first and opens deeper pages only when needed | One hop away | Importing a file, which loads it at once |

## 1. The problem

I need to tell an agent how to behave. Some of it is a single habit (do not run two cleanup lanes forever). Some of it is a procedure, as in a bank: what can go wrong, which guardrails apply, who owns what, who confirms. One shape does not fit both.

## 2. Two shapes

```mermaid
flowchart LR
    A["AGENTS.md<br/>the map"] --> P["Primitive pages<br/>one rule each,<br/>each says when to open it"]
    A --> G["AI Work Guide<br/>standard operating procedures<br/>for engineers and agents"]
    G --> R["Risks R1 to R4"]
    G --> S["Guardrails"]
    G --> O["Shared responsibilities"]
    G --> Q["How to ask"]
    G --> W["Whom to ask to confirm"]
    P --> E["Enforcement<br/>permissions, hooks, credentials"]
    G --> E
    style G fill:#d44,stroke:#d44,color:#fff
    style E fill:#2a7,stroke:#2a7,color:#fff
```

The lecturer's side is the flat set of pages (`cleanup.md`, `lean-agent-context.md`, `two-way-doors.md`). The guide is my side, built around risks, guardrails and shared responsibility.

## 3. Comparison

| | Primitive page | AI Work Guide |
|---|---|---|
| Unit | One principle | A set of procedures with shared responsibilities |
| Answers | "How do I handle this one thing?" | "What can go wrong, which guardrails apply, who owns what, who confirms?" |
| Reader | The agent, mid-task | Engineers and agents, ahead of the work |
| Size | Short, one screen | Book length, so it needs its own map |
| Loaded | On demand, when the task touches it | On demand by risk or chapter, read in full when onboarding |
| Changes when | One habit changes | The risks or ownership change |
| Strong at | Cheap context, easy to add and delete, one owner per page | Control and consistency: the same risk is handled the same way everywhere, and humans and agents read one source |
| Weak at | Pages drift apart and no page shows the whole picture | Costly to load whole, and a long book is skimmed |

The guide column of this table is my reasoning from how I described the guide. The primitive column for the lecturer is read from his slide.

## 4. What goes where

| Information | Home | Why |
|---|---|---|
| A rule for every task (never read secrets, no installs without a yes) | AGENTS.md | It must apply every time, so it cannot sit one hop away ([note 02](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md)) |
| One habit with a trigger ("do not run two lanes forever") | Primitive page | The agent opens it only when the task matches |
| The risks R1 to R4 and how each is handled | AI Work Guide | One shared source for people and agents |
| What the agent decides alone, and what it must ask | AI Work Guide | It is a shared-responsibility split |
| How to ask, and whom to ask for confirmation | AI Work Guide | It is an escalation path |
| Why a choice was made | ADR in `docs/decisions/` | It is a decision, not a rule ([note 01](01_ADRs_Keep_The_Why_In_The_Repo.md)) |
| Steps to operate or fix | Runbook | A procedure, edited in place |
| A limit that must not be crossed | Permissions, hooks, credentials, written in the guide as a guardrail | Text only guides, a check enforces |

```mermaid
flowchart TD
    I["A piece of guidance"] --> Q1{"Must it apply<br/>to every task?"}
    Q1 -->|yes| AG["AGENTS.md"]
    Q1 -->|no| Q2{"Is it one habit<br/>with a clear trigger?"}
    Q2 -->|yes| PP["Primitive page"]
    Q2 -->|no| Q3{"A risk, a responsibility<br/>or an escalation?"}
    Q3 -->|yes| GU["AI Work Guide"]
    Q3 -->|no| DR["ADR or runbook"]
    AG --> EN{"Is a breach costly?"}
    PP --> EN
    GU --> EN
    EN -->|yes| EF["Also enforce it<br/>outside the text"]
    style EF fill:#2a7,stroke:#2a7,color:#fff
```

## 5. Industry check

- **On-demand loading is standard.** Claude Code skills keep only the description in context and load the full content when invoked. Rules with a `paths` field load only when matching files are in play.
- **The always-loaded file stays small.** Claude Code sets a target under 200 lines, so the guide cannot live there.
- **Text does not enforce.** My [note 03 of Week 3, Lecture 1](../Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md) reached the same point from Claude Code permissions and OWASP.

## Why the guide has a Confirmation section

The creator and reviewer at the top say who wrote the text and who read it, on one date. A guide describes rails that can drift: a deny rule deleted, a token widened, a hook switched off. Confirmation lists each rail with a check that proves it holds, who runs it, how often, and the date it was last confirmed. It also turns a rule into something I can test, as in [note 05](05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) and [note 04](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md). The template is in [`docs/ai_working_guide/template.md`](../docs/ai_working_guide/template.md).

## Cautions

- I describe the guide from memory of its structure. Its R1 to R4 may differ from the fleet-lab R1 to R4 in Lecture 5, so I do not equate them.
- I have not tested whether an agent opens the right chapter of the guide on its own.

## Open questions

- Should the guide be split into chapters, each with a "when to open" line, so the agent reads only the risk it touches?
- Where does the guide sit next to `docs/`: as its own folder, or outside the repo?

## Summary

Primitive pages are cheap, narrow and on demand. The guide is a set of standard operating procedures: risks, guardrails, shared responsibility and escalation. Always-on rules stay in AGENTS.md. Anything costly to breach is also enforced by permissions.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | A map plus small pages the agent opens on demand | **Agrees** | [Claude Code skills](https://code.claude.com/docs/en/skills.md) (description in context, full content on invoke), [memory](https://code.claude.com/docs/en/memory.md) (path-scoped rules) | 2026-12-13 |
| 2 | The lecturer's pages are `cleanup`, `lean-agent-context` and `two-way-doors` | **Lecture-specific**, read from his slide | The slide, `img/agents-md-map-slide.png` | 2026-12-13 |
| 3 | A written rule guides, a check enforces | **Agrees**, carried from the earlier note | [Week 3, L1: 03](../Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md) | 2026-12-09 |
| 4 | The guide's content and strengths | **Unverified**. My own description. Verify before presenting | none | 2026-12-13 |

## Sources

- [Claude Code skills](https://code.claude.com/docs/en/skills.md) and [memory](https://code.claude.com/docs/en/memory.md), read in part
- The lecturer's slide, copied to `img/agents-md-map-slide.png`
- The comparison and the placement table are my own reasoning.
