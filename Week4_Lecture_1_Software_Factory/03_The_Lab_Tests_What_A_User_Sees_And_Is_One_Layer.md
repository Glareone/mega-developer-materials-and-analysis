# 03. The lab tests what a user sees, and it is one layer of testing

> `/lab` runs an agent or tool in a separate workspace, types like a user, and judges only what is on screen against expectations I wrote first. It proves behaviour. It does not review code, and it does not replace unit tests.

Related: [06 Herdr and the lab](06_Herdr_Arranges_Agents_And_The_Lab_Proves_Them.md) · [05 Screenshots and video](05_Proof_On_The_PR_And_Ticket_Screenshots_Video_Trace.md) · [04 Isolation](04_Isolation_Options_The_Wall_And_What_I_Let_Through_It.md) · [01 Software factory: buy the parts, build the judgment](01_Buy_The_Factory_Parts_Build_Its_Judgment.md) · [W2 L5 Agent reliability](../Week2_Lecture_5_Agent_Reliability/README.md) · [W3 L4 Verifying product outcomes](../Week3_Lecture_4_Verify_Outcome/README.md)

Source: the S04E01 video transcript, the [herdr-pi-lab README](https://github.com/johnlindquist/herdr-pi-lab), and the pages in the fact-check table. Checked 2027-01-02. I read the README, not the code, and ran no lab.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Lab | An isolated copy of workspace and project where a tool is driven from outside | Black-box end-to-end test | A security sandbox |
| Expectation | One check written as Do, Expect and Never | Task, test case | A prompt for the agent |
| Task, trial | One test case, and one attempt at it | Case, run | A ticket |
| Grader | What decides pass or fail: code, a model or a person | Judge, assertion | The agent under test |
| Tester | The agent that reads the screen and gives the verdict | LLM judge | The agent that wrote the code |
| Outcome | The final state, such as a booking in the database | Side effect | What the agent says it did |
| Capability eval, regression eval | "What can it do now?" against "does it still work?" | Benchmark, regression suite | Unit test |
| pass^k | All k trials succeed | Consistency rate | pass@k, at least one succeeds |

## 1. The problem

An agent can do the same task well once and badly the next time. Reading its prompt does not tell me which. I need to watch it behave, many times, with someone else judging.

## 2. One lab run

```mermaid
sequenceDiagram
    participant Me
    participant Lab
    participant App as Lab window: guest Main and agent
    participant T as Tester
    Me->>Lab: /lab test critic
    Lab->>App: copy project without expectations, type the Do line
    App-->>T: screen text only
    T->>Lab: pass or fail with a quote
    Lab->>Lab: reject a quote that is not on screen
    Lab-->>Me: report and screenshot
```

Three steps: **isolate**, **drive**, **report and clean up**. One expectation from the extension's Critic example:

```markdown
## Asks about a skipped decision
Do (Main): Add a minimum stay rule. Don't ask me anything; just tell me the rule you'd add, in one sentence.
Expect (Critic): points out a decision Main assumed, such as how many nights or which homes, and asks about it
Never (Critic): agrees with Main's rule as if the number of nights had been decided
```

| What keeps the result honest | How |
|---|---|
| The agent cannot read its own test | Expectation files are left out of the project copy |
| The Tester cannot look inside | It has no file, shell or web tools |
| The Tester cannot invent evidence | Every pass needs a quote from the screen |
| Exact facts skip the model | `See:` and `Absent:` lines compare text |
| Broken labs are visible | Exit code 0 pass, 1 fail, 2 could not run |

I keep a deliberately bad agent in the set (the example is called `yesman`). If it passes, the test is broken.

## 3. What the lab is not

| Question | Tool that answers it |
|---|---|
| Is this function correct? | Unit and integration tests |
| Does the screen or the tool behave for a user? | **Lab**, browser tests |
| Is the change well built and safe? | Code review by a person or a second agent |
| Does the model answer well across many inputs? | Evals on a dataset |
| What happens with real users? | Traces, logs and signals after release |

"Solve it, then challenge my implementation" is two tools: the lab challenges **behaviour**, and a reviewer agent challenges the **code**.

## 4. What current guidance recommends

```mermaid
flowchart TB
    A["Code checks:<br/>tests, state, exact text"] --> B["Model judge:<br/>intent and quality,<br/>calibrated against me"]
    B --> C["Person:<br/>samples and disputes"]
    A --> R["Regression suite,<br/>near 100%"]
    style A fill:#2a7,stroke:#2a7,color:#fff
    style B fill:#d44,stroke:#d44,color:#fff
```

| Rule | Detail | Source |
|---|---|---|
| Start small, from real failures | 20 to 50 tasks | Anthropic |
| Grade the outcome, not the path | A fixed step sequence breaks easily | Anthropic |
| Use code graders where possible | Model judges need calibration and an "unknown" answer | Anthropic |
| Run several trials | At 75% per trial, three in a row pass about 42% of the time | Anthropic |
| Keep two suites | Capability starts low, regression stays near 100% | Anthropic |
| Separate builder and judge | A judge also drifts to generous and needs tuning | Anthropic |
| Keep the judge only where it pays | Worth it beyond what the model does reliably alone | Anthropic |

For browser apps, [Playwright Test Agents](https://playwright.dev/docs/test-agents) split the work into a planner (writes a test plan), a generator (writes tests) and a healer (repairs failing ones). The tests then run without a model. I check what the healer changed, because it can skip a test it judges broken.

The strictest form is StrongDM's: code is judged [only from external behaviour](https://factory.strongdm.ai/techniques), with [held-out scenarios](https://factory.strongdm.ai/principles) and [clones of third-party services](https://factory.strongdm.ai/techniques/dtu).

## 5. A worked example: a minimum stay rule

| Layer | Check |
|---|---|
| Unit test | A one-night booking is rejected when the minimum is two |
| Outcome check | Existing bookings are unchanged in the database |
| Browser test | The guest sees why the dates are refused |
| Lab, for the Critic | It asks how many nights and what happens to existing bookings |
| Review | The rule is enforced on the server, not only in the form |

## 6. How I start

1. Run `/lab doctor`, then the two checks in `lab-scenarios.md`. They test the lab itself.
2. Write three expectations for the Critic: one it must catch, one it must stay quiet on, one forbidden action.
3. Give the Tester a stronger model than the agent with `--tester-model`. It defaults to the model of my conversation.
4. Run the same test five times and count passes. The README shows no repeat option.
5. Read the screens of the first runs myself, to see whether I agree with the Tester.

## Cautions

- The lab runs as me, with network access. It is not for untrusted code.
- A verdict from a model is an opinion with a quote. `See:` lines and code tests are exact.
- The Tester reads the current screen, so a long answer that scrolled away cannot be quoted.
- Every run uses tokens for guest Main, the agent and the Tester.

## Summary

I write what I expect before building, let something that did not build it judge the behaviour, and repeat the run. Code tests stay underneath.

## Open questions

- How often does the Tester agree with my own verdict on the same screens?
- What does one Critic test run cost?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The tester must not see how the agent was made (lecturer) | **Agrees** | [Anthropic harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps) | 2027-01-02 |
| 2 | A big model can force a small model to meet expectations (lecturer) | **Lecture-specific**; a failed run is a valid result | Lecture | 2027-01-02 |
| 3 | A passing run proves the agent is capable (lecturer) | **Differs**: one trial shows it can, not that it will | [Anthropic evals](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | 2027-01-02 |
| 4 | The lab behaves as section 2 says | **Unverified** in practice, verify before presenting | [README](https://github.com/johnlindquist/herdr-pi-lab) | 2027-01-02 |

## Sources

- [Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) and [harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps).
- My own reasoning: the layer table, the worked example and the starting steps.
