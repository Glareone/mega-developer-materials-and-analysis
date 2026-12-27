# 03. Several reviewers find different things, up to a point

> Reviewers overlap only partly, so a second one adds coverage, and a security scanner or a deterministic check covers ground a general reviewer misses. A third reviewer added little in the one study that tested it. Mature teams run specialist reviewers under a coordinator that removes duplicates and false positives, tier the depth by risk, and keep a human as the approver.

Related: [W3 L4 01 PR changes and R1-R4 level of trust](../Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md) · [Lecture 5: 11 Reviewer agent and revision loop](../Lecture_5_Workflows_not_tool_sets/11_Reviewer_Agent_And_Revision_Loop.md) · [01 Deterministic skills](01_PR_Review_Deterministic_Skills.md) · [W3L2 07 CodeRabbit checks](../Week3_Lecture_2_SDLC_Development_Environment/07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md) · [W3L2 20 Arena, swarm and LangGraph](../Week3_Lecture_2_SDLC_Development_Environment/20_Arena_Swarm_ToT_GoT_And_LangGraph.md) · [Lecture 5, 02 Merge review, second pair of eyes](../Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md) · [W3 L5 06 Agents over-build](../Week3_Lecture_5_Product_That_Learns_After_Release/06_Agents_Over_Build_So_I_Give_Context_First_And_Check_Size_Against_The_Ask.md)

Source: the S03E03 transcript, the part on AI reviewers. Five arXiv papers (the cross-model paper in full text, the rest abstracts), vendor pages from Anthropic, OpenAI, Cloudflare, Microsoft, Cursor and Devin, and the Martian benchmark README, all read 2026-12-14. I ran nothing.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Reviewer | An agent or tool that comments on a pull request (PR) | Review bot | The implementer |
| Recall | The share of real bugs a reviewer finds | Coverage | Precision |
| Precision | The share of a reviewer's findings that are real | Signal | Recall |
| Union | The bugs found by at least one of several reviewers | Combined coverage | Agreement |
| Jaccard overlap | Bugs found by both divided by bugs found by either | Overlap | Accuracy |
| Coordinator | An agent that merges the reviewers' findings, removes duplicates and ranks them | Aggregator | A reviewer |
| SAST | Static application security testing: code that scans source for known vulnerability patterns | Static analyzer | An AI reviewer |

## 1. The problem

The speaker runs three AI reviewers and sees that each catches something different. Is that general, which combinations pay back, what does an extra reviewer cost, and what do mature teams do?

## 2. What the speaker says

He uses Cursor Bugbot, CodeRabbit and Devin, all free for him to try, and has not tuned any. Devin is "particularly really good at finding security problems"; if he had to keep one it would be Bugbot, which finds what he looks for more often. He adds that a fourth reviewer would probably find more, that the reviewer must not be the implementer, and that deterministic checks matter because AI reviewers cost money.

```mermaid
flowchart TD
    PR["Pull request by the implementer agent"] --> R1["Reviewer 1: general bugs"]
    PR --> R2["Reviewer 2: security"]
    PR --> D["Deterministic checks:<br/>tests, lint, types, static analysis"]
    R1 --> C["Coordinator: dedupe, verify, rank"]
    R2 --> C
    C --> M["Merge by risk policy, human approves high risk"]
    D --> M
    style D fill:#2a7,stroke:#2a7,color:#fff
    style C fill:#d44,stroke:#d44,color:#fff
```

## 3. What the studies say

| Study | Result | What it means |
|---|---|---|
| [Cross-model review](https://arxiv.org/abs/2610.01471): 30 artifacts, 150 planted errors | Two models find partly different errors (Jaccard 41.2%). One same-model plus one cross-model review found 56.7%, two same-model reviews 42.7%, but not significantly more than two top-tier cross-model reviews. A third model reached 58.0%, 1.3 points over two (appendix G.1) | A second reviewer helps, a third added little here. Model difference and capability are not separated |
| Same paper, overlap | Two sessions of the same model share 52 to 62% of findings, two different models 37 to 46%. Different prompt perspectives also give partly different findings | Even a rerun of one reviewer misses things. Cheap diversity comes from prompts |
| [Snyk VulnBench 2.0](https://arxiv.org/abs/2610.38617): 108 vulnerabilities | Snyk Code found 89, Claude Code 85. They disagree on 28, and together reach 101 | A static analyzer and an AI reviewer complement each other |
| [CRBugBench](https://arxiv.org/abs/2610.13668): 1,000 tasks | The best agent catches 71.9% of bugs in its top 5 comments. It does worse on complex and non-local bugs | One reviewer still misses bugs, mostly on big changes |
| [When a single agent is enough](https://arxiv.org/abs/2611.23283) | Single-agent review is comparable to multi-agent and sometimes better | More agents are not always better |
| [Bigger isn't better](https://arxiv.org/abs/2606.15689): 5 models, 150 samples | Haiku 4.5 beat Sonnet 4.6 on F1 at 3.2 times lower cost. F1 is 0.847 on synthetic bugs and 0.066 on real PRs | Test small reviewers. Measure on real PRs |

## 4. What the tools and teams say

| Who | What they do | Source |
|---|---|---|
| Anthropic | Code Review dispatches a team of agents on a PR: they look for bugs in parallel, verify bugs to filter false positives, and rank by severity. Runs on nearly every internal PR. Substantive comments rose from 16% to 54% of PRs. It does not approve | [Anthropic](https://claude.com/blog/code-review) |
| OpenAI | Every internal PR is reviewed automatically, and engineers run `/review` before pushing. Precision matters more than recall for usability, and the reviewer gets repo-wide tools and execution | [OpenAI](https://openai.com/safety-alignment/scaling-code-verification/) |
| Cloudflare | Up to seven specialist reviewers (security, performance, code quality, documentation, release, compliance) under a coordinator that dedupes, judges severity and posts one comment. The strongest models go to the coordinator, cheaper ones to sub-reviewers. Depth follows risk tiers, a "break glass" comment forces approval, and it can block a serious merge | [Cloudflare](https://blog.cloudflare.com/ai-code-review) |
| Microsoft | An AI reviewer joins as one reviewer on over 90% of PRs, about 600,000 a month, so humans focus on higher-level concerns | [Microsoft](https://devblogs.microsoft.com/engineering-at-microsoft/enhancing-code-quality-at-scale-with-ai-powered-code-reviews/) |
| Cursor Bugbot | Earlier: eight parallel passes with a different diff order, majority voting, a validator model. Now powered by Cursor's Composer 2.5. A separate Security Review agent runs next to it | [Building Bugbot](https://cursor.com/blog/building-bugbot), [June 2026 changelog](https://cursor.com/changelog/bugbot-updates-june-2026) |
| Devin Review | A security scan with Critical and Warning severities and a CWE per finding, steered by a `REVIEW.md` | [Devin docs](https://docs.devin.ai/work-with-devin/devin-review.md) |

Patterns across them: every PR is reviewed; specialists plus a coordinator; findings are verified before they reach the author; model strength follows the role; depth follows risk; a human stays the approver; precision comes before recall.

## 5. How I would combine them

| Layer | Job |
|---|---|
| Deterministic checks | Tests, lint, types, static analysis. Same result every run, cheapest |
| One general AI reviewer | Logic bugs and consistency |
| One security reviewer | Vulnerabilities, with a CWE |
| A reviewer that is not the implementer | Fresh context, ideally another model or prompt perspective |

My proposal: start with deterministic checks and one AI reviewer, add a second only after I see what the first misses, and add a third only if I can measure what it adds. This repo has one AI reviewer, CodeRabbit. Its PR 24 findings were mostly consistency and rule violations (see the CHANGELOG entry on the CodeRabbit review of PR 24) in notes, not security, which fits a general reviewer.

## 6. Context that keeps a reviewer from pushing too little or too hard

Separate agents review, so one agent's change can be overridden by another. The S03E04 answer is one context for every review step: principles say what matters, sources show who owns what, and boundaries say when to stop.

![A review timeline in two rounds. Four lanes: author agent, reviewers, other agents, person. Each reviewer finding carries a tag: principle, source or boundary](<../Week3_Lecture_4_Verify_Outcome/img/review-flow-principles-sources-boundaries.png>)

| Event in the flow | Context | What it prevents |
|---|---|---|
| Security: "input not checked", the author fixes it | Principle: users and data first | A serious finding ranked below style |
| Code: a rename is left as a note | Source: another agent edits that file | Two agents overwriting each other. The owner decides |
| Data: "migration is one-way" | Boundary: one-way door | An agent merging what cannot be undone. A person approves |
| Style: small findings dropped, open defects handed over | Boundary: last round | A review that never ends and grows the change |

When the reviewer and the author disagree, I settle it in this order:

```mermaid
flowchart TD
    F["Reviewer and author disagree"] --> D{"One-way door?"}
    D -->|yes| H["A person decides"]
    D -->|no| B{"Confirmed defect<br/>or regression?"}
    B -->|yes| FX["Fix, or defer with an issue"]
    B -->|no| I{"Does the finding tie<br/>to the ticket's intent?"}
    I -->|no| PB["Push back in one line"]
    I -->|yes| P{"Does a principle rank it high?<br/>users and data first"}
    P -->|no| L{"Last round?"}
    L -->|yes| DR["Drop style nits.<br/>Open defects go to a person<br/>or a stronger model"]
    L -->|no| FX
    P -->|yes| O{"Does another agent<br/>own that file?"}
    O -->|yes| NT["Leave a note for the owner"]
    O -->|no| FX
    style H fill:#d44,stroke:#d44,color:#fff
```

- **Important:** a one-way door goes to a person whoever owns the file, and a confirmed defect is never pushed back. The same three kinds of context sit behind every tag, so a reviewer pushes as hard as the principle says and stops where a boundary says.
- **Not important:** the example findings and the two-round count.
- **My review-loop skill** has the round cap and the rule to push back on nits. It has no rule for a file another agent edits and none for a one-way door going to a person. Those two are what I would add ([Lecture 5: 11](../Lecture_5_Workflows_not_tool_sets/11_Reviewer_Agent_And_Revision_Loop.md)).

## Cautions

- Vendor numbers are their own. Cursor reports that over 79% of Bugbot's findings are resolved at merge, judged by its own method.
- The Martian benchmark is open and third-party, and it lists Devin, Bugbot and CodeRabbit. Its leaderboard moves daily, and I could not read it. I use no figure. The third-reviewer result is one study on planted errors in documents and code, not on real PRs.
- Union recall never falls when I add a second reviewer, and it rises only if that reviewer finds at least one real bug the first missed. I count false positives too.

## Summary

Different reviewers find partly different things, a static analyzer and an AI reviewer more so, and a rerun of one reviewer also differs. A third reviewer added little in the one study. Mature teams use specialists under a coordinator, verify findings, scale depth by risk, and keep humans as approvers. I start with deterministic checks and one AI reviewer. One context of principles, sources and boundaries keeps a reviewer from pushing too hard or too little (section 6).

## Open questions

- What would a second reviewer have found on my last five PRs that CodeRabbit missed?
- Is a security reviewer worth it on a repo with no code?
- Is a different prompt perspective enough, instead of another tool?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Different reviewers catch different things | **Agrees** | [arXiv 2610.01471](https://arxiv.org/abs/2610.01471), [arXiv 2610.38617](https://arxiv.org/abs/2610.38617) | 2026-12-14 |
| 2 | Adding reviewers keeps adding value | **Differs** past two in one study: the third model added 1.3 points. One sample of planted errors | [arXiv 2610.01471, appendix G.1](https://arxiv.org/html/2610.01471v2) | 2026-12-14 |
| 3 | Devin finds security problems well | **Lecture-specific (opinion)**. Devin documents a security scan. The Martian benchmark includes Devin, but I did not read its per-category results. Verify before presenting | [Devin docs](https://docs.devin.ai/work-with-devin/devin-review.md), [Martian README](https://github.com/withmartian/code-review-benchmark) | 2026-12-14 |
| 4 | Bugbot finds the most of what he looks for | **Lecture-specific (opinion)**. Cursor reports its own resolution rate | [Cursor changelog](https://cursor.com/changelog/05-11-26) | 2026-12-14 |
| 5 | The reviewer must differ from the implementer | **Agrees** in practice. The cross-model study did not show a significant gain from a different model | [arXiv 2610.01471](https://arxiv.org/abs/2610.01471) | 2026-12-14 |
| 6 | Deterministic checks matter because AI review costs money | **Agrees**. The static analyzer and AI cover different vulnerabilities | [arXiv 2610.38617](https://arxiv.org/abs/2610.38617) | 2026-12-14 |
| 7 | Mature teams run specialist reviewers, verify findings and tier depth | **Agrees** for Anthropic, OpenAI and Cloudflare, from their own posts | the pages in section 4 | 2026-12-14 |
| 8 | Microsoft's AI reviewer covers over 90% of PRs | **Agrees**, by Microsoft's own report | [Microsoft](https://devblogs.microsoft.com/engineering-at-microsoft/enhancing-code-quality-at-scale-with-ai-powered-code-reviews/) | 2026-12-14 |
| 9 | One context of principles, sources and boundaries guides each review step | **Lecture-specific** | S03E04 review-flow figure | 2026-12-20 |
| 10 | The feasibility matrix from S03E01 is a source of boundaries | **Unverified**. No such matrix in my S03E01 notes. Verify before presenting | S03E04 lesson text | 2026-12-20 |
| 11 | My review-loop skill caps rounds and pushes back on nits | **Agrees**, read in the skill file | [`SKILL.md`](../.claude/skills/review-loop/SKILL.md) | 2026-12-20 |

## Sources

- arXiv [2610.01471](https://arxiv.org/html/2610.01471v2), [2610.38617](https://arxiv.org/abs/2610.38617), [2610.13668](https://arxiv.org/abs/2610.13668), [2611.23283](https://arxiv.org/abs/2611.23283), [2606.15689](https://arxiv.org/abs/2606.15689)
- [Anthropic Code Review](https://claude.com/blog/code-review), [OpenAI](https://openai.com/safety-alignment/scaling-code-verification/), [Cloudflare](https://blog.cloudflare.com/ai-code-review), [Microsoft](https://devblogs.microsoft.com/engineering-at-microsoft/enhancing-code-quality-at-scale-with-ai-powered-code-reviews/), [Cursor](https://cursor.com/blog/building-bugbot), [Devin](https://docs.devin.ai/work-with-devin/devin-review.md), [Martian benchmark](https://github.com/withmartian/code-review-benchmark), the S03E03 transcript
- The patterns in section 4 and the combination in section 5 are my own reasoning.
