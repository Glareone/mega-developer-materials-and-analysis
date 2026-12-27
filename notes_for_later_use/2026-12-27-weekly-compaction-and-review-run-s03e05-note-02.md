# Run a weekly compaction and review pass on my repositories

Date: 2026-12-27
Topic: one scheduled run that compacts problems, knowledge and tests, and reviews the codebase for what can be removed or simplified
Lecture: S03E05 Products that learn after release, deleting as important as adding

Related: [S03E05 02 Weekly night run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md) · [S03E05 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [W3 L4 05 Quality gate by R level](../Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) · [Reminder: compact my memory file](2026-12-27-compact-my-memory-file-in-the-work-repo-s03e05-note-02.md) · [Reminder: make my repos self-driven](2026-12-27-make-my-repos-self-driven-resolve-friction-s03e05-note-01.md)

I want to try this once on one repository, as a report only. The run should read what agents add every week and tell me what to remove, merge or simplify.

## What one run covers

| Area | What the run does | What finds it, not the agent's opinion | Output |
|---|---|---|---|
| Problems | Close or merge friction entries and gaps that were fixed or duplicated, and move the done ones to an archive | The entry list and the merged PRs of the week | A short list to confirm |
| Knowledge | Find stale notes and docs, orphaned pages, duplicates, broken links, rows missing in indexes | The link checker and the index check | Proposed edits or deletions, each with the reason |
| Tests | Find duplicate tests, tests that guard nothing, and slow ones | A mutation check, so no detected fault is lost | A list of tests to remove or merge, with the check result |
| Codebase | Find dead code, flags past their rollout, one-use wrappers | A dead-code analyzer for the language | Small deletion proposals |
| Reorganize | Suggest a module split that lets old methods go | The agent's plan only | A plan for me, never code |

## Shape of the run

```mermaid
flowchart LR
    S["Weekly, at night"] --> A["Analyzers and checks"]
    A --> R["Agent sorts and writes<br/>one report, eight items or fewer"]
    R --> M["Morning: I decide"]
    M -->|"approve"| G["Gate by R level, then merge by me"]
    M -->|"reject"| N["Record why"]
    style M fill:#d44,stroke:#d44,color:#fff
```

## Rules

- The run proposes and never merges. Its branches carry a prefix and branch protection applies.
- An analyzer finds candidates first. The agent judges them.
- A test is removed only when a mutation check shows no loss.
- Data drops, auth and tokens always go to me.
- The report has at most eight items, as in the nightly PR triage idea.
- Every rejection is recorded, so the same item is not proposed again.

## Small test

Run it once as a report on one repository, with no changes made. Pass: at least half of the proposals are ones I would accept, no proposal is wrong in a way that loses behavior, and I know what the run cost in time and usage. Then allow it to open small deletion PRs for one area only.

## Open questions

- Which runner: a Claude Code cloud scheduled task (it acts as me), or a scheduled workflow in the repo?
- Which dead-code analyzer fits each of Python, C# and TypeScript?
- What is the first measure of "simpler": lines, flags, or the time an agent needs for the same task?
