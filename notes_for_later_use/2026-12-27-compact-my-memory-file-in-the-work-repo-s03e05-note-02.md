# Compact the memory and changelog file in my work repository

Date: 2026-12-27
Topic: the file that records what is done and what is open in my work repository has grown too large to keep in an agent's context
Lecture: S03E05 Products that learn after release, the weekly deletion run

Related: [S03E05 02 Weekly night run proposes what to delete](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md) · [S03E05 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [W3 L2 02 AGENTS.md is a map](../Week3_Lecture_2_SDLC_Development_Environment/02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md)

I want to get back to this on Monday or Tuesday and change how I work in my work repository. I have not seen that file from this repo. The repo is closed to me here, so everything below is a plan to test there.

## The problem

My `Memory.md` in the work repository doubles as a changelog and has become too large. A loop that only adds makes agents worse, because they struggle to find the current state among history (the lesson's "deleting is as important as adding"). This knowledge base has the same shape: its `CHANGELOG.md` is over 180 KB in more than 560 lines and 17 sections, each with a long Done list and a short Gaps list.

## The idea

| Part | What it holds | Where it lives |
|---|---|---|
| State | One status line per area, plus open gaps, open questions and unverified items, as they are | The main file, small enough to read at the start of every task |
| History | The Done entries, moved without rewriting | An archive folder, one file per area, opened only when I ask why |
| Rule | When an area is complete, or the main file passes about 40 KB, I run a compaction session that moves its Done entries to the archive | One short rule in AGENTS.md |

## What to do on Monday or Tuesday

1. Measure the file: size, number of sections, and how much is Done against open items.
2. Decide what must stay in the main file: anything an agent needs to decide a task, which is open problems, active decisions and unverified claims.
3. Choose archive or delete. Archive loses nothing, and git history keeps the rest.
4. Write the rule in AGENTS.md and the trigger (an area complete, or the size limit).
5. Run one compaction session on the oldest area and check the result.

## Small test

Give an agent the compacted file and one real task. Pass: it finds the open gaps and the relevant decision without opening the archive, and the file read costs clearly fewer tokens than before.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [S03E05 02 Weekly night run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md) | Why code and notes pile up, and the weekly run that proposes deletions |
| [S03E05 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) | The loop that only adds rules makes agents worse, so every guardrail gets a review date |
| [W3 L2 02 AGENTS.md is a map](../Week3_Lecture_2_SDLC_Development_Environment/02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) | Keeping the agent's entry file short and pointing to the rest |

## Open questions

- Is the file loaded at the start of every session, or only on demand? That decides how much the size costs.
- Does any process read the old Done entries, such as a release note or an audit?
- Should the compaction run as a weekly scheduled task that proposes the move, as in note 02, or stay a session I start?
