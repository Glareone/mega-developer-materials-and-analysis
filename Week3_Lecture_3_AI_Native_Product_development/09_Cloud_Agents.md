# 09. Cloud agents: worktrees first, then delegation to the cloud, and the better the entry, the further it scales

> When I run out of machine, I do not buy hardware first. Step one is two tasks in parallel in git worktrees on my machine. Step two is delegating execution to a cloud agent. Each step takes my attention away from the work, so the task I hand over must already name the gaps and design flaws.

Related: [08 Product engineer position](08_Product_Engineer_Position_Within_Organization.md) · [06 Background agents and the plan](06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md) · [Lecture 4: 11 Cloud coding agents](../Lecture_4_Harness/11_Cloud_Coding_Agents.md) · [Lecture 5: 09 Local fleet lab, sandboxes and worktrees](../Lecture_5_Workflows_not_tool_sets/09_Local_Fleet_Lab_Sandboxes_And_Worktrees.md) · [Lecture 5: 06 Remote seat](../Lecture_5_Workflows_not_tool_sets/06_Run_The_Fleet_On_A_Remote_Seat.md) · [04 Verification skills](04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [W3 L5 02 Weekly deletion run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md) · [W3 L5 04 Signal to reply](../Week3_Lecture_5_Product_That_Learns_After_Release/04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md)

Source: S03E03 lesson, the passage on resource limits and schedules (one sentence names cloud agents). The Claude Code cloud facts come from its documentation page, read 2026-12-19. I ran nothing.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Worktree | A second checkout of the same repo in its own folder and branch | `git worktree` | A clone |
| Cloud agent | A coding agent that runs in a vendor-managed remote environment and returns a branch or PR | Cloud coding agent, background agent | A hosting platform for an agent I build |
| Delegation | I hand a task over and do not steer it mid-run | Hands-off run | A parallel local session I watch |
| Entry | The task as I hand it over: goal, constraints, known gaps, proof | Brief, ticket | The prompt wording alone |
| AI factory (my use) | The setup that turns entries into reviewed changes: worktrees, cloud runs, checks | Agent fleet | The code graph in [W3L2 17](../Week3_Lecture_2_SDLC_Development_Environment/17_AI_Factory_And_Code_Lenses.md), which uses the same words for a different thing |

## 1. The problem

The lesson says: when optimizing the machine is not enough, consider cloud agents instead of more hardware. They are less flexible than a VPS or a physical machine, and they scale very well. I want the whole path from one task to many, and what it asks of me.

## 2. Two steps

```mermaid
flowchart LR
    A["One task, one session"] --> B["Step 1: worktrees,<br/>two tasks in parallel on my machine"]
    B --> C["Step 2: cloud agents,<br/>execution moves off my machine"]
    B -. "limit: my CPU, RAM, disk, my attention" .-> C
    style C fill:#2a7,stroke:#2a7,color:#fff
```

| | Step 1: worktrees | Step 2: cloud agents |
|---|---|---|
| Where it runs | My machine | A remote environment the vendor manages |
| What limits it | My CPU, RAM and disk | Cost, network rules, setup of the environment |
| Steering | I can look and step in | I hand over and review the result |
| Flexibility | Whatever my machine has | Only what the environment image and network allow |
| Fits | Work I want to watch | Well-described work I can leave |

## 3. What the Claude Code documentation says about step 2

| Fact | Detail |
|---|---|
| Entry points | Mobile app, Desktop app, `claude --cloud` in the terminal, and scheduled runs as cloud sessions |
| Parallel | Each `--cloud` command creates its own cloud session |
| Plan locally, run in the cloud | Plan in plan mode, save the plan to the repo, commit and push so the cloud environment can clone it, then start the cloud run on that plan |
| Environment | A saved configuration with network access, environment variables and setup scripts. The default has limited network access |
| Credentials | In Anthropic-hosted environments, git credentials and signing keys stay outside the sandbox, and a proxy authenticates with scoped credentials |

The documented tip is the lesson's point for the plan-locally workflow: the plan must be in the repo before that cloud run starts. Codex cloud is linked by the lecture. Its page showed only navigation when I fetched it, so I did not verify it. The older vendor summary is in [Lecture 4: 11](../Lecture_4_Harness/11_Cloud_Coding_Agents.md).

## 4. The entry decides how far it scales

```mermaid
flowchart TD
    E["Entry"] --> G["Goal and proof"]
    E --> D["Known gaps and design flaws"]
    E --> C["Constraints and what not to touch"]
    G --> R["Run without me"]
    D --> R
    C --> R
    R --> V["Evidence I review"]
    D -. "missing" .-> X["Wrong result, found late"]
    style D fill:#2a7,stroke:#2a7,color:#fff
    style X fill:#d44,stroke:#d44,color:#fff
```

Two tasks in parallel already halve my attention per task. A cloud run removes it. A gap I would have caught in the first minute of watching now shows up as a finished branch built on the wrong idea. So before I delegate, I need to understand the task well enough to say:

- what done means and how it is proven ([note 06](06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md): the plan holds what and proof, not how)
- where the design is weak and which edge cases I already know
- what must stay unchanged, using the feature map ([note 04](04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md))

## 5. Which task goes where

| Task | Where |
|---|---|
| Unclear, exploratory, design still moving | One local session I steer |
| Two independent, well-scoped changes | Two worktrees, local |
| Well-described, provable, many at once | Cloud sessions, one per task |
| Needs secrets or systems the environment cannot reach | Local, or a self-managed machine |

## My take

The two steps are a ladder of trust, the same as the involvement ladder in note 06. I climb only as far as my entries are good. The cost of a better entry is real work, and it is the work that stays mine ([note 08](08_Product_Engineer_Position_Within_Organization.md)).

## Cautions

- Parallel tasks that touch the same files collide when I merge, in worktrees and in the cloud alike. I choose independent tasks.
- Cloud runs spend money per task. I measure cost per solved task before I scale ([Lecture 4: 17](../Lecture_4_Harness/17_Cost_Per_Task.md)).
- A cloud environment reaches only what its network rules allow. Secrets and private systems need their own decision.

## Summary

Optimize first, then run two tasks in parallel in worktrees, then delegate execution to cloud agents. Each step needs a better entry: goal, proof, known gaps and constraints.

## Open questions

- How good does an entry have to be before a cloud run beats a watched local one?
- Which of my repo tasks are independent enough for three parallel runs?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Cloud agents scale well and offer less flexibility than a VPS or physical machine | **Lecture-specific (opinion)**, consistent with the environment model in the docs | S03E03 lesson | 2026-12-19 |
| 2 | Claude Code runs cloud sessions from `claude --cloud`, each command its own session, with a saved environment and limited default network access | **Agrees** | [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web) | 2026-12-19 |
| 3 | Plan locally, push the plan, then run in the cloud | **Agrees** (documented tip) | same | 2026-12-19 |
| 4 | Git credentials stay outside the sandbox in hosted environments | **Agrees** | same | 2026-12-19 |
| 5 | Codex cloud works the same way | **Unverified.** Page not readable by my fetch. Verify before presenting | [Codex cloud](https://learn.chatgpt.com/docs/cloud) | 2026-12-19 |

## Sources

- My own reasoning, not a sourced claim: Section 4 and section 5.

- [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web), [Codex cloud](https://learn.chatgpt.com/docs/cloud)
