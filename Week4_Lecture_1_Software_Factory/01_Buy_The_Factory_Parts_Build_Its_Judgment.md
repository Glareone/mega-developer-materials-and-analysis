# 01. Software factory: buy the parts, build the judgment

> A software factory is agents placed on my team's friction. I take the harness, workspace and models from others, and I build what says what "good" means in my business: agent jobs, expectations, stop triggers and checks.

Related: [06 Herdr and the lab](06_Herdr_Arranges_Agents_And_The_Lab_Proves_Them.md) · [03 The lab and testing](03_The_Lab_Tests_What_A_User_Sees_And_Is_One_Layer.md) · [02 A site from a repo](02_A_Site_From_A_Repo_Start_With_Who_May_Read_It.md) · [W3 L2 17 AI factory and code lenses](../Week3_Lecture_2_SDLC_Development_Environment/17_AI_Factory_And_Code_Lenses.md) · [L4 13 Herdr vs Orca](../Lecture_4_Harness/13_Herdr_vs_Orca_Agent_Orchestration.md) · [L5 07 Herdr or Orca for my fleet](../Lecture_5_Workflows_not_tool_sets/07_Herdr_Or_Orca_For_My_Fleet.md)

Source: the S04E01 video transcript, the Critic and lab remarks in the S04E01 lesson text, the READMEs of the lecturer's three Pi extensions, and the pages in [Sources](#sources). Checked 2027-01-02.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Software factory | The agents and tools that take friction out of design, develop, test, deploy and maintain | Agent factory | NVIDIA's "AI factory", which is compute infrastructure |
| Harness | The program that runs the agent loop: Pi, Claude Code, Codex | Agent CLI | The workspace |
| Workspace | The program that holds panes and processes: Herdr | Multiplexer, agent desktop | A git worktree |
| Main | The one conversation that carries the task | Primary session | An orchestrator that hands out tasks |
| Supporting agent | An agent with one job that reads Main and answers in its own pane | Side agent, reviewer | A subagent, which gets a task and returns a result |
| Lab | A separate workspace where another agent tests a tool from the outside | Black-box eval harness | Unit tests of the code |
| Light, dim, dark factory | People review the work / people stop the line at key points / no person reads the code | Levels of autonomy | Screen themes |

## 1. The problem

One long conversation collects the plan, the code, side questions and fixes, so the task gets buried. The wider question is how I organize agents around my own product, and which parts I make myself.

## 2. One conversation in the middle, helpers around it

The lecturer keeps Main on one task and moves everything else into side panes.

```mermaid
flowchart LR
    Me["Me"] --> M["Main: one task"]
    M -->|"branch"| S["Split: side idea"]
    M -->|"prompt and reply"| C["Critic: numbered findings"]
    M -->|"context"| N["Notes: my loose thoughts"]
    C -->|"only what I choose"| M
    style M fill:#d44,stroke:#d44,color:#fff
```

His Critic checks every prompt for three things: is it enough to finish the task, do I see the blast radius, and should it be split into steps. On "guests must book at least a few days" it asks for the number of days and for a rollout plan for existing bookings.

## 3. The five pillars, and what each one asks of me

| Pillar (lecturer) | Meaning | My test |
|---|---|---|
| Composable | Add and swap agents around Main | Can I remove one without touching the rest? |
| Intuitive | Every command explains itself: hints, examples, `--help` | Can a colleague use it without me? |
| Proven | Built against written expectations in a lab | Is there a failing run I fixed? |
| Glanceable | A grade, a status, a short list | Do I get the point in one look? |
| Homegrown | Grown from my own product's gaps | Which friction does it remove? |

## 4. The lab is the part I take first

Each agent has an expectations file with three headings: **Do** (the tester's steps), **Expect** (what must be on screen) and **Never**. The tester reads only the screen, never the agent's code.

```mermaid
flowchart LR
    E["Expectations:<br/>do, expect, never"] --> B["Build the agent"]
    B --> L["Lab: isolated copy,<br/>tester drives it"]
    L --> R["Report: tried X,<br/>expected Y, got Z"]
    R -->|"fail: change the job"| B
    R -->|"pass"| H["Install in daily workspace"]
    style E fill:#d44,stroke:#d44,color:#fff
    style H fill:#2a7,stroke:#2a7,color:#fff
```

The lecturer's example: the Critic states the blast radius as fact without checking it, and the lab catches that. Reading the agent's prompt does not show it. Anthropic reports the same pattern: a separate evaluator is easier to make strict than an agent grading itself.

**Where I differ.** The lecturer says never to loosen an expectation. I never loosen one just to get a pass. An expectation that is ambiguous, unfair or rejects a valid answer is wrong, and I fix it and write down why. Anthropic's eval guidance says to revise such tasks.

## 5. Build, adopt or buy

Conversation branching is the clearest case. The lecture builds `/split`, and both harnesses already branch.

| Need | Already built in | What `/split` adds |
|---|---|---|
| Branch a conversation in Pi | `/tree`, `/fork`, `/clone`, `--fork` | A new Herdr pane, a searchable picker, a note to the branch that Main keeps working |
| Branch in Claude Code | `/branch`, `/fork`, `claude --resume <id> --fork-session` | A new Herdr pane (I build this part) |
| Side question without filling Main | Claude Code `/btw` | Not needed |

So my order is: **use** what the harness has, **adopt** a published extension and read its code, **build** only the gap.

| Part | Choice | Why |
|---|---|---|
| Model | Buy | Changes fast, so I keep it a setting |
| Harness and workspace | Adopt open source or a supported product | Same need in every company |
| Branching, side questions | Use the built-in | Free of maintenance |
| Agent jobs and expectations | **Build** | This holds my business rules |
| Stop triggers and deterministic checks | **Build** | Only I know what may not break |
| Lab | Adopt the shape, build the scenarios | The runner is generic, the scenarios are mine |

The test I apply: if another company would want exactly the same thing, I do not write it.

## 6. Dim factory: where the person stands

MIT Technology Review published [a piece on "dim" factories](https://www.technologyreview.com/2026/12/11/1152208/why-dim-software-factories-are-the-way-forward/) on 11 December 2026. It is **sponsored content by Sonar**, a code-checking vendor, not MIT research. Light and dark come from [Addy Osmani](https://addyo.substack.com/p/software-factories-light-and-dark). StrongDM describes a dark one: no human [writes or reviews the code](https://factory.strongdm.ai/).

| Dim factory advice | Where it lands in the lecture's setup |
|---|---|
| Define what stops the line: a breaking change, a forbidden edit, an unfixable failed check | The Critic's interrupt, for critical findings only |
| Deterministic checks first, agent review for intent, with a different model | Checks in code, Critic for intent |
| Keep checks out of the agent's reach | The tester sits outside the agent; the expectations file needs the same protection |
| Leave an audit trail | Lab reports and the conversation itself |

Typing more code is not shipping more. An NBER study of over 500,000 GitHub developers reports that autonomous agents raised [commits by 240% and releases by 30%](https://ideas.repec.org/p/nbr/nberwo/35275.html). A factory has to work on the steps after the commit.

I aim for dim: the Critic advises, I decide, and code stops what must never happen.

## Cautions

- Pi extensions run with [my full system permissions](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md). I read an adopted extension first, or run it in a sandbox.
- The extensions' READMEs state macOS as the checked system, and the lab uses model tokens on every run.
- A lab in a second window with a copied project is separation, not a security boundary.
- Every supporting agent adds a model call per prompt. I measure cost and delay before keeping it.

## Summary

Main carries one task, helpers stay cheap and narrow, and nothing returns to Main unless I send it. I take the machinery from others and write the expectations, triggers and checks myself.

## Open questions

- How much glue does the Critic need in Claude Code, using its `UserPromptSubmit` and `Stop` hooks, compared with the Pi extension?
- What catch rate, false alarm rate and cost per prompt make a Critic worth keeping?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | "Software factory" has many definitions | **Agrees** | [Osmani](https://addyo.substack.com/p/software-factories-light-and-dark), [StrongDM](https://factory.strongdm.ai/) | 2027-01-02 |
| 2 | Branching off Main needs a tool I build | **Differs** | [Pi commands](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/slash-commands.md), [Claude Code commands](https://code.claude.com/docs/en/commands) | 2027-01-02 |
| 3 | Common harnesses support stop hooks and message passing | **Agrees** for Claude Code; Codex message passing **Unverified** | [Claude Code messaging](https://code.claude.com/docs/en/cross-session-messaging), [hooks](https://code.claude.com/docs/en/hooks), [Codex hooks](https://learn.chatgpt.com/docs/hooks) (read in part) | 2027-01-02 |
| 4 | Pi and Herdr are open source | **Agrees**: MIT and Apache-2.0 | [Pi](https://github.com/earendil-works/pi), [Herdr](https://github.com/herdrdev/herdr-app) | 2027-01-02 |
| 5 | An agent must not grade its own work | **Agrees** | [Anthropic harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps) | 2027-01-02 |
| 6 | Never loosen an expectation | **Differs**: fix a wrong one | [Anthropic evals](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | 2027-01-02 |
| 7 | Five pillars; expectations are the ceiling | **Lecture-specific** | Lecture | 2027-01-02 |
| 8 | Agents raised lines of code 2,450% while releases rose 30% (Sonar piece) | 30% **Agrees**; 2,450% **Unverified**, verify before presenting | [NBER w35275 abstract](https://ideas.repec.org/p/nbr/nberwo/35275.html) | 2027-01-02 |

## Sources

- [herdr-pi-split](https://github.com/johnlindquist/herdr-pi-split), [herdr-pi-lab](https://github.com/johnlindquist/herdr-pi-lab), [herdr-pi-role](https://github.com/johnlindquist/herdr-pi-role), [RentAPlace](https://github.com/johnlindquist/rentaplace): READMEs read, code not reviewed.
- The other links are in the fact-check table and in sections 5 and 6.
- My own reasoning: the build, adopt or buy order, the parts table, the pillar tests and the dim target.
