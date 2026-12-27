# 4. "Done" is a claim until the agent shows evidence a gate can check

> I give the agent a check it can run and read, ask for the command and its output or a screenshot, and let a gate outside the agent decide whether the PR can merge. Only the gate is a guarantee.

Related: [18 A lab](18_Lab_Interactive_Experiments_Agent-First_Approach.md) · [03 Primitive pages or an AI Work Guide](03_Primitive_Pages_Or_An_AI_Work_Guide.md) · [05 Enforcement has levels](05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) · [Week 3, L1: 04 PR quality starts in the ticket](../Week3_Lecture_1_Product_Engineering/04_PR_Quality_Starts_In_The_Ticket.md) · [Week 3, L1: 05 Change quality](../Week3_Lecture_1_Product_Engineering/05_Change_Quality_Recommendations.md) · [Week 3, L1: 06 Done means the user can](../Week3_Lecture_1_Product_Engineering/06_Done_Means_The_User_Can.md) · [Lecture 5: 02 Before the merge](../Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md) · [Week 2, L1: 16 Evals for agent changes](../Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md) · [W3L3 04 Verification skills](../Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [W3L3 05 Verification skills](../Week3_Lecture_3_AI_Native_Product_development/05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) · [W3L3 01 PR review deterministic skills](../Week3_Lecture_3_AI_Native_Product_development/01_PR_Review_Deterministic_Skills.md) · [The PR template asks for the door, and a one-way door m](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [CodeRabbit checks the description and rates the risk, a](07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md) · [The show-me skill replaces prose with the smallest visu](12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) · [An interactive review page lets me judge a change befor](13_An_Interactive_Review_Page_Lets_The_Human_Judge_A_Change_Before_It_Is_Built.md) · [CodeRabbit Explain vs GitHub image diff vs Playwright s](14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) · [Tools for showing a change](16_Show_Diff_Change_Tools.md) · [Chain, tree and graph of thoughts, self-reflection and ](19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) · [The agent verifies the job](21_Agent_Verifies_Browserbase_AgentComputer.md) · [Review the CodeRabbit checks for description, evidence ](../notes_for_later_use/2026-12-13-review-coderabbit-checks-for-description-evidence-risk-s03e02-note-07.md) · [W3 L4 01 Evidence matches the risk](../Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md) · [W3 L4 05 The quality gate by R level](../Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) · [W3 L5 10 Repeated misses become enforcement](../Week3_Lecture_5_Product_That_Learns_After_Release/10_Repeated_Misses_Become_Enforcement_And_Only_A_Required_Check_Cannot_Be_Skipped.md)

Source: the Claude Code best-practices and skills docs, the Playwright docs through Context7, the arXiv abstracts named below, and GitHub's protected-branch page. Checked 2026-12-13.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Verification | A check the agent can run that comes back pass or fail | Feedback loop, oracle | A review, which a person or another agent reads |
| Evidence | What shows the check ran: command and output, screenshot, trace | Proof of work | The agent's sentence "all tests pass" |
| False success | The agent says it is done while the real state says otherwise | Silent failure | A visible error |
| Gate | A check outside the agent that blocks the merge when it fails | Required status check | A reminder in a prompt |
| Stop hook | A script Claude Code runs when the agent tries to end its turn, and it can send the agent back to work | Completion guard | A pre-commit hook |
| Trace | A Playwright recording of one test run, with steps, screenshots and network, opened in the Trace Viewer | Run recording | A log line |
| E2E test | End-to-end test: drives the real app through a browser | UI test | A unit test |
| CI | Continuous integration: automated checks on each change | Pipeline | A code review |

## 1. The problem

The agent says "done". I need each PR to carry enough proof that it works, and I need that to be true for every PR, not only when the agent remembers. My work agent has Playwright but does nothing useful with it.

## 2. Three layers

```mermaid
flowchart LR
    A["1. The agent checks itself<br/>a command that returns pass or fail,<br/>run after the last edit"] --> B["2. Someone else checks<br/>a fresh reviewer agent,<br/>CodeRabbit, a person"]
    B --> C["3. A gate decides<br/>required checks,<br/>evidence section present"]
    C --> M["Merge"]
    style C fill:#d44,stroke:#d44,color:#fff
    style M fill:#2a7,stroke:#2a7,color:#fff
```

Layers 1 and 2 raise quality. Layer 3 is the only one that cannot be skipped.

## 3. Why the agent's word is not enough

- **False success is common.** Across 9,876 tau2-bench and 1,879 AppWorld trajectories, 45 to 48% of failures in single-control domains were false success, 3% in dual-control telecom (an independent process verifies actions), and 75.8% among self-assessing coding-agent runs on AppWorld ([arXiv 2606.09863](https://arxiv.org/abs/2606.09863)).
- **A second model as judge is weak.** No judge configuration exceeds AUROC 0.65 on tau2-bench. Judges read confident closing words instead of state changes (same paper). So a verified state beats a model's opinion.
- **Tests in a PR are not proof of quality.** Test inclusion in agent PRs grows over time and merge rates stay similar, but the study is descriptive ([arXiv 2601.03556](https://arxiv.org/abs/2601.03556)). Tests present tells me little about tests adequate.

## 4. What vendors recommend

| Source | Recommendation |
|---|---|
| [Claude Code best practices](https://code.claude.com/docs/en/best-practices.md) | Give Claude a check that comes back pass or fail: a test file, a build exit code, a linter, a diff against a fixture, a browser screenshot next to the mockup. Put the command in `CLAUDE.md`. Ask for evidence: "All tests pass" alone tells very little |
| Same page, four strengths | In the prompt, as a `/goal` a separate model checks, as a `Stop` hook the harness enforces, by someone who did not write the code (`/code-review` in a fresh subagent) |
| Same page, `/verify` | Builds and runs the app and looks at the result. Catches what tests and typechecks miss |
| [OpenAI Codex launch](https://openai.com/index/introducing-codex/) | Citations to terminal logs and test results so each step can be followed (search summary, verify before presenting) |

## 5. Playwright: what the agent can produce

From the Playwright docs (Context7, `/websites/playwright_dev`, `/microsoft/playwright`):

| Need | Setting or tool |
|---|---|
| A recording of a failed run | `trace: 'retain-on-failure'`, opened in the Trace Viewer. `'on-first-retry'` records only the retry, so it shows nothing when there are no retries and not the first failure |
| A screenshot of the failure | `screenshot: 'only-on-failure'` |
| A video | `video: 'retain-on-failure'`, with the same limit for `'on-first-retry'` |
| A visual assertion | `await expect(page).toHaveScreenshot('image.png')` |
| A plan, tests and repairs | Test Agents (version 1.56): planner writes a Markdown plan, generator writes tests, healer runs them and repairs failing ones |
| An agent that debugs a test | `npx playwright test --debug=cli` |

**Caution on the healer:** an agent that repairs failing tests can make them pass by weakening them. That is my reasoning, not a documented behavior. The gate must run the unchanged test files.

My guess at why a work agent does little with Playwright, to test at work: no command is named in AGENTS.md, no pass-or-fail contract exists, and the artifacts above are not collected or attached. I have not seen the setup.

## 6. Evidence per kind of change

My proposal, built on the sources above and note 04 of Week 3, Lecture 1.

| Change | Evidence in the PR | Produced by | Checked by |
|---|---|---|---|
| Logic | Command, exit code and output, run after the last edit | The agent | CI required check |
| UI | Before and after screenshots, the Playwright trace link | Playwright in CI | A reviewer, and a visual assertion |
| API | A contract test result, or request and response | CI | Required check |
| Refactor | The existing tests unchanged and green | CI | Required check, test files not edited |
| Docs | Link check output | A script | CI |
| Migration | Dry-run output and the way back | The agent | R3 approver |

## 7. What makes it a guarantee

GitHub branch protection offers "Require status checks before merging", "Require deployments to succeed before merging" and "Do not allow bypassing the above settings" ([protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)). My proposal: one CI job fails the PR when the evidence section is missing, and the browser tests run in CI, not only on the agent's machine. A prompt, a skill or an AGENTS.md line only guides.

## Cautions

- The false-success studies use benchmarks, not PRs. The direction fits, the numbers do not transfer.
- A required check is only as good as its test. A weak test passes a wrong change.
- Screenshots can be stale or from the wrong build. The CI job should create them from the PR's commit.

## Open questions

- Which of my three guesses is true at work: no command, no pass-or-fail contract, or no artifacts?
- Should the AI Working Guide template get an "evidence required" column per risk level?
- What does one passing browser test cost in CI time at work?

## Summary

The agent's "done" is a claim. I turn it into an observation with a pass-or-fail check, evidence it must show, and a CI gate it cannot skip.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Give the agent a pass-or-fail check and ask for evidence | **Agrees** | [Claude Code best practices](https://code.claude.com/docs/en/best-practices.md) | 2026-12-13 |
| 2 | A `Stop` hook is enforced by the harness | **Agrees**, with a block limit the docs name | same page | 2026-12-13 |
| 3 | Agents often assert completion when the state says otherwise | **Agrees**. Rates 45 to 48%, 3% and 75.8% as in section 3. A search summary gave 13 to 89%, which the abstract does not say | [arXiv 2606.09863](https://arxiv.org/abs/2606.09863) | 2026-12-13 |
| 4 | LLM judges are poor monitors of false success | **Agrees**, on two benchmarks | same paper | 2026-12-13 |
| 5 | Agent PRs include tests more over time, merge rates similar | **Agrees**. The abstract does not give percentages. The limitation on test quality is from a search summary | [arXiv 2601.03556](https://arxiv.org/abs/2601.03556) | 2026-12-13 |
| 6 | Trace, screenshot, video and `toHaveScreenshot` options | **Agrees** | Playwright docs via Context7 | 2026-12-13 |
| 7 | Test Agents (planner, generator, healer) since 1.56 | **Agrees** | Playwright release notes via Context7 | 2026-12-13 |
| 8 | Codex cites terminal logs and test results | **Unverified**. Search summary. Verify before presenting | [OpenAI](https://openai.com/index/introducing-codex/) | 2026-12-13 |
| 9 | Branch protection can require status checks | **Agrees**. Setting names read on the page, behavior from the setting name | [GitHub docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) | 2026-12-13 |
| 10 | Blog audits of "tests pass" claims, with 35% false | **Unverified**, one developer's sample. Not used | search summary | 2026-12-13 |

## Sources

- [Claude Code best practices](https://code.claude.com/docs/en/best-practices.md), read in part
- [arXiv 2606.09863](https://arxiv.org/abs/2606.09863) and [arXiv 2601.03556](https://arxiv.org/abs/2601.03556), abstracts read
- Playwright docs through Context7: `/websites/playwright_dev` and `/microsoft/playwright`
- [GitHub protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches), setting names read
- Sections 5 (caution and guess), 6 and 7 are my own reasoning.
