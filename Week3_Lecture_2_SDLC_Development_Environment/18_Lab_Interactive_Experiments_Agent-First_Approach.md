# 18. A lab gives me and the agent a seconds-long loop with scenarios, checks and artifacts

> A lab is a small place, a single HTML file, an app or a module, where I run a scenario, see the result, and leave records the coding agent can read. It shortens the loop because nothing is rebuilt or set up by hand. It is the one form in this lecture where I experience the behaviour, not a picture of it.

Related: [21 Agent verifies, Browserbase, Agent Computer](21_Agent_Verifies_Browserbase_AgentComputer.md) · [14 Five tools compared](14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) · [04 Done is a claim](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [13 Interactive review page](13_An_Interactive_Review_Page_Lets_The_Human_Judge_A_Change_Before_It_Is_Built.md) · [03 Primitive pages or an AI Work Guide](03_Primitive_Pages_Or_An_AI_Work_Guide.md) · [W2 L5 17 An eval](../Week2_Lecture_5_Agent_Reliability/17_An_Eval_Is_Target_Dataset_Cases_Scorer_And_Result_And_A_Good_One_Measures_A_Whole_Category_So_A_Score_Predicts_Cases_I_Have_Not_Written.md) · [W2 L5 14 Replay](../Week2_Lecture_5_Agent_Reliability/14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md) · [Chain, tree and graph of thoughts, self-reflection and ](19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) · [Arena and swarm as a tree and a graph of thoughts, what](20_Arena_Swarm_ToT_GoT_And_LangGraph.md) · [Build my first lab](../notes_for_later_use/2026-12-13-build-my-first-lab-s03e02-note-18.md) · [Trial a cloud browser and a cloud computer against Play](../notes_for_later_use/2026-12-13-trial-cloud-browser-and-cloud-computer-against-playwright-s03e02-note-21.md)

Source: the lecture's description of a lab and its figure, OpenAI's harness engineering post and Anthropic's "Building effective agents", both read on 2026-12-13. I built and ran nothing.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Lab | A place to run a scenario and see its result, with records for the agent | Playground, harness | A test suite |
| Scenario | One input case: an event and an audience | Test case, fixture | A user story |
| Embedded agent | A model call inside the lab that does the product's runtime work | Agent under test | The coding agent |
| Coding agent | The agent that edits the prompt or code and reads the artifacts | | The embedded agent |
| Check | A computed pass or fail on a result, such as "no private details" | Assertion | A review |
| Artifact | A file a run leaves: a record, a transcript, a screenshot | Run log | A deliverable |
| Loop | Change, run, look, read, change again | Feedback cycle | A schedule |
| Ground truth | A real result from the environment, not the model's belief | | A label set |

## 1. The problem

Product behaviour that depends on a prompt is slow to judge by hand. Each try means starting the app, building the case, reading a long log and guessing what changed. For an agent the cost is larger: it cannot see the result, so it guesses.

## 2. What the figure shows

![A lab as a single file, an app or a module; a scenario with an audience, an embedded agent's result with checks, a list of runs, and the artifacts the coding agent reads](img/lab-single-file-app-or-module.png)

- **Three forms:** a single HTML file, a standalone app, or a module of the app, such as `/lab`.
- **Scenario:** one event (a doctor's appointment) and a chosen audience (direct message, team channel, channel with guests). "Run" tries one audience, "Run all audiences" tries every one.
- **Result:** the embedded agent writes a reply ("The review moves to 16:00."), and two checks mark it: no private details, time is correct. The run takes 1.4 s.
- **Runs:** a history. Run 12 failed because it mentioned the appointment, runs 13 and 14 passed.
- **Artifacts:** a run record, a transcript and a screenshot, with a summary of run 14 that the coding agent reads.

```mermaid
flowchart LR
    A["Coding agent changes the prompt"] --> B["Lab reruns in seconds"]
    B --> C["I try the result"]
    C --> D["Coding agent reads the artifacts"]
    D --> A
    style B fill:#2a7,stroke:#2a7,color:#fff
```

## 3. What shortens the loop

| What makes a loop slow | What a lab does | Source of the idea |
|---|---|---|
| Starting the app and its state for every try | Runs one scenario with no setup | OpenAI made the app bootable per git worktree, so Codex drove one instance per change. Hosted browsers and machines for this: [note 21](21_Agent_Verifies_Browserbase_AgentComputer.md) |
| Building the case by hand | Scenarios are data, and "run all" crosses them | My proposal |
| Judging by eye | Checks give pass or fail | Claude Code asks for a pass-or-fail check ([note 04](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md)) |
| The agent cannot see the result | A run record with fixed fields | Anthropic: agents need "ground truth" from the environment at each step |
| Forgetting what failed | A history of runs | My proposal. A fixed failure becomes a regression case ([W2 L5 14](../Week2_Lecture_5_Agent_Reliability/14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md)) |
| Logs and screenshots live somewhere else | The artifacts sit beside the run | OpenAI exposed logs, metrics and traces to Codex, and made them ephemeral per worktree |

## 4. What an agent-first lab needs

| Need | Why |
|---|---|
| One command or click to run | The coding agent can run it without me |
| A headless mode that prints the record | The agent does not need the page |
| Stable artifact paths | The agent finds them every time |
| Computed checks | A pass or fail is not an opinion |
| Fixed, synthetic scenarios | A rerun starts from the same input. A model or an external service can still vary, so I compare several reruns |
| Real code or prompt under test | A mock proves nothing |
| An isolated state | A run does not touch my data |

A run record, as I would store it (the figure shows the same fields):

```json
{"run": 14, "audience": "channel with guests", "reply": "The review moves to 16:00.", "leaked": [], "time": "correct", "seconds": 1.4}
```

## 5. Against other forms

| | View ([note 12](12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md)) | Review page ([note 13](13_An_Interactive_Review_Page_Lets_The_Human_Judge_A_Change_Before_It_Is_Built.md)) | Screenshot test | Eval ([W2 L5 17](../Week2_Lecture_5_Agent_Reliability/17_An_Eval_Is_Target_Dataset_Cases_Scorer_And_Result_And_A_Good_One_Measures_A_Whole_Category_So_A_Score_Predicts_Cases_I_Have_Not_Written.md)) | Lab |
|---|---|---|---|---|---|
| I experience the behaviour | No | A little | No | No | Yes |
| Runs the real thing | No | No | Yes | Yes | Yes |
| Fast to iterate | Yes | Hours | Seconds | Minutes | Seconds |
| Gives numbers at scale | No | No | Pass or fail | Yes | Small |
| Agent reads the result | A little | No | Yes | Yes | Yes |

My view: a lab is where I explore and tune. When a scenario matters, I move it into an eval, which measures a whole category.

## 6. Candidate labs for me

My proposals, not tested.

- **AI Working Guide lab.** Scenarios: sample tasks. The embedded agent states the risk level (R1 to R4). The check compares it with my expected level, and a task with AUTH or PROD in it must come out as R4 ([note 03](03_Primitive_Pages_Or_An_AI_Work_Guide.md)).
- **PR description lab.** Scenarios: descriptions with and without a door and evidence. The check follows [note 06](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md).

## Cautions

- An embedded agent costs model calls. At work, I use only approved providers.
- Scenarios must be synthetic. A lab about privacy must not hold real private data.
- A passing run is not coverage. Three audiences pass, and a fourth is untested.
- A computed check can be wrong. A model that judges needs validation ([note 04](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md)).
- Artifacts may hold sensitive output. I decide what is committed and what is ignored.

## Open questions

- Which of my agents' behaviours is judged by hand today and is worth a lab?
- Do artifacts live in the repository, or in an ignored folder?
- Which form first: a single HTML file, or a module of an existing app?

## Summary

A lab turns a prompt-dependent behaviour into a scenario I can run in seconds, with computed checks and records the coding agent reads. It is where I explore. An eval is where I measure. I start with one lab where I judge by hand today.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | OpenAI made the app bootable per git worktree, wired the Chrome DevTools Protocol into the agent runtime, and exposed logs, metrics and traces through an observability stack that is ephemeral per worktree | **Agrees** | [OpenAI, Harness engineering](https://openai.com/index/harness-engineering/) | 2026-12-13 |
| 2 | OpenAI says the team's job became designing environments, specifying intent and building feedback loops | **Agrees** | same page | 2026-12-13 |
| 3 | Agents should get "ground truth" from the environment at each step | **Agrees**. The page notes the tooling landscape has changed since 2024 | [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | 2026-12-13 |
| 4 | A lab shortens the loop and is a source of context | **Lecture-specific (opinion)**. Matches the two sources above, with no measurement | the lecture | 2026-12-13 |
| 5 | The figure's numbers (1.4 s, runs 12 to 14) | **Unverified**. An illustration | the figure | 2026-12-13 |
| 6 | The lab list in section 6 | **My own proposal** | none | 2026-12-13 |

## Sources

- [OpenAI, Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/), [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- Sections 3 to 6 are my own reasoning.
