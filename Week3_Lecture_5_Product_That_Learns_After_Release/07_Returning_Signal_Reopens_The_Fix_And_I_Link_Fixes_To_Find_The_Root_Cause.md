# 7. A returning signal reopens the earlier fix, so I link the fixes, find the one cause behind both and propose one better fix for approval

> A quick fix can close a symptom and leave the cause. When the problem comes back in a new form, I do not fix it the same way. The agent finds the earlier fix, links the two, looks for the single cause behind both, and waits for me before it builds the better solution. The proof that it worked is that the signal goes quiet.

Related: [05 When the agent stops](05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md) · [06 Agents over-build](06_Agents_Over_Build_So_I_Give_Context_First_And_Check_Size_Against_The_Ask.md) · [01 Friction loop](01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [04 Signal to reply](04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md) · [Reminder: a simplicity check](../notes_for_later_use/2026-12-27-add-a-simplicity-check-to-my-agent-workflow-s03e05-note-06.md) · [W3 L5 09 Where the lesson goes](09_Every_Activity_Ends_With_Where_Did_The_Lesson_Go.md)

Source: the S03E05 lesson, "Synthesis" and its second figure. Sentry's issue-status docs (updated 2026-12-08), Sentry's recurrence cookbook and Datadog's regression docs read 2026-12-27. One reopened-bugs study from its abstract.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Regression | A resolved problem that comes up again | Sentry's "Regressed" status | A new bug in new code |
| Fix record | A short note with the symptom, the suspected cause, the files, the decision and the evidence of a fix | Post-fix note | A commit message |
| Link | A pointer from the new problem to every earlier fix that touched the same cause | Related issue | A duplicate |
| Root cause | One reason behind several symptoms | Underlying cause | The first symptom I saw |

## 1. The problem

Hard problems often get a quick fix that covers one case. If the problem returns and I fix it the same way, I may undo a decision and see it again. The lesson shows a better route: use the returning signal to go back to the earlier fix.

## 2. The lesson's picture

![A track with seven points: Problem reported (a symptom), Quick fix (covers one case), Comes back (in a new form), Fix at the root (covers every case), Person approves (before it is built) and Signal goes quiet (proof it worked). A dashed side line from "Comes back" is the rejected option, fix it the same way, which undoes a decision and comes back. Instead a red path drops below the surface into context, through earlier issues (what was fixed, and how), recorded decisions (why it is built this way) and product context (how people use it) to one root cause, the one reason behind both symptoms, and then rises to the fix at the root.](img/fix-revision-using-signals-and-triggers.png)

**Important**
- The new signal is what triggers the dig, and the dig starts from the old fix.
- Three sources feed it: earlier issues, recorded decisions and product context.
- The new fix covers every case and waits for a person before it is built.
- The last step is proof by silence: the signal goes quiet.

**Not important**
- The exact spacing of the seven points.

## 3. What the agent must be able to do

| Capability | What it takes | What the tools give |
|---|---|---|
| Notice that it came back | A watched signal tied to the earlier fix | Sentry marks a resolved issue that returns as Regressed, and a plain Resolve counts any later event as one. Resolving by release tells it which versions are expected noise. Datadog tags a regression the same way |
| Find the earlier fix | Fix records, issue links, the resolving commit, and a search by the same files and error | Sentry's activity history shows when and how an issue was resolved. A cookbook agent then runs `git log` from the resolving commit over the same files. It works only if the repository is connected and the fix was resolved through a commit or pull request |
| Link a return in a new form | A match on cause, not only on error text | The Sentry page does not say how events are grouped into the same issue, so a changed form may arrive as a new issue and the link is my job |
| Propose one better fix | Both symptoms reproduced, the earlier decision read, the cause stated | The cookbook agent opens a pull request that changes one to three files, or posts comments. It treats the symptom, so my loop adds the approval step |

## 4. The loop

```mermaid
flowchart TD
    F["Fix merged with a fix record"] --> W["Signal watched"]
    W --> B{"Comes back?"}
    B -->|"no, quiet"| Q["Closed: the signal went quiet"]
    B -->|"yes"| L["Find earlier fixes: issue link,<br/>resolving commit, same files, decisions"]
    L --> R["One cause behind both symptoms"]
    R --> P["One better fix proposed"]
    P --> A{"I approve?"}
    A -->|"yes"| I["Build, with proof for both symptoms"]
    A -->|"no"| X["Record why"]
    I --> W
    style A fill:#d44,stroke:#d44,color:#fff
    style Q fill:#2a7,stroke:#2a7,color:#fff
```

| Step | Check |
|---|---|
| Fix record | Written in the same pull request as the fix, with the decision it relies on |
| Link | Both symptoms and what the first fix covered and missed sit in one recurrence entry |
| Cause | A reproduction of each symptom passes with the new fix, and the old fix's reproduction still passes |
| Approval | A fix that would undo an earlier decision is a case for me, as in [05](05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md) |
| Size | The new fix is checked against the ask, as in [06](06_Agents_Over_Build_So_I_Give_Context_First_And_Check_Size_Against_The_Ask.md) |
| Quiet | No new events for a period I set, such as four weeks, **and** the signal was still being collected, **and** the affected behavior was used in that period (a usage count or a synthetic check). Silence alone is not evidence |

## Cautions

- **False regressions.** Release tags decide what counts as a return, so events from old releases or with no release value can reopen or fail to reopen an issue.
- **Every update can start a run.** The cookbook warns that each matching issue update starts a cloud agent run even if the instructions say to stop early.
- **A symptom fix is the default.** The agent has to be told to look for the cause first.
- **The history has to exist.** Without fix records and decisions the dig finds nothing.
- **Fixes fail often.** A study of 47 JIRA projects names four reasons for reopened bugs: patch or integration issues, documentation, incorrect assessment, and reasons absent from the report.

## Summary

I record every complex fix, watch its signal, and when it returns I have the agent link the old fix, find the one cause and propose a single fix for my approval. Silence closes it.

## Open questions

- Which watched signal can I tie to a fix: a tracker status, a log pattern or a user report?
- How do I match a return in a new form when the tool groups it as a new issue?
- Where do fix records live so the agent finds them before it plans?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | An agent linked a returning issue to the earlier fix, found a better fix and waited for approval | **Lecture-specific**: one project's account | S03E05 lesson | 2026-12-27 |
| 2 | A resolved issue that returns is marked Regressed, and release-based resolve decides which versions count | **Agrees** | [Sentry issue status](https://docs.sentry.io/product/issues/states-triage/) | 2026-12-27 |
| 3 | A resolved error that recurs in a newer version is tagged as a regression | **Agrees** | [Datadog](https://docs.datadoghq.com/error_tracking/regression_detection) | 2026-12-27 |
| 4 | Sentry groups a changed form of an error as a new issue | **Unverified**: the status page does not describe grouping, and I did not read the grouping page | | 2026-12-27 |
| 5 | A regressed issue can start an agent that finds the original fix through history and opens a pull request for small fixes | **Agrees**, a vendor cookbook, undated | [Sentry cookbook](https://sentry.io/cookbook/regressed-issue-to-pr-cursor/index.md) | 2026-12-27 |
| 6 | Bugs are reopened for four main reasons across 47 JIRA projects | **Agrees**: abstract, preprint | [arXiv 2202.08701](https://arxiv.org/abs/2202.08701) | 2026-12-27 |

## Sources

- S03E05 lesson, "Synthesis". [Sentry: issue status](https://docs.sentry.io/product/issues/states-triage/), [Sentry cookbook](https://sentry.io/cookbook/regressed-issue-to-pr-cursor/index.md), [Datadog regression detection](https://docs.datadoghq.com/error_tracking/regression_detection), [arXiv 2202.08701](https://arxiv.org/abs/2202.08701).
- Sections 3 and 4 are my own reasoning.
