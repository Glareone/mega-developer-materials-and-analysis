# 9. After every activity the agent asks where the lesson goes, and I map each change to a real problem, a real feature and the product memory

> A feedback loop makes the product learn: after a fix, a review, a scheduled observation or a client call, an agent asks whether anything useful came out and which place should hold it, so nobody learns it twice. For this I need the changes tied to problems and features, and five places that remember.

Related: [03 Signals](03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md) · [04 Signal to reply](04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md) · [07 Returning signal](07_Returning_Signal_Reopens_The_Fix_And_I_Link_Fixes_To_Find_The_Root_Cause.md) · [08 Agent disaster recovery](08_Agent_Disaster_Recovery_Is_A_Runbook_Written_Before_The_Incident.md) · [W3 L3 04 Feature map](../Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [W3 L2 01 ADRs](../Week3_Lecture_2_SDLC_Development_Environment/01_ADRs_Keep_The_Why_In_The_Repo.md) · [W3 L2 06 PR template](../Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md)

Source: the S03E05 lesson, "Feedback loops". Anthropic's evals post read in full 2026-12-27. The mapping in section 5 is my own design.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Feedback loop | The path from what happened to a place that changes how the next piece of work goes | Learning loop | A dashboard |
| Product memory | In the lesson, one of five destinations: decisions made by people. I also use the word for the right side of my picture, the places the next activity reads from: decision records, knowledge base, eval cases, agent context and vision. The feature map sits on the changes side | Product knowledge | The agent's chat history |
| Feature map | One entry per feature with its links to other features | Capability map | A list of files |
| Decision record | A short note of a decision a person made and why | ADR | A commit message |
| Eval case | A saved check built from a failure that may return | Regression test | A one-off manual check |

## 1. The problem

Each activity can teach something: a bug shows a gap, a review shows a pattern, a client call shows a need. If the lesson stays in the chat, I pay for it again. I want it to land in the right place, and I want every change traceable to the problem it solved and the feature it touched.

## 2. The picture I keep

```mermaid
flowchart LR
    subgraph Signals["1. Signals"]
        S["Logs, webhooks, scans,<br/>support, sales, evals"]
    end
    subgraph Changes["2. Changes mapped to real problems and features"]
        P["Problem:<br/>an issue"] --> C["Change:<br/>a pull request"] --> F["Feature:<br/>a feature map entry"]
    end
    subgraph Memory["3. Product memory"]
        D["Decision records,<br/>knowledge base"]
        E["Eval cases"]
        X["AGENTS.md,<br/>principles, skills"]
        V["Product vision"]
    end
    S --> P
    F --> V
    C --> D
    C --> E
    C --> X
    Memory -.->|"context for the next activity"| P
    style Memory fill:#fff,stroke:#d44
```

Two things to read from it. Signals enter as problems. Changes leave the loop only when they are tied to a problem and a feature and have been written into the memory.

## 3. The lesson's picture

![Four activities, a bug fix, a review, a scheduled observation and a call with a client, feed one step in red: the agent evaluates the activity, asking did anything useful come out of it and where should it go. Product context (feature map, decisions, vision) feeds that step from above. If nothing useful came out, the activity is skipped. Otherwise the result goes to one of five places: issues (new work, S01E05), specifications (what the product does, S03E03 and S01E04), evaluations (failures that may come back, S02E05), product memory (decisions made by people, S03E02 and S01E03) or agent context (how agents should work, S01E02 and S03E02).](img/product-feedback-loops.png)

**Important**
- The evaluator reads the product context first. Without it the agent cannot tell a lesson from noise.
- "Nothing useful" is a valid outcome and ends in skip, so not every activity writes something.
- Five destinations, each tied to an earlier episode that built the place.
- The four activities are examples. Any activity can be evaluated the same way.

**Not important**
- The order of the activities and of the five destinations.

## 4. Where each lesson goes

After an activity the agent asks: did anything useful come out, and where should it go so nobody has to learn it again? It can answer only if it can read the product context.

| What was learned | It goes to | In my repository | It has landed when |
|---|---|---|---|
| New work that cannot be done now, a papercut | Issues | [01 Friction loop](01_Friction_Loop_Turns_Blockers_Into_Fixes.md) | An entry exists with the five fields |
| What the product does now | The feature map, and the vision if the direction moved | [W3 L3 04](../Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) | The entry and its links match the change |
| A failure that may return | An eval case | [W2 L1 16 Evals for agent changes](../Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md) | The case fails without the fix and passes with it |
| A decision a person made | Decision records, or the knowledge base | [W3 L2 01 ADRs](../Week3_Lecture_2_SDLC_Development_Environment/01_ADRs_Keep_The_Why_In_The_Repo.md), [Lecture 3: 13 Knowledge skill](../Lecture_3_Simplify_Codebase_&_Knowledge_Base/13_Knowledge_Skill_Anatomy.md) | The record names the change and the reason |
| How agents should work | AGENTS.md, principles or skills | [W3 L2 02 AGENTS.md map](../Week3_Lecture_2_SDLC_Development_Environment/02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) | A repeated comment became a check, not a paragraph |

Anthropic's evals post backs the third row: it says 20 to 50 simple tasks drawn from real failures is a good start, points to the bug tracker and the support queue as sources, and says converting user-reported failures into test cases makes the suite reflect real usage. Evals that start at a low pass rate can graduate to a regression suite. It also says to read the transcripts.

## 5. Mapping changes to problems and features

| Link | How I make it checkable |
|---|---|
| Change to problem | The pull request names the issue or signal it answers, and the check fails if the field is empty |
| Change to feature | The pull request names the feature map entry it touches, and the entry's links show what else may be affected |
| Feature to memory | If the behavior changed, the entry is updated in the same pull request, and a decision made on the way is recorded |
| Problem to evidence | The eval case or proof that the problem is gone is attached to the same issue |

The PR template is the door for this, as in [W3 L2 06](../Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md). Both fields are my proposal and untested.

## 6. Guards for the loop

- **Outside text does not write to memory.** A lesson drawn from a support ticket or a transcript is outside text. AGENTS.md and decision records are the most trusted files, so an agent proposes the change and I approve it.
- **Repeated guidance becomes enforcement.** If the same lesson is written twice, it becomes a check, as in [01](01_Friction_Loop_Turns_Blockers_Into_Fixes.md).
- **A skip is allowed.** Most activities teach nothing new, and a loop that writes every time fills the memory with noise.
- **Memory is kept small.** The weekly pass in the [compaction reminder](../notes_for_later_use/2026-12-27-weekly-compaction-and-review-run-s03e05-note-02.md) also prunes notes that no longer help.
- **A person decides what changes direction.** The vision and a decision record are mine, as in [05](05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md).

## Cautions

- **A log nobody reads is not memory.** I check that the next activity actually reads what was stored.
- **Too many lessons dilute the context.** A lesson earns a place only if it changes something later.
- **Stale entries mislead.** A feature map or decision record that disagrees with the code is worse than none.

## Summary

After each activity the agent asks where the lesson goes. Problems become issues, behavior goes to the feature map, failures become eval cases, decisions go to records, and agent guidance goes to AGENTS.md, principles or skills. Every change names its problem and feature, and a person approves what enters the most trusted files.

## Open questions

- Which of the five places do I already keep current, and which are empty?
- Can the pull request check read the feature map to validate the feature field?
- Who approves a lesson written into AGENTS.md when I am away?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | An agent evaluates each activity against the product context and sends the lesson to issues, specifications, evaluations, product memory or agent context, or skips it | **Lecture-specific**: the lesson's design, built on its earlier episodes | S03E05 lesson | 2026-12-27 |
| 2 | Failures from the bug tracker and support queue become eval cases, and 20 to 50 tasks is a good start | **Agrees**, published 2026-01-09 | [Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | 2026-12-27 |
| 3 | Capability evals can graduate to a regression suite, and transcripts should be read | **Agrees** | same | 2026-12-27 |
| 4 | Each pull request names its problem and its feature, with a failing check | **My proposal**, untested | | 2026-12-27 |
| 5 | Lessons from outside text must not write straight to AGENTS.md or decision records | **My reasoning**, see the triage reminder | | 2026-12-27 |

## Sources

- S03E05 lesson, "Feedback loops". [Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents).
- Sections 2, 5 and 6 are my own reasoning.
