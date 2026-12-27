# 08. Product engineer position within the organization: I organize the system and keep it healthy, and agents rely on it to know what to do and to be able to do it

> The lecture's organization figure moves the engineer from answering every agent question to building what agents rely on: intent, principles, decision records, agreed scope and proof, skills, schemas, test environments and deterministic checks. Evidence and new skills flow back, so the goal is that hours of work can run between agents without me.

Related: [07 Research with AI](07_Research_Phase_Go_As_Far_As_I_Can_Verify_Not_As_Far_As_The_Agent_Reaches.md) · [06 Background agents and edge cases](06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md) · [02 PR review skill blueprint](02_PR_Review_Skill_Blueprint.md) · [01 Deterministic skills](01_PR_Review_Deterministic_Skills.md) · [W3L1 01 Coder, engineer, product engineer](../Week3_Lecture_1_Product_Engineering/01_Coder_Engineer_Product_Engineer.md) · [W3L2 01 ADRs](../Week3_Lecture_2_SDLC_Development_Environment/01_ADRs_Keep_The_Why_In_The_Repo.md) · [W3L2 02 AGENTS.md is a map](../Week3_Lecture_2_SDLC_Development_Environment/02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) · [W3L2 09 Principles and structure](../Week3_Lecture_2_SDLC_Development_Environment/09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) · [W2 L4 06 Leader, coordinator, worker](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/06_Leader_Coordinator_Worker.md) · [09 Cloud agents](09_Cloud_Agents.md) · [10 Feedback structures](10_Feedback_Structures_For_Agents.md) · [Research 02: four proposals](../real_researchers/01_Why_Clients_Pay_For_A_Personalized_Agent/02_Four_Proposals_To_Make_The_Agent_Worth_Paying_For.md) · [Research  Why would a client pay for my agent, and how do I make ](../real_researchers/01_Why_Clients_Pay_For_A_Personalized_Agent/README.md) · [Research  Real researchers](../real_researchers/README.md) · [W3 L5 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [W3 L5 02 Weekly deletion run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md)

Source: the lecture figure, Anthropic's skill-formation study, OpenAI's "Harness engineering" post, LangChain's state of agent engineering page, Datadog's harness-first post, and my notes linked above, read 2026-12-19. I ran nothing.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Organize | Processes, schedules, efficiency | Operating model | Telling an agent each step |
| Keep healthy | Observability, stability, improvement | Reliability engineering | One-off fixes |
| Know what to do | What the agent needs to understand: intent, principles, records, scope | Context | A longer prompt |
| Can do it | What the agent needs to act: skills, schemas, environments, checks | Capability, harness | A bigger model |
| Lead agent | The agent that takes a set of tasks and drives the others | Orchestrator | A human reviewer |
| Friction | Anything that blocks the work or its proof | Toil | Cost |

## 1. The problem

On the left of the figure a human tells four agents what to do, and every question comes back to the human. The work waits on me. The goal on the right is hours of work between agents without me.

## 2. The figure

![Organizing the system: what I organize, what I keep healthy, what agents rely on, and the loops back](img/product-engineering-organization-structure.png)

```mermaid
flowchart TD
    P["Me"] -->|"intent and feedback"| T["Set of tasks"]
    P --> O["Organize: processes, schedules, efficiency"]
    P --> H["Keep healthy: observability, stability, improvement"]
    O --> R["What agents rely on"]
    H --> R
    R --> K["Know what to do"]
    R --> C["Can do it"]
    T --> L["Lead agent and the others"]
    R --> L
    L -->|"evidence"| H
    L -->|"new tools and skills"| C
    style L fill:#d44,stroke:#d44,color:#fff
    style R fill:#2a7,stroke:#2a7,color:#fff
```

## 3. What each box means, and where I already have it

| Box | In practice | My note |
|---|---|---|
| Intent and reason | The ticket and the why, written where the agent reads it | [W3L1 04](../Week3_Lecture_1_Product_Engineering/04_PR_Quality_Starts_In_The_Ticket.md) |
| Principles, not rules | Invariants the agent applies in new cases | [W3L2 09](../Week3_Lecture_2_SDLC_Development_Environment/09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) |
| Decision records | Why a choice was made, kept in the repo | [W3L2 01](../Week3_Lecture_2_SDLC_Development_Environment/01_ADRs_Keep_The_Why_In_The_Repo.md) |
| Agreed scope and proof | A short plan that says what and how it is proven | [06](06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md), [W3L1 06](../Week3_Lecture_1_Product_Engineering/06_Done_Means_The_User_Can.md) |
| Skills and tools | Procedures and tools the agent can call | [02](02_PR_Review_Skill_Blueprint.md) |
| Types and schemas | Shapes checked at the boundary | [W2 L5 10](../Week2_Lecture_5_Agent_Reliability/10_Every_Tool_Call_Passes_Four_Code_Checks_Shape_Value_State_And_Approval_Because_A_Model_Schema_Does_Not_Enforce_Ranges.md) |
| Test environments | A place to drive the real thing | [04](04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) |
| Deterministic checks | Code that decides, not prose | [01](01_PR_Review_Deterministic_Skills.md) |
| Less friction | Nothing blocks the work or its proof | see section 6 |

**Not important in the figure:** the exact list of artifacts and the box layout. What counts is the direction: from answering questions to building what agents rely on.

## 4. Where engineering sits now

| Before | Now |
|---|---|
| I answer each question | I make the answer findable: decisions, principles, a map of features |
| I read each diff | I define the proof and the gate that decides |
| I tell the agent the next step | I give intent, scope and the check, and the lead agent splits the work |
| A failure means "try harder" | A failure means a missing tool, skill, check or document |
| I fix a problem once | The fix becomes a skill, a lint or a record, and the loop carries it on |

My involvement still depends on the feature and on my trust in the system ([06](06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md)).

## 5. What others say

| Source | Position | Meaning |
|---|---|---|
| [OpenAI, harness engineering](https://openai.com/index/harness-engineering/) | The primary job became enabling agents. When something failed, "the fix was almost never 'try harder'". AGENTS.md is a table of contents, the docs folder is the system of record. Invariants are enforced mechanically, not by micromanaging implementations | Matches the figure closely |
| Same post | A recurring cleanup process encodes "golden principles", because agents copy even uneven patterns. A weekly 20% cleanup by hand did not scale | Improvement is a loop, not an event |
| Same post | The end-to-end feature run "depends heavily on the specific structure and tooling of this repository and should not be assumed to generalize". What is still unknown includes how architecture evolves over years | A vendor result from one team |
| [Datadog](https://www.datadoghq.com/blog/ai/harness-first-agents/) | The bottleneck moved from writing code to trusting what was written | Why evidence loops back |
| [LangChain survey](https://www.langchain.com/state-of-agent-engineering) | Single-layer controls such as prompt instructions are insufficient to prevent unwanted agent action | Principles need checks beside them |
| [Anthropic, 2026](https://www.anthropic.com/research/AI-assistance-coding-skills) | The AI-assisted group scored 50% on the quiz against 67% for the hand-coding group. Anthropic says its qualitative analysis cannot establish a causal link between interaction patterns and learning outcomes | If I only organize, I must still understand ([07](07_Research_Phase_Go_As_Far_As_I_Can_Verify_Not_As_Far_As_The_Agent_Reaches.md)) |

## 6. This repo against the figure

| Box | Here | Gap |
|---|---|---|
| Intent and decisions | ADRs and the AI working guide in docs | None noted |
| Principles | AGENTS.md rules | Few written as checkable invariants |
| Skills and tools | Skills in .claude/skills | Written for this repo |
| Deterministic checks | I run a link check, a line count and a privacy grep by hand | The checks for these notes are manual. The `knowledge` skill has a check for its own base |
| Observability | CHANGELOG records what changed | No log of agent runs or their evidence |
| Friction | Permission prompts and asking for a yes before each run | Costs time, protects the repo |

These rows are my reading.

## Cautions

- The figure is the lecture's illustration. OpenAI's result is one team's, with its own tooling.
- Organizing without understanding is the trap the Anthropic trial points to.
- Hours without me is a goal. It needs verified checks first.

## Summary

My place is the system the agents rely on: what they know, what they can do, and how the work is proven. I organize it and keep it healthy with evidence and new skills looping back. Past my trust I stay in the loop.

## Open questions

- Which friction in my setup costs most, and which protects me?
- What is the smallest evidence log that would make agent runs observable here?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The figure has organize, keep healthy, know what to do, can do it, a lead agent and two loops | **Agrees** | lecture figure | 2026-12-19 |
| 2 | The engineer's job becomes enabling agents, and failures mean missing capability | **Agrees** | [OpenAI](https://openai.com/index/harness-engineering/) | 2026-12-19 |
| 3 | The repo is the system of record, AGENTS.md is a map, architecture is enforced by linters and tests | **Agrees** | same post | 2026-12-19 |
| 4 | An agent can drive a feature end to end | **Agrees** for one repo. OpenAI says it does not generalize without similar investment | same post | 2026-12-19 |
| 5 | The bottleneck is trusting written code | **Agrees**, vendor view | [Datadog](https://www.datadoghq.com/blog/ai/harness-first-agents/) | 2026-12-19 |
| 6 | Prompt instructions alone are insufficient controls | **Agrees** | [LangChain](https://www.langchain.com/state-of-agent-engineering) | 2026-12-19 |
| 7 | Hours of work between agents without me is achievable | **Lecture-specific.** No measurement found. Verify before presenting | none | 2026-12-19 |
| 8 | A weekly cleanup of 20% of the time, done by hand, did not scale | **Agrees**, as OpenAI reports it | same post as rows 2 and 3 | 2026-12-19 |
| 9 | Delegating understanding to the agent lowers learning | **Differs** from how the lecture figure is used: in Anthropic's trial the AI-assisted group scored 50% on the quiz against 67% for hand coders, and Anthropic says its qualitative analysis cannot establish a causal link between interaction patterns and learning outcomes | [Anthropic](https://www.anthropic.com/research/AI-assistance-coding-skills) | 2026-12-19 |

## Sources

- My own reasoning, not a sourced claim: Sections 4 and 6.

- The lecture figure, [OpenAI](https://openai.com/index/harness-engineering/), [Datadog](https://www.datadoghq.com/blog/ai/harness-first-agents/), [LangChain](https://www.langchain.com/state-of-agent-engineering), [Anthropic](https://www.anthropic.com/research/AI-assistance-coding-skills).
