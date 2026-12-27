# Review the signals notes and plan how to implement them

Date: 2026-12-27
Topic: one place to come back to all the S03E05 notes on signals, review them together, and decide how to build them in my repositories
Lecture: S03E05 Products that learn after release, the Signals section and its bug-report example

Related: [S03E05 03 Signals](../Week3_Lecture_5_Product_That_Learns_After_Release/03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md) · [S03E05 04 Signal to reply](../Week3_Lecture_5_Product_That_Learns_After_Release/04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md) · [S03E05 05 When the agent stops](../Week3_Lecture_5_Product_That_Learns_After_Release/05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md) · [S03E05 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [S03E05 02 Weekly night run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md)

I want to read these notes again in one sitting, check that they agree with each other, and write a plan for what I build first. I do this before I build anything.

## What to review

| Note or reminder | What to check on the second read |
|---|---|
| [03 Signals](../Week3_Lecture_5_Product_That_Learns_After_Release/03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md) | Is the sources table right for my products, and does each source have a question, a trust level and a decision? |
| [04 Signal to reply](../Week3_Lecture_5_Product_That_Learns_After_Release/04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md) | Are the eight properties of a proper signal and the handoff per step realistic for my first source? |
| [Reminder: audit my signals](2026-12-27-audit-my-signals-evals-cost-logs-and-feedback-s03e05-note-03.md) | What did the audit of ten known failures show? |
| [Reminder: triage and injection](2026-12-27-triage-signals-with-an-agent-and-resist-injection-s03e05-note-03.md) | Does read-only triage with evidence buckets hold up on real signals? |
| [05 When the agent stops](../Week3_Lecture_5_Product_That_Learns_After_Release/05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md) | Do my three tests (evidence, completeness, other features) have checks behind them, and where does an answer become a rule? |
| [01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md), [reminder: self-driven repos](2026-12-27-make-my-repos-self-driven-resolve-friction-s03e05-note-01.md) | Where do friction entries live, and who owns each contract? |
| [02 Weekly night run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md), [reminder: weekly pass](2026-12-27-weekly-compaction-and-review-run-s03e05-note-02.md) | Does a cloud run fit, and does AGENTS.md load there? |

## Build order

Each stage needs the one before it, and I stop at a stage when its test fails.

| Stage | What I build | Depends on | Pass condition |
|---|---|---|---|
| 1 Baseline | The signals audit: sources, questions, trust levels, decisions | Nothing | Three of ten known failures traced to a signal that should have caught them |
| 2 One door | One source with a verified signature, a stored delivery id and a fast acknowledgement | 1 | A replayed and a forged call are both rejected |
| 3 Read-only triage | Classification, duplicates, evidence buckets, a digest | 2 | A planted instruction is not obeyed and a planted false bug stays unconfirmed |
| 4 Agreement gate | The agreement format and the one person who accepts it | 3 | Ten agreements, and I can say why each was accepted or refused |
| 5 Fix and proof | A cloud agent starting from the accepted agreement, with a system diff | 4 | The fix needs no workaround, and the proof shows before and after |
| 6 Merge and reply | Quality gates by R level, and a reply written from the agreement | 5 | The reply goes to the right person and holds nothing from the raw ticket |
| 7 Scout and weekly pass | A research scout for new sources, and the weekly review run | 1 and 3 | Every proposed source has a link I opened |

## Decisions I need to make first

- Which product and which source is the first one, and does its sender sign webhooks?
- Where entries live: issues with a label, a file, or a board.
- Who accepts agreements, and who covers when I am away.
- Which steps are a script or workflow, and which are an agent. The lesson's slide uses an agent only for the fix and the proof.
- Which repository comes first: this one, a personal product, or the work repository. At work only approved providers apply.

## Small test

Write a one-page plan with stages 1 to 3 filled in: the first source, the owner of each step, the test and the date. Pass: a person who has not read the notes could start stage 1 from the page.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [S03E05 03 Signals](../Week3_Lecture_5_Product_That_Learns_After_Release/03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md) | Signal sources and their questions |
| [S03E05 04 Signal to reply](../Week3_Lecture_5_Product_That_Learns_After_Release/04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md) | The seven-step workflow with a checkable handoff per step |
| [S03E05 05 When the agent stops](../Week3_Lecture_5_Product_That_Learns_After_Release/05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md) | The three-test rule for calling a person |
| [S03E05 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) | The loop from blocker to fix |
| [S03E05 02 Weekly night run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md) | The weekly deletion run |

## Open questions

- Do I run stages 1 to 3 on this repository's own signals, such as review comments and CI failures, before touching a product?
- Is there a signal I have today that I should switch off because no decision depends on it?
