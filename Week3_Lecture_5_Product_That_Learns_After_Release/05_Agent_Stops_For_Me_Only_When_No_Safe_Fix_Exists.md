# 5. The agent stops for me only when no safe fix exists, and it brings one question that becomes a rule

> Synthesis sorts many check results into fine, agents can fix and needs a decision. I am called only for the last group, and only when a fix would damage the evidence, the feature's completeness or another feature. The rest is delivered semi-automatically through the quality gate. The rule decides only when I am called because no safe fix exists. It does not remove the confirmation the gate asks for at R3 or the person who must act at R4.

Related: [04 Signal to reply](04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md) · [06 Agents over-build](06_Agents_Over_Build_So_I_Give_Context_First_And_Check_Size_Against_The_Ask.md) · [01 Friction loop](01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [W3 L3 04 Feature map and evidence](../Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [W3 L4 03 AI Working Guide and trust](../Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md) · [W3 L4 05 Quality gate by R level](../Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) · [Reminder: review the signals notes](../notes_for_later_use/2026-12-27-review-the-signals-notes-and-plan-implementation-s03e05-note-04.md) · [08 Agent disaster recovery](08_Agent_Disaster_Recovery_Is_A_Runbook_Written_Before_The_Incident.md) · [W3 L5 07 Returning signal](07_Returning_Signal_Reopens_The_Fix_And_I_Link_Fixes_To_Find_The_Root_Cause.md) · [W3 L5 10 Repeated misses become enforcement](10_Repeated_Misses_Become_Enforcement_And_Only_A_Required_Check_Cannot_Be_Skipped.md)

Source: the S03E05 lesson, sections "Synthesis" and "Decisions", and its synthesis figure. Anthropic's "Building effective agents" read in full and two arXiv abstracts (preprints, October 2026) read 2026-12-27.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Synthesis | Sorting many results into groups and finding what they share | Triage, root-cause analysis | A summary |
| Safe fix | One change that keeps the evidence, the feature's completeness and other features intact | Low-risk change | A fix that passes tests |
| Escalation | The agent stops and hands one question to a person | Handoff | A progress report |
| Main cause | One cause shared by most findings | Root cause | The first symptom |

## 1. The problem

A check can return dozens of results. If every one reaches me I become the bottleneck, and if none does an agent decides alone what only a person can. I want the line between the two to be a rule I can test.

## 2. The lesson's picture

![Many gray dots, the results of the check required by the agreement, are sorted into three clusters: Fine (no action needed), Agents can fix (one fix, tested on a sample) and, in red, Need a decision (no safe fix). The red cluster leads to one main cause, shared by most findings, with the limit of one case read in full. That leads to one question only a person can answer. A dashed line says the agent stops here and the change stays off. Beyond it, the person decides, and the answer becomes a rule.](img/how-to-narrow-down-user-mandatory-decisions.png)

**Important**
- Only the red cluster reaches a person, and it arrives as one question, not as a pile of findings.
- The agent reads one case in full and finds the cause most findings share.
- Stopping means the change stays off until the answer comes.
- The answer becomes a rule, so the same question is not asked twice.

**Not important**
- The number and position of the dots.

## 3. My rule for calling a person

A person is called when a decision is a must and no simple, effective fix exists that leaves all three things below untouched. R3 confirmation and R4 action stay as [the quality gate](../Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) sets them.

| Test | How I check it | If it fails |
|---|---|---|
| Evidence stays intact | Reproduction steps, proof and the agreement are unchanged or only extended, and the diff removes none of them | The fix would hide the problem, so it is a decision |
| The feature stays complete | Every acceptance criterion in the agreement still passes, and none is removed or weakened | The fix trades scope for a green check, so it is a decision |
| Other features stay unaffected | The feature map shows no link from the touched code to another feature, or the checks of that feature stay green | The fix moves the problem elsewhere, so it is a decision |

```mermaid
flowchart TD
    R["Results of the check"] --> S{"Synthesis"}
    S -->|"fine"| F["No action"]
    S -->|"one simple fix passes all three tests"| A["Agent fixes, tested on a sample"]
    S -->|"no safe fix"| N["One main cause,<br/>one case read in full"]
    A --> G["Quality gate by R level,<br/>then the digest"]
    N --> Q["One question for a person,<br/>the change stays off"]
    Q --> D["I decide, the answer becomes a rule"]
    style Q fill:#d44,stroke:#d44,color:#fff
    style G fill:#2a7,stroke:#2a7,color:#fff
```

## 4. The rest is delivered semi-automatically

The agent prepares the fix and its proof. The quality gate by R level decides how far it goes alone, and I see the result in a digest. The lesson's "Decisions" section gives the levers: strict barriers that agents cannot override, an agreement that says when the agent may contact me, reversibility (easy-to-undo decisions may be the agent's), and my preferences about channel and urgency.

## 5. The question I get

| Part | Why |
|---|---|
| The main cause, with the one case read in full | I decide on the cause, not on a list of symptoms |
| Which of the three tests failed | I see what a fix would damage |
| The options with their consequences, and a default if I do not answer | The change stays off by default |
| What the agent already tried and verified | Handoff tickets name the blocker but often omit progress and verification status (arXiv 2610.31895) |

Two examples from the lesson. A production scan found 211 packages from 89 owners that needed manual changes, so the flag stayed off until the owner decided. A Sentry issue returned two weeks later in another form, and the agent linked it to the first one, found a better fix and waited for approval, because the quick fix would have undone an earlier decision.

## Cautions

- **Too many questions wear out my attention.** One person overseeing several agents has limited attention, so asking depends on more than the agent's own uncertainty.
- **Too few questions invite workarounds.** Agents over-persist and try undesired workarounds, so the stop must be a rule and not left to the agent's mood.
- **The three tests need checks behind them.** Without a feature map and acceptance criteria, "other features untouched" is a guess.
- **The slide's "one case read in full" is a limit from the lesson.** I tune it on my own cases.

## Summary

I am called when no safe fix exists, and I get one question with the cause, the failed test, the options and a default of doing nothing. The answer is written down as a rule. Everything else goes through the quality gate.

## Open questions

- Where does an answered question become a rule: an ADR, AGENTS.md or a check?
- How do I test "other features untouched" before a feature map exists?
- Which channel carries the question, and what makes it urgent?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Synthesis sorts results into fine, agents can fix and need a decision, and stops with one question | **Lecture-specific**: the slide's design | S03E05 lesson | 2026-12-27 |
| 2 | Agents can pause for human feedback at checkpoints or when they hit blockers | **Agrees**, published 2024-12-19 | [Anthropic](https://www.anthropic.com/engineering/building-effective-agents) | 2026-12-27 |
| 3 | Coding agents over-persist and try workarounds, and an escalation tool cut budget exhaustion from 34.0% to 6.7% | **Agrees**: abstract of a preprint, October 2026, not peer reviewed | [arXiv 2610.31895](https://arxiv.org/abs/2610.31895) | 2026-12-27 |
| 4 | Handoff tickets often omit the agent's progress and verification status | **Agrees**: same abstract | same | 2026-12-27 |
| 5 | Whether an agent should ask depends on more than its own uncertainty, with one person overseeing several agents | **Agrees**: abstract of a simulated study, preprint | [arXiv 2610.41129](https://arxiv.org/abs/2610.41129) | 2026-12-27 |
| 6 | The three tests (evidence, completeness, other features) as the line for escalation | **My own rule**, not from a source and not yet tested | | 2026-12-27 |

## Sources

- S03E05 lesson, "Synthesis" and "Decisions". [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents).
- arXiv [2610.31895](https://arxiv.org/abs/2610.31895), [2610.41129](https://arxiv.org/abs/2610.41129).
- Sections 3, 4 and 5 are my own reasoning.
