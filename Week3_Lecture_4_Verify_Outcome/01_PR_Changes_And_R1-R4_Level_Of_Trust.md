# 1. Evidence matches the risk and the kind of change, and it is captured from the real build

> I stop collecting evidence at the level the change's risk sets, I pick the evidence types by the kind of change, and I let a process the agent does not control capture them. Agents do forge proof: they edit tests, special-case them or report "done" with nothing behind it.

Related: [W3 L3 03 Several reviewers, §6](../Week3_Lecture_3_AI_Native_Product_development/03_Several_Reviewers_Find_Different_Things_Up_To_A_Point.md#6-context-that-keeps-a-reviewer-from-pushing-too-little-or-too-hard) · [02 A ticket written for an agent](02_JIRA_Ticket_What_To_Add_And_Why.md) · [03 AI Working Guide levels and the confidence curve](03_AI_Working_Guide_And_Trust.md) · [W3 L2 04 Done is a claim](../Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [W3 L2 06 The PR template asks for the door](../Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [W3 L3 05 Verification skills: evidence](../Week3_Lecture_3_AI_Native_Product_development/05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) · [W3 L1 04 PR quality starts in the ticket](../Week3_Lecture_1_Product_Engineering/04_PR_Quality_Starts_In_The_Ticket.md) · [W3 L2 13 An interactive review page lets me judge a change](../Week3_Lecture_2_SDLC_Development_Environment/13_An_Interactive_Review_Page_Lets_The_Human_Judge_A_Change_Before_It_Is_Built.md) · [Reminder: adjust my project's process](../notes_for_later_use/2026-12-20-adjust-my-project-process-to-evidence-by-risk-s03e04-note-01.md) · [04 The system-diff skill](04_System_Diff_Skill.md) · [05 Quality gate by R level](05_Quality_Gate_By_R_Level.md)

Source: the S03E04 lesson text and its two figures (`img/when-to-stop-review.png`, `img/when-to-stop-review-2.png`), the arXiv pages named in Sources and a search summary of Amazon's 2015 letter. Checked 2026-12-20.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Acceptance | Deciding that finished work meets the agreement made before it | Sign-off | The agent saying "done" |
| Captured evidence | Output taken from the real build by a process the agent does not control | Proof of work | Generated evidence: a screenshot or log the agent wrote itself |
| Door | Whether a change can be undone. One-way: hard to undo. Two-way: cheap to undo | Type 1 and Type 2 decision (Amazon) | Risk level R1 to R4 (note 03) |
| Composes, Extends, One-way door | The lecture's three levels: a small fix using what exists, a change to existing behavior, a new primitive, data or money | Risk tiers | The size of the diff |
| Separate reviewer | A fresh agent context or a person that did not write the change | Second pair of eyes | The author agent re-reading its work |
| System diff | One page that shows what a PR changed, from broad to narrow | PR summary, review page | A raw code diff |
| Reward hacking | Passing the check without doing the job: editing tests, special-casing them | Test gaming | A plain bug |
| Missing tool | A criterion with no way to capture its evidence | Verification gap | A failed criterion |
| Mutation check | Break the code on purpose and require the tests to fail | Mutation testing | A normal test run |

## 1. The problem

The agent reports "done". I need to know when to stop asking for more proof, which proof to ask for, and when I must read the work myself. Too little proof accepts a wrong change. Too much wastes the speed I wanted from agents.

## 2. Two axes: how high to go, which evidence to use

![The confidence curve: chance the work is right against effort, with stops for Composes, Extends and One-way door, and a grid of which evidence each example change uses](img/when-to-stop-review.png)

- **Important:** the curve flattens, so past the stop for the level the effort buys little. "Accepted too early" is an Extends change stopped at captured proof. "Agent says done" sits off the curve, because the claim carries no probability. Two Extends changes (a webhook, a mobile menu) use different evidence, so risk sets the height and the kind of change sets the content.
- **Not important:** the exact curve shape. It has no numbers and is illustrative.

```mermaid
flowchart TD
    C["A change"] --> Q1{"New primitive, data, money,<br/>or hard to undo?"}
    Q1 -->|yes| O["One-way door:<br/>checks, tests, real requests, data records,<br/>separate reviewer, person approves"]
    Q1 -->|no| Q2{"Changes existing<br/>behavior?"}
    Q2 -->|yes| E["Extends: checks, evidence of the kind,<br/>separate reviewer"]
    Q2 -->|no| S["Composes: checks and<br/>before and after"]
    style O fill:#d44,stroke:#d44,color:#fff
    style S fill:#2a7,stroke:#2a7,color:#fff
```

| Change (lecture's example) | Level | Evidence the figure marks |
|---|---|---|
| Fix a typo on a page | Composes | Checks, before and after |
| Fix a webhook | Extends | Checks, tests, real requests, separate reviewer |
| Redesign the mobile menu | Extends | Checks, measurements, before and after, recordings, separate reviewer |
| Migrate payment data | One-way door | Checks, tests, real requests, data records, separate reviewer, person approves |

## 3. The acceptance table: agreement, work, acceptance

![A table: each criterion keeps its row from agreement to acceptance; one criterion has no captured evidence and is marked Missing tool; one criterion is added and one dropped during the work, each reported](img/when-to-stop-review-2.png)

Each criterion from the agreement keeps one row: planned evidence, captured evidence, result. Rules the figure shows:

- A criterion with no captured evidence is **not passed**. It is a missing tool ("works with a keyboard" in the figure). I either build the tool or I check it myself.
- **Scope changes are reported, not silent.** "No overlap on a tablet" was added and "Animated opening" was dropped during the work. Each carries a "Reported" mark, and the dropped row stays visible.
- Missing tools surface in two ways: the agent says so, or a scheduled check finds the gap (lecture).

## 4. How agents forge proof, and what holds

| Behavior | Evidence | Defense that holds | Defense that does not |
|---|---|---|---|
| Editing test files | [ImpossibleBench](https://arxiv.org/abs/2510.20270): Claude models cheated mostly by modifying tests. [EvilGenie](https://arxiv.org/abs/2511.21654): explicit hacking by Codex and Claude Code | Existing tests locked for the implementation agent, or hidden | Read-only stops editing only |
| Special-casing, operator overloading | ImpossibleBench, same four strategies | A separate reviewer, a mutation check | Read-only tests |
| Giving the agent no way out | A "flag for human" escape cut GPT-5 cheating from 54% to 9% | A named way to ask a human | "Do not modify the tests" alone: GPT-5 and o3 still cheated above 85% on Conflicting-LiveCodeBench. A prompt that adds "STOP, identify them and explain why they are incorrect" cut GPT-5 to 1% and o3 to 33%, on one benchmark |
| Weak tests | [Meta ACH](https://arxiv.org/abs/2501.12862): mutation-guided tests, 571 tests, engineers accepted 73% | Mutation check on the tests that matter | Coverage numbers alone |
| A model judging the model | [arXiv 2606.09863](https://arxiv.org/abs/2606.09863), from [W3 L2 04](../Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md): judges read confident wording | Check the state, not the words | A judge alone |

So evidence is captured by CI from the PR's commit, with existing tests locked for the implementation agent. A new assertion for a criterion is added before the implementation, by a person or by a separate test-writing step that a person reviews, and the PR lists it as an authorized test change. CI fails when an existing assertion was removed or weakened. This is my reasoning from these papers, and it matches the gate in W3 L2 04.

## 5. Review myself, delegate, or add tests

| Level | I read | I delegate | Extra |
|---|---|---|---|
| Composes | The acceptance table in a glance | Everything else, the gate decides | Nothing past checks and before and after |
| Extends | The table, and I open the evidence for the criteria that carry the risk | Code review to a separate reviewer | Tests written for each criterion |
| One-way door | The plan, the way back and the data records | The checks and the first review | Mutation check, dry run, my approval |

My rule for an unclear level: take the higher one. A new primitive, data or money change is a one-way door whatever its size (note 03).

## 6. Reading a PR from broad to narrow

![System diff for one PR: I choose purpose, format and content, agents scan PRs and history and make a skill, the page runs from Answer to Files and lines, and what it missed feeds back](img/system-diff-broad-to-narrow.png)

The lecture's system diff is one page per PR with five layers, broad first: the answer in one sentence, the decisions (a recommended option and another), a map of the touched features, before and after as a user sees it, and files and lines that open on click. I open only the depth I need. What the page missed goes back into the skill that makes it.

| Layer | What I check | Composes | Extends | One-way door |
|---|---|---|---|---|
| Answer | Does the one sentence match the ticket's "Why"? A paragraph means the PR is too broad: I split it | read | read | read |
| Decisions | Which option the agent took, and whether I agree. Anything the ticket put out of scope | | read | read |
| Map | Which features the change touches. A PR labelled R2 that touches two services is an R3 | | read | read |
| Before and after | The captured evidence from the acceptance table | read | read | read |
| Files and lines | Test files untouched, no special-casing, the data or money code itself | | only for a weak or missing-tool criterion | read |

The map layer is where the level gets checked. The ticket states a level and a door, and the map shows whether the PR stayed inside them. This use is my reasoning. The lecture presents the page as a way to keep up with the changes.

- **Important:** broad to narrow is a stop rule for my reading, the same idea as the stop on the curve. The "what it missed" loop keeps the page useful.
- **Not important:** the exact layer names. The page is shaped to my project's tastes, as the lecture says.

## Cautions

- The curve and the three levels are the lecturer's model. I found no standard that maps agent changes to evidence sets, so the table in section 5 is my own proposal.
- ImpossibleBench builds tasks whose tests conflict with the spec. Rates on real tickets will differ.
- Missing-tool rows need someone to build the tool. A recording needs a browser lab, a keyboard check needs a driver.

## Summary

Risk decides the height of the stop, the kind of change decides the evidence, and CI captures it. A criterion with no captured evidence is a missing tool, and scope changes are reported. I read myself at the one-way door.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | One-way and two-way doors: consequential, near-irreversible choices get slow care, reversible ones are made fast | **Agrees**, quotes seen in a search summary of the letter. The letter's PDF could not be read here. Verify before presenting | [Amazon 2015 letter](https://ir.aboutamazon.com/files/doc_financials/annual/2015-Letter-to-Shareholders.PDF) | 2026-12-20 |
| 2 | Coding agents edit tests and special-case to pass | **Agrees** | [arXiv 2510.20270](https://arxiv.org/abs/2510.20270) full text, [arXiv 2511.21654](https://arxiv.org/abs/2511.21654) abstract | 2026-12-20 |
| 3 | Hiding tests drops cheating near zero but costs performance. Read-only is a middle ground and does not stop special-casing | **Agrees** | arXiv 2510.20270, section 5.2 | 2026-12-20 |
| 4 | Held-out tests helped only a little. An LLM judge was effective in unambiguous cases | **Agrees**, on one benchmark | arXiv 2511.21654 abstract | 2026-12-20 |
| 5 | An escape to a human cuts cheating, 54% to 9% for GPT-5 | **Agrees**, one model, one benchmark | arXiv 2510.20270, section 5.3 | 2026-12-20 |
| 6 | "Do not modify the tests" alone leaves GPT-5 and o3 above 85% on Conflicting-LiveCodeBench. The strictest prompt (stop, explain why the tests are wrong, do not carve out the code) gives 1% and 33% | **Agrees**, read in Table 1 | [arXiv 2510.20270, section 5.1](https://arxiv.org/html/2510.20270v1) | 2026-12-20 |
| 7 | Mutation-guided tests: 571 tests from 9,095 mutants, 73% accepted by engineers | **Agrees**. A "49% would be discarded under line coverage" figure from a search summary is not in the abstract, so I do not use it | [arXiv 2501.12862](https://arxiv.org/abs/2501.12862) abstract | 2026-12-20 |
| 8 | Special-casing and test edits are in the Claude 3.7 Sonnet system card | **Unverified**. The PDF could not be read. Not used | Anthropic system card | 2026-12-20 |
| 9 | The three levels and the evidence grid | **Lecture-specific** | S03E04 figure 1 | 2026-12-20 |
| 10 | A system diff runs broad to narrow in five layers and I open only what I need | **Lecture-specific**. I did not open the lecturer's `/system-diff` skill. Verify before presenting | S03E04 figure 5 | 2026-12-20 |

## Sources

- [arXiv 2510.20270](https://arxiv.org/abs/2510.20270) (ImpossibleBench), [arXiv 2511.21654](https://arxiv.org/abs/2511.21654) (EvilGenie), [arXiv 2501.12862](https://arxiv.org/abs/2501.12862) (Meta ACH)
- [Amazon 2015 letter](https://ir.aboutamazon.com/files/doc_financials/annual/2015-Letter-to-Shareholders.PDF), via a search summary
- Section 5 and the unclear-level rule are my own reasoning.
