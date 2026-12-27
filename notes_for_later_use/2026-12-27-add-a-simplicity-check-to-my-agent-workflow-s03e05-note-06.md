# Add a simplicity check to my agent workflow

Date: 2026-12-27
Topic: on hard tasks in my work project the agent produces working but bloated code, with parts added "because we can" or because it did not know what existed
Lecture: S03E05 Products that learn after release, the Synthesis section on root causes and over-engineering

Related: [S03E05 06 Agents over-build](../Week3_Lecture_5_Product_That_Learns_After_Release/06_Agents_Over_Build_So_I_Give_Context_First_And_Check_Size_Against_The_Ask.md) · [S03E05 07 Returning signal](../Week3_Lecture_5_Product_That_Learns_After_Release/07_Returning_Signal_Reopens_The_Fix_And_I_Link_Fixes_To_Find_The_Root_Cause.md) · [S03E05 05 When the agent stops](../Week3_Lecture_5_Product_That_Learns_After_Release/05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md) · [Reminder: review the signals notes](2026-12-27-review-the-signals-notes-and-plan-implementation-s03e05-note-04.md) · [Reminder: weekly pass](2026-12-27-weekly-compaction-and-review-run-s03e05-note-02.md)

I want to measure the bloat in my own work first, then try the cheapest layers one at a time. I have not tried any of these on the work repository.

## Steps

1. Take the last ten agent changes on hard tasks. For each, list the files touched against what the task needed, and tag every extra as "because we can" or "did not know".
2. Add the minimal-change line from note 06 to AGENTS.md for ten new tasks and compare diff size and correctness with the ten before. Check that it does not cost correctness.
3. Add a scope challenge to my plan step: what existing code solves this, what is the minimum change, and a NOT in scope list.
4. Try one tripwire that compares the diff with the plan: files not named, new dependencies, new abstractions.
5. Write a decision record in the same pull request as each change, and check that the next agent finds it before planning.
6. At review, record the size against the ask.
7. For one complex fix, write a fix record. If its signal returns, have the agent find the earlier fix, link the two and propose one fix for my approval (note 07).

## Small test

Pass: the share of extras in step 1 is known, the prompt in step 2 cuts diff size on the ten new tasks without a correctness loss, and the tripwire catches at least one real case without noise on the others.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [S03E05 06 Agents over-build](../Week3_Lecture_5_Product_That_Learns_After_Release/06_Agents_Over_Build_So_I_Give_Context_First_And_Check_Size_Against_The_Ask.md) | The causes of bloat, the check of size against the ask, the tripwire and the context to give first |
| [S03E05 07 Returning signal](../Week3_Lecture_5_Product_That_Learns_After_Release/07_Returning_Signal_Reopens_The_Fix_And_I_Link_Fixes_To_Find_The_Root_Cause.md) | Linking an earlier fix to a returning problem, so one better fix covers both |
| [S03E05 05 When the agent stops](../Week3_Lecture_5_Product_That_Learns_After_Release/05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md) | The three tests that decide when a fix goes to me |
| [Reminder: review the signals notes](2026-12-27-review-the-signals-notes-and-plan-implementation-s03e05-note-04.md) | The build order that this check belongs to |
| [Reminder: weekly pass](2026-12-27-weekly-compaction-and-review-run-s03e05-note-02.md) | The scheduled run that can carry the size check |

## Open questions

- Which of my extras came from missing context and which from doing more than asked? That decides whether context or the prompt matters more.
- Do I keep the reviewer's blocking findings tied to rules the project already states?
