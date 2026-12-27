# Make my repositories self-driven by resolving friction

Date: 2026-12-27
Topic: what a repository needs so that agents find what blocks them, fix it at the source, and ask me only for decisions
Lecture: S03E05 Products that learn after release, the friction loop and the lecture map ("get yourself out of the picture")

Related: [S03E05 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [S03E05 02 Weekly night run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md) · [W3 L2 02 AGENTS.md is a map](../Week3_Lecture_2_SDLC_Development_Environment/02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) · [W3 L4 03 AI Working Guide and trust](../Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md) · [Reminder: weekly compaction and review run](2026-12-27-weekly-compaction-and-review-run-s03e05-note-02.md)

I want to decide which of these parts my repositories already have, and add the missing ones one at a time. A self-driven repository is one where I keep only product and architecture calls.

## What the repository must hold

| Part | What it is | How an agent finds it |
|---|---|---|
| A short map | AGENTS.md as a table of contents, one hop to the page the task needs | It is read at the start of every task |
| One command that checks everything | A validate script that prints what failed and how to fix it | Named in the map |
| A friction channel | A place to file a blocker with five fields: what happened, what I wanted, how to reproduce, cost, first investigation | The map points to it, with the filter: reproducible and fixable in the repo |
| A named owner for each contract | A package, a service or a rule file that can change the contract | A path or a CODEOWNERS line in the entry |
| A promotion path | A repeated comment becomes a check, a failing check beats a paragraph | One page: lint, type, test, script, then prose |
| Decision records | The why, with dated amendments | Linked from the map, updated in the same PR as the fix |
| Limits | Which changes an agent may make alone: levels R1 to R4 and the one-way doors | In the AI Working Guide, linked from the map |

## The loops

| Loop | Trigger | Who acts | It closes when |
|---|---|---|---|
| Friction | An agent or I am blocked twice | The agent files, an agent fixes, I decide only on R3 and R4 | The same signal has not come back for two weeks |
| After each activity | A fix, a review, a call | The agent asks where the lesson goes: issue, spec, eval, decision or agent context | The lesson sits in one place |
| Weekly deletion and review | Schedule, at night | A cloud run proposes, I decide in the morning | Proposals merged or rejected with a reason |

## First steps for each repository

| Repository | First step |
|---|---|
| This Markdown repo | List repeated CodeRabbit comments from the last PRs and turn the top one into a check. Add a friction entry shape to AGENTS.md |
| My work repository | Add the friction entry shape and the filter to AGENTS.md, and find the three blockers agents hit most. Describe them without business detail |
| Any new repo | Start with the map and the validate command, then the friction channel |

## Small test

Take three real blockers from the last two weeks. Write each as an entry and run the filter. Fix one at its contract and record the decision. Pass: at least two entries pass the filter, the fix needed no workaround in a caller, and the signal is not seen again in two weeks.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [S03E05 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) | The five-step loop and the entry fields |
| [S03E05 02 Weekly night run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md) | The weekly deletion run |
| [W3 L2 02 AGENTS.md is a map](../Week3_Lecture_2_SDLC_Development_Environment/02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) | The entry file that tells an agent where answers live |
| [W3 L4 03 AI Working Guide and trust](../Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md) | What an agent may do alone and what needs me |
| [Reminder: weekly compaction and review run](2026-12-27-weekly-compaction-and-review-run-s03e05-note-02.md) | A report-only first run |

## Open questions

- Where do entries live: GitHub issues with a label, a file in the repo, or cards on a board?
- Who is the owner of each contract when a team owns it, and how does an agent find that owner?
- How do I keep entries free of untrusted text from outside?
