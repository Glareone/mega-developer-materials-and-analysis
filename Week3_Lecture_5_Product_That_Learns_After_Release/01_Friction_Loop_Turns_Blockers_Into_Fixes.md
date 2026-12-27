# 1. A friction loop turns what blocks an agent into a fix at the contract, and it is closed only when the signal goes quiet

> When an agent is blocked by my repo, I log it once with a strict filter, route it to the owner, fix the contract instead of working around it, and measure the signal again. The practice rests on OpenAI's engineering account and open-source tools. No study I found tests friction logs.

Related: [W3 L3 10 Feedback structures for agents](../Week3_Lecture_3_AI_Native_Product_development/10_Feedback_Structures_For_Agents.md) · [W3 L3 08 Product engineer position](../Week3_Lecture_3_AI_Native_Product_development/08_Product_Engineer_Position_Within_Organization.md) · [W3 L2 02 AGENTS.md is a map](../Week3_Lecture_2_SDLC_Development_Environment/02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) · [W3 L4 03 AI Working Guide and trust](../Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md) · [W3 L4 05 Quality gate by R level](../Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) · [W2 L5 14 Replay is evidence](../Week2_Lecture_5_Agent_Reliability/14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md) · [S03E05 07 Returning signal](07_Returning_Signal_Reopens_The_Fix_And_I_Link_Fixes_To_Find_The_Root_Cause.md) · [W3 L5 10 Repeated misses become enforcement](10_Repeated_Misses_Become_Enforcement_And_Only_A_Required_Check_Cannot_Be_Skipped.md) · [W3 L5 02 Weekly night run](02_Weekly_Night_Run_Proposes_What_To_Delete.md) · [W3 L5 03 Signals](03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md) · [W3 L5 04 Signal to reply](04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md) · [W3 L5 05 When the agent stops](05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md) · [W3 L5 08 Agent disaster recovery](08_Agent_Disaster_Recovery_Is_A_Runbook_Written_Before_The_Incident.md)

Source: the S03E05 lesson text (Feedback loops), Kody's `friction-log.md`, `harness-engineering.md`, `file-friction` skill, ADR 0056, issue 2966 and PR 2986 read through `gh` on `main`, OpenAI's harness-engineering post, the papercuts repositories, and one arXiv abstract. Checked 2026-12-27.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Friction | Something in the repo that blocks or slows an agent or a person, more than once | Papercut (papercuts tools), "AI slop" cleanup (OpenAI) | A product bug, or the agent's own mistake |
| Contract | The thing the friction points at: an API, a type, a setup step, a script, a rule | Interface | A contract between companies |
| Owner | The place that can change the contract: a repo, a package, a team | Code owner | The agent that hit the problem |
| Guardrail | A mechanical check that fails when the mistake repeats: lint, type, test | Enforcement ([W3 L2 05](../Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md)) | A paragraph of advice |
| Quiet | The original signal does not come back after the fix | Fix held | The ticket being closed |

## 1. The problem

Agents hit the same blockers again and again: a missing setup step, a misleading type, a brittle test. Each agent works around it and forgets. I want one path from "the agent was blocked" to "the repo no longer blocks it", with me involved only where a decision is needed.

## 2. The loop

```mermaid
flowchart LR
    B["Agent is blocked<br/>and works around it"] --> G{"Gate: reproducible<br/>and fixable in the repo?"}
    G -->|no| X["Do not log"]
    G -->|yes| E["Entry: what happened,<br/>wanted, reproduce, cost"]
    E --> O["Route to the owner<br/>of the contract"]
    O --> D{"Needs a person's<br/>decision?"}
    D -->|no| F["Fix the contract,<br/>not the caller"]
    D -->|yes| P["Park with a summary<br/>and a recommended fix"]
    P --> F
    F --> K["Record why: ADR note<br/>or guardrail"]
    K --> M["Measure again:<br/>did it go quiet?"]
    style M fill:#d44,stroke:#d44,color:#fff
    style F fill:#2a7,stroke:#2a7,color:#fff
```

- **Important:** the last step. A merged fix is not the end: the loop is closed when the signal is measured again and stays quiet (the lesson's last step, which no tool in section 6 covers).
- **Not important:** the tool that holds the entries. Kody, a markdown file and a JSONL ledger all work.

## 3. What an entry holds

Kody's current friction log files each entry as a card on a factory board with nightly triage. Its issue 2966, from October 2026 and labeled `friction`, used five fields. I copy them, because the next agent must be able to act without my session.

| Field | Content in the Kody example (shortened) |
|---|---|
| What happened | A cloud agent called the credential bootstrap and got HTTP 400: the account already has 50 active tokens |
| What you wanted | The call succeeds without the agent revoking another run's token |
| How to reproduce | On an account with 50 active tokens, call the bootstrap operation and run the returned command |
| Cost | Blocked the CLI path that shipping needs. The workaround revokes other agents' tokens |
| Preliminary investigation | 50 tokens listed, almost all named bootstrap, created the day before. No open issue matched |

## 4. The gate: what to log and what to skip

Two questions from the open-seo papercuts skill, plus Kody's filing policy.

| Log it | Skip it |
|---|---|
| Reproducible for anyone, not only this session | One-off confusion |
| Fixable in the repo: a missing step, a misleading type, a brittle test | The agent's own sandbox or permission errors, shell mistakes, flaky runs |
| Recurring, with a clear owner | Provider outages, third-party limits, product bugs (they go to normal issues) |
| A leftover after I fixed the obvious part in scope | A papercut I can fix now: fix it and mention it |

Never put secrets or raw environment dumps in an entry (papercuts README).

## 5. A worked case: the token cap, about ten hours

| Time (UTC, 2026-10-06) | What happened | Who |
|---|---|---|
| Morning | Cloud agent blocked by the 50-token cap, revokes 3 idle tokens, files issue 2966 (label `friction`) | Agent |
| Next sweep (lesson's account) | Finds the root cause: every new cloud agent mints its own token. Auth is a decision, so it parks the issue with a recommended fix | Agent |
| 14:43 | PR 2986 merged, 9 h 47 min after the issue was opened: lifetime required on every mint, cap raised to 500, least-life tokens reclaimed at the cap | Agent and Kent's sign-off |
| Same PR | ADR 0056 amended with a dated entry, so the next agent reads the rule | Agent |

The fix is at the contract: Kody's policy says to fix the owning package, not to add aliases or caller-specific fallbacks. Kent's part was the one auth decision.

## 6. What researchers and vendors recommend

| Source | Recommendation | Evidence level |
|---|---|---|
| [OpenAI](https://openai.com/index/harness-engineering/) | Treat a struggling agent as a signal: ask what is missing and make it "both legible and enforceable". Move a rule from docs to custom linters whose messages carry the fix. A doc-gardening agent works "like garbage collection" | One team's account of one product |
| [open-seo papercuts](https://github.com/every-app/open-seo) | Gate hard before logging. Review: re-test, deduplicate, check it still reproduces, then move to Resolved | A tool, no measured results |
| [treygoff24/papercuts](https://github.com/treygoff24/papercuts) | Append-only ledger with severity. File it and keep working | A tool, no recurrence detection |
| [arXiv 2605.29442](https://arxiv.org/abs/2605.29442) | 20,574 sessions: 90.5% of misalignments cost effort and trust, 91.5% need a user correction | Real data, but it studies developer pushback, not friction logs |

None of the tools detects recurrence or checks that a fix held. The lesson's "measure again" step is therefore my own job, and I add it.

## 7. Applying it to my three targets

My own reasoning, not from the lecture.

| | This Markdown repo | My work repository | Generic |
|---|---|---|---|
| Friction looks like | A rule in AGENTS.md that is unclear, a check that fails without a hint, a README row that is missed | Abstract: a setup step, a type, a test the agent keeps tripping on | Any block the agent works around |
| Owner | AGENTS.md, `.claude/rules`, or a check script | The service or package that holds the contract | The owner of the contract |
| Fix at the contract | Turn a repeated review comment into a check | Fix the type or the step, not a caller | Guardrail before advice |
| Needs me | A rule that changes how notes are written | A change to auth, data or a contract (R3, R4) | A one-way door |
| Closed when | The same comment does not come back in two PRs | The same error is not seen for two weeks | The signal is quiet |

## Cautions

- The evidence is thin. OpenAI describes the practice, and the tools are young. I found no study that tests friction logs.
- An entry can carry words from an untrusted source. The lesson says to keep prompt injection in mind, so an entry holds facts and reproduction steps, not instructions.
- A loop that only adds rules makes agents worse. Every guardrail I add gets a review date. At that date I check whether the invariant it protects still matters. A quiet guardrail may be quiet because it works, so I remove one only when its invariant is gone.
- Too many entries bury the real ones. The gate is what keeps the log useful.

## Summary

A friction loop has five steps: catch, filter, route, fix at the contract, measure. The sources give me the first four. The fifth I add: I close the loop only when the signal goes quiet, and I remove a guardrail only when the invariant it protects no longer matters, not because it stopped firing.

## Open questions

- Where do entries for this repo live: GitHub issues with a `friction` label, or a file?
- Which repeated CodeRabbit comment in my PRs would be the first one to turn into a check?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The token-cap fix shipped about ten hours after the first block | **Agrees**: issue opened 04:56, PR merged 14:43 UTC on 2026-10-06 | `gh` on issue 2966 and PR 2986 | 2026-12-27 |
| 2 | Friction is filed as issues labeled `friction` and a daily job picks them up | **Outdated**: issue 2966 had that label in October 2026, but the current doc files cards on a factory board with nightly triage | Kody `friction-log.md` on `main` | 2026-12-27 |
| 3 | The agent parked the auth change for Kent | **Agrees**: the PR says Kent signed off on the design | PR 2986 | 2026-12-27 |
| 4 | The decision record got a dated note | **Agrees**: ADR 0056 lists an amendment on 2026-10-06 | ADR 0056 | 2026-12-27 |
| 5 | A struggling agent is a signal of a missing capability, made legible and enforceable | **Agrees** | [OpenAI harness engineering](https://openai.com/index/harness-engineering/) | 2026-12-27 |
| 6 | A recurring doc-gardening agent works like garbage collection on stale docs | **Agrees** | same page | 2026-12-27 |
| 7 | Log only what is reproducible and fixable in the repo | **Agrees** for the open-seo skill. It is one project's rule | [SKILL.md](https://raw.githubusercontent.com/every-app/open-seo/main/.agents/skills/papercuts/SKILL.md) | 2026-12-27 |
| 8 | 90.5% of misalignment episodes cost effort and trust | **Agrees**, from the abstract only | [arXiv 2605.29442](https://arxiv.org/abs/2605.29442) | 2026-12-27 |
| 9 | No study tests friction logs | **Unverified**: from two standard searches. Verify before presenting | web search | 2026-12-27 |
| 10 | The loop is closed when the signal goes quiet | **Lecture-specific**. No source tool measures it | S03E05 lesson | 2026-12-27 |

## Sources

- S03E05 lesson text, "Feedback loops".
- Kody repository: [friction-log.md](https://github.com/kody-hq/kody/blob/main/docs/contributing/friction-log.md), [harness-engineering.md](https://github.com/kody-hq/kody/blob/main/docs/contributing/harness-engineering.md), [issue 2966](https://github.com/kody-hq/kody/issues/2966), [PR 2986](https://github.com/kody-hq/kody/pull/2986), [ADR 0056](https://github.com/kody-hq/kody/blob/main/docs/contributing/decisions/0056-cli-credential-bootstrap.md).
- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/), [open-seo](https://github.com/every-app/open-seo), [papercuts](https://github.com/treygoff24/papercuts), [arXiv 2605.29442](https://arxiv.org/abs/2605.29442).
- Section 7 is my own reasoning.
