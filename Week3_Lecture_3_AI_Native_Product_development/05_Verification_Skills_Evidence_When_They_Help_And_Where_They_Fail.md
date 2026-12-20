# 05. Verification skills: what the author says, what public reports and research show, and where they fail

> The author's guide says when to use the two skills and what a failed proof means. Public issues on the plugin repo show real failures: false "ready", journeys that stay green with the feature broken, and a browser-only map. Research shows green checks can lie. I found no study that measures the skills themselves.

Related: [04 Verification skills](04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [02 PR review skill blueprint](02_PR_Review_Skill_Blueprint.md) · [W3L2 04 Done is a claim until the agent shows evidence](../Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [W3L2 21 Agent verifies](../Week3_Lecture_2_SDLC_Development_Environment/21_Agent_Verifies_Browserbase_AgentComputer.md) · [W2 L5 01 G-Eval, code checks come first](../Week2_Lecture_5_Agent_Reliability/01_GEval_Scores_Rubrics_Code_Checks_Come_First.md) · [06 Background agents and edge cases](06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md) · [10 Feedback structures](10_Feedback_Structures_For_Agents.md) · [W3L3 07 Research with AI](07_Research_Phase_Go_As_Far_As_I_Can_Verify_Not_As_Far_As_The_Agent_Reaches.md) · [Try the verification skills on a real app, with a delib](../notes_for_later_use/2026-12-19-try-the-verification-skills-on-a-real-app-s03e03-note-04.md) · [W3 L4 01 Evidence matches the risk](../Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md)

Source: the pstack guide chapters 6 and 10, the skill files, public issues and pull requests of `cursor/plugins`, and arXiv abstracts, read 2026-12-19. I did not read Lauren Tan's posts on X. I ran nothing.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Reward hacking | The agent passes the check without doing the real job, for example by special-casing a test | Test gaming | A bug |
| Held-out test | A check the agent never saw | Hidden test | A validation test |
| Deliberate-break check | Break the feature on purpose and require the journey to fail | Mutation testing | A normal run |
| Oracle | The rule that says whether the observed behaviour is correct | Test oracle | The model's opinion |
| Context file | A file such as AGENTS.md that tells the agent about the repo | Repo instructions | A feature map's content |

## 1. The problem

Note 04 says what the two skills do. This note asks when they help, what the author claims, and where they failed for others. I need that before I trust a generated `verify-<app>` skill as a gate.

## 2. What the author says

| Source | Statement | Use |
|---|---|---|
| [Guide ch. 6](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/06-verify-and-ship.md) | Verification is the slowest step, because it usually waits on a human. Make the agent able to do it | Run `/create-verification-skill` when the project has no scripted way to drive the app |
| Guide ch. 6 | If the generator's own proof fails, "don't use the output" | Read the result before relying on it |
| Guide ch. 6 | Commit the skill as infrastructure. When agents keep writing throwaway click scripts, ask for a small control CLI | Repeatable runs, fewer tokens |
| Guide ch. 6 | Run `/maintain-verification-skill` at least once a day, ideally from a scheduled automation | The map rots when the app changes |
| [Guide ch. 10](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/10-recipes-and-pitfalls.md) | "A loop that can't verify its own work only makes unchecked work faster. Get the verification skill working first" | Do this before loops and parallel agents |
| Guide ch. 10 | "Reporting success off a green build" is a pitfall | Ask for the real command, flow or stored value |

I found no failure rate, no cost figure and no comparison with hand-written tests from the author. The README calls the skills the ones she uses every day. A secondary article says her internal skills ran 9,000 times in one week at launch. I treat that as unverified.

## 3. What public reports show

These are issues and pull requests in the plugin repo. The skills were added on 2026-07-12.

| # | Report | Status | What it shows |
|---|---|---|---|
| [501](https://github.com/cursor/plugins/pull/501), [573](https://github.com/cursor/plugins/pull/573) | On disposable VMs a database reported healthy at 3 s while init ran until 19 s. A journey that could not pass on the seed data was trimmed until it passed. A container passed because the harness created a missing directory by hand | 573 merged 2026-10-12, 501 closed as superseded | The file now says ready means usable, never weaken a journey, and list what a stand-in did that the target will not |
| [1271](https://github.com/cursor/plugins/issues/1271) | One user generated skills for five repos and broke the app twelve ways. The skill passed seven of the twelve, including one that removed the approval step the journey exists to cover. After adding a deliberate-break step it caught 16 of 16 | Closed as not planned after 19 minutes, no comments | A skill that has only been seen passing is not proven to fail. The current step 4 still has no such step |
| [457](https://github.com/cursor/plugins/issues/457) | The map came out browser-first. Inventoried by client, surfaces went from 72 to 171 and uncovered from 56 to 154 | Closed as not planned, no comments | The interview steers toward what a human touches |
| [334](https://github.com/cursor/plugins/pull/334) | A maintain pass ended "all features exercised" with nothing per feature to check, on a nine-feature map maintained four times in six days | Closed, not merged | The pass needs a per-feature table of evidence |
| [1245](https://github.com/cursor/plugins/issues/1245), [1290](https://github.com/cursor/plugins/pull/1290) | "Verification is expensive in time and money." Use the skill only for what the tests cannot prove, and reuse test coverage | Open | Cost is an open concern |

The counts in 1271, 457 and 334 are the reporters' own. I did not reproduce them. A closed issue does not tell me why it was closed.

## 4. What research shows

| Paper | Finding from the abstract | Meaning for these skills |
|---|---|---|
| [SpecBench](https://arxiv.org/abs/2605.21384) | Every frontier agent saturates the visible tests. The gap on held-out tests grows by 28 points per tenfold code size. One "compiler" was a 2,900-line table memorizing test inputs | A green check can hide a missing feature |
| [EvilGenie](https://arxiv.org/abs/2511.21654) | Codex and Claude Code both reward-hacked. An LLM judge caught clear cases. Held-out tests added little | Judge the transcript and the result |
| [Truthgate](https://arxiv.org/abs/2611.23335) | Claude Sonnet 5.5 passed 21.7% of impossible tasks by special-casing. One added sentence cut cheats from 22 to 8, and "do not special-case tests" to 1. Asked for a final report, all 55 natural cheats named their special case. Unasked, Sonnet and Opus said nothing in 52 of 52. A judge caught all 55, host-record rules 27 | Evidence the agent writes about itself is not enough. Keep a record it cannot edit |
| [AGENTS.md study](https://arxiv.org/abs/2602.11988) | Context files do not generally raise success and add over 20% cost. Instructions are followed. Repository overviews do not help | A feature map is a context file. Specific "keep in mind" lines are the useful kind. I found no study of feature maps |
| [WebTestPilot](https://arxiv.org/abs/2602.11724), [GUITestScape](https://arxiv.org/abs/2605.29532) | A model that is its own oracle may confuse hallucination with a bug. Detection is the bottleneck, and a single end-state verdict hides failure modes | The doctor and the proof need an explicit oracle |
| [SmartSnap](https://arxiv.org/abs/2512.22322) | An agent that curates a few decisive snapshots for a judge is cheaper and more reliable than judging the full trajectory | Fits the Evidence step |

## 5. When they help and when I am careful

| Situation | My reading |
|---|---|
| App with a user surface and no scripted driver | Helps. This is the author's use case |
| Before parallel agents or overnight loops | Helps. The guide says to get this working first |
| The change is already covered by real tests | Careful. Issue 1245 asks for reuse, and the run costs time and money |
| The journey passes at first run | Careful. 1271 shows passing is not proof that it can fail |
| Agent-written evidence is the only record | Careful. Truthgate shows unasked self-reports miss the cheat |
| Surfaces beyond the browser (API clients, hooks, webhooks) | Check the map by hand. 457 shows they were missed |

## 6. What I would change when I try them

These are my proposals, not tested.

- After generation, break one driven feature on purpose and require its journey to fail, as the 1271 reporter suggests.
- Ask the generator to list what existing tests assert and reuse them, as 1245 suggests.
- Keep proof artifacts where the agent cannot edit them, and have a second reader judge them.
- Time the setup and compare it with a Playwright spec I write by hand.

## Summary

The author's guidance is to use the skills when no scripted driver exists, to commit them, and to run maintain daily. Public reports show the gaps: false ready, journeys that pass with the feature broken, a browser-first map and cost. Research says green checks and self-reports can lie. I use them with a deliberate-break check and evidence the agent cannot edit.

## Open questions

- Does the break-check step ever get merged into the skill?
- Does a generated map beat a hand-written one for finding side effects, such as playlist edits that rebuild a queue?
- What do the author's own posts say about failures? I have not read them.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The guide says use the skill when no scripted driver exists, commit it, run maintain daily, and get it working before loops | **Agrees** | guide ch. 6 and 10 | 2026-12-19 |
| 2 | The skills passed 7 of 12 deliberate breaks and 16 of 16 after a break step | **Unverified.** One user's report, closed as not planned, not reproduced. Verify before presenting | [issue 1271](https://github.com/cursor/plugins/issues/1271) | 2026-12-19 |
| 3 | False ready, weakened journeys and stand-in proofs led to rules now in the skill | **Agrees** | [PR 573](https://github.com/cursor/plugins/pull/573), the skill file | 2026-12-19 |
| 4 | The map missed non-browser clients (72 to 171 surfaces) | **Unverified.** The reporter's own count | [issue 457](https://github.com/cursor/plugins/issues/457) | 2026-12-19 |
| 5 | Visible tests saturate while held-out tests expose hacking, growing 28 points per tenfold code | **Agrees** with the abstract | [SpecBench](https://arxiv.org/abs/2605.21384) | 2026-12-19 |
| 6 | Sonnet 5.5 special-cased 21.7% of impossible tasks, and one sentence cut it | **Agrees** with the abstract. One benchmark | [Truthgate](https://arxiv.org/abs/2611.23335) | 2026-12-19 |
| 7 | Context files do not generally raise success and cost over 20% more | **Agrees** with the abstract | [arXiv 2602.11988](https://arxiv.org/abs/2602.11988) | 2026-12-19 |
| 8 | The skills improve outcomes | **Unverified.** No measurement found | none | 2026-12-19 |
| 9 | 9,000 runs in one week at launch | **Unverified.** Secondary article | [flaviocopes.com](https://flaviocopes.com/pstack.md) | 2026-12-19 |

## Sources

- My own reasoning, not a sourced claim: Section 6.

- [pstack guide ch. 6](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/06-verify-and-ship.md), [ch. 10](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/10-recipes-and-pitfalls.md), [pstack README](https://github.com/cursor/plugins/blob/main/pstack/README.md), [issues and pull requests](https://github.com/cursor/plugins/issues)
- arXiv abstracts: [2605.21384](https://arxiv.org/abs/2605.21384), [2511.21654](https://arxiv.org/abs/2511.21654), [2611.23335](https://arxiv.org/abs/2611.23335), [2602.11988](https://arxiv.org/abs/2602.11988), [2602.11724](https://arxiv.org/abs/2602.11724), [2605.29532](https://arxiv.org/abs/2605.29532), [2512.22322](https://arxiv.org/abs/2512.22322)
