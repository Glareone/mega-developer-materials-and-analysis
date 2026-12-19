# 19. Chain, tree and graph of thoughts, self-reflection and self-querying: how they differ and how I use them to explore context

> A chain of thought is one line of steps. Reasoning and acting (ReAct) is that line closed by observations from the environment. A tree branches and backs up, a graph also merges and loops. In practice I get the tree and the graph from parallel subagents, a judge and a merge step.

Related: [20 Arena, swarm and LangGraph](20_Arena_Swarm_ToT_GoT_And_LangGraph.md) · [21 Agent verifies, Browserbase, Agent Computer](21_Agent_Verifies_Browserbase_AgentComputer.md) · [Lecture 1, 15 Self-querying](../Lecture_1_Mechanics_Behind_Generative_AI/15_self_querying.md) · [Lecture 1, 06 Reasoning, visible and silent](../Lecture_1_Mechanics_Behind_Generative_AI/06_reasoning_visible_and_silent.md) · [Lecture 1, 03 Agent loop](../Lecture_1_Mechanics_Behind_Generative_AI/03_video_chatml_tools_agent_loop.md) · [W2 L1 19 Pi, LangGraph](../Week2_Lecture_1_Agent_Primitives/19_Pi_LangGraph_DeepSeek_Harnesses.md) · [18 Lab](18_Lab_Interactive_Experiments_Agent-First_Approach.md) · [04 Done is a claim](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [W3L3 06 Background agents and edge cases](../Week3_Lecture_3_AI_Native_Product_development/06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md) · [W3L3 07 Research with AI](../Week3_Lecture_3_AI_Native_Product_development/07_Research_Phase_Go_As_Far_As_I_Can_Verify_Not_As_Far_As_The_Agent_Reaches.md) · [Prototype a tree controller in LangGraph](../notes_for_later_use/2026-12-13-prototype-a-tree-controller-in-langgraph-s03e02-note-20.md) · [Trial a cloud browser and a cloud computer against Play](../notes_for_later_use/2026-12-13-trial-cloud-browser-and-cloud-computer-against-playwright-s03e02-note-21.md) · [Try split-and-merge context exploration](../notes_for_later_use/2026-12-13-try-split-and-merge-context-exploration-s03e02-note-19.md)

Source: the lecture's steering text, the arXiv abstracts of nine papers, Anthropic's "Building effective agents" and the pstack guide, read on 2026-12-13. I read abstracts only and ran nothing.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Thought | A coherent piece of text that is one step toward a solution | Intermediate step | A token |
| Chain of thought (CoT) | The model writes its steps in one line before the answer | "Think step by step" | Hidden reasoning |
| ReAct (reasoning and acting) | The model alternates a thought, an action and an observation | Agent loop | A UI library |
| Observation | What the environment returns after an action | Tool result | The model's guess |
| Tree of thoughts (ToT) | Several next steps are tried and scored, with lookahead and backing up | Tree search | A mind map |
| Graph of thoughts (GoT) | Thoughts are vertices and dependencies are edges, so thoughts merge and loop | Thought graph | A knowledge graph |
| Self-refine, self-reflection | The model critiques its output and rewrites it, repeatedly | Self-critique | A person's review |
| Self-querying (self-ask) | The model asks and answers supporting questions first | Follow-up questions | Asking the user |
| Subagent | A helper agent with a fresh context that explores one branch | Worker | A tool |

## 1. The problem

I want to steer an agent so that it loads what the model already knows and then explores what my context holds, without jumping to a first answer. Which technique does what, and what does it cost?

## 2. Chain of thought against reasoning and acting

```mermaid
flowchart LR
    subgraph C["Chain of thought"]
        c1["thought"] --> c2["thought"] --> c3["answer"]
    end
    subgraph R["Reasoning and acting"]
        r1["thought"] --> r2["action"] --> r3["observation"] --> r4["thought"] --> r5["action"]
        r3 -. "can contradict the plan" .-> r1
    end
```

| | Chain of thought | Reasoning and acting (ReAct) |
|---|---|---|
| What the model writes | Thoughts, then the answer | Thought, action, observation, repeated |
| Where facts come from | The model's own text and memory | The environment: a search, a file, a test |
| Is each thought linear | Yes | Yes, and each decides the next action |
| Can the plan be corrected mid-way | Only by the next thought | By an observation that contradicts it |
| Typical failure | Hallucination and error that spreads along the line | A wrong action, an unhelpful observation, a loop with no end |
| Extra cost | Tokens for the thoughts | Tokens plus a tool call per step |
| Inspectable | The text | The text and the actions |
| Where I see it | "Think step by step", visible reasoning | The agent loop in every coding agent |

So ReAct is a chain of thought with actions and feedback. [ReAct's abstract](https://arxiv.org/abs/2210.03629) says reasoning traces "induce, track, and update action plans" while actions fetch information, and that this reduces the hallucination and error propagation seen in chain of thought on question answering and fact checking. It is the agent loop of [Lecture 1, 03](../Lecture_1_Mechanics_Behind_Generative_AI/03_video_chatml_tools_agent_loop.md), and the "ground truth" idea of [note 18](18_Lab_Interactive_Experiments_Agent-First_Approach.md).

## 3. From a chain to a tree and a graph

My guess was that a tree lets the agent change direction, and a graph lets it organise cycles. That is right, and the graph also merges.

| | Chain | Self-consistency | Tree | Graph | Self-refine | Reflexion |
|---|---|---|---|---|---|---|
| Shape | One line | Several lines | A tree | Any graph | A loop on one output | A loop across trials |
| Looks ahead or backs up | No | No | Yes | Not stated in the abstract | No | Retries after feedback |
| Merges thoughts | No | Votes on answers | No | Yes | No | No |
| Loops | No | No | No | Yes, through feedback loops | Yes | Yes, with memory |
| Paper | Wei 2022 | Wang 2022 | Yao 2023 | Besta 2023 | Madaan 2023 | Shinn 2023 |

| Method | What its abstract claims |
|---|---|
| [CoT](https://arxiv.org/abs/2201.11903) | Intermediate steps improve reasoning. A 540B model with eight examples reached the state of the art on GSM8K |
| [Self-consistency](https://arxiv.org/abs/2203.11171) | Sample diverse paths, pick the most consistent answer. GSM8K +17.9% |
| [Self-ask](https://arxiv.org/abs/2210.03350) | Models answer sub-questions yet fail the composed question. Self-ask asks follow-ups and improves on CoT |
| [ToT](https://arxiv.org/abs/2305.10601) | Several paths, self-evaluation, lookahead or backtracking. Game of 24, creative writing, mini crosswords. Game of 24: 74% against 4% for GPT-4 with CoT |
| [GoT](https://arxiv.org/abs/2308.09687) | An arbitrary graph that combines thoughts and uses feedback loops. Sorting quality +62% over ToT, cost −31% |
| [Self-Refine](https://arxiv.org/abs/2303.17651) | One model generates, gives feedback and refines, with no extra training |
| [Reflexion](https://arxiv.org/abs/2303.11366) | Verbal reflection on task feedback, kept in an episodic memory |
| [LATS](https://arxiv.org/abs/2310.04406) | Tree search, self-reflection and environment feedback over reasoning and acting. HumanEval 92.7% pass@1 with GPT-4 |

## 4. Where tree and graph show up in practice

The papers use them on puzzles and sorting. In agent work I find analogues, which branch over attempts and work, not over single thoughts. This mapping is mine.

| Idea | Analogue | What matches | Source |
|---|---|---|---|
| Tree: branch, score, pick | pstack `/arena`: phases frame (with a rubric), fan out N subagents on one brief in separate worktrees, cross-judge by a read-only judge from another vendor, pick a base, graft, verify | Branching and scoring | [skill `arena`](https://github.com/cursor/plugins/blob/main/harness/pstack/claude-code/skills/arena/SKILL.md) |
| Graph: merge | The graft phase of `/arena` takes the strongest parts of the losing candidates into the base | Aggregation | same skill |
| Tree and graph: fan out, aggregate | Anthropic's research system: a lead agent spawns parallel subagents with their own contexts. It beat a single agent by 90.2% on its internal research eval, at about 15 times the tokens of a chat | Branch and aggregate | [Multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) |
| Graph: merge | Anthropic's orchestrator-workers: a central model splits the task, delegates and synthesizes | Branch and aggregate | [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) |
| Self-consistency | Anthropic's parallelization by voting: run the same task several times | Diverse samples | same page |
| Coverage | Anthropic's sectioning and pstack `/swarm`: independent slices, workers report PASS, ISSUES or BLOCKED, one report | Split and aggregate | [skill `swarm`](https://github.com/cursor/plugins/blob/main/harness/pstack/claude-code/skills/swarm/SKILL.md) |
| Self-refine loop | Anthropic's evaluator-optimizer: one call generates, another evaluates, in a loop | A loop on an output | same page |
| Graph as a runtime | LangGraph: a conditional edge back to an earlier node makes a loop, and fan-out with fan-in and a reducer makes a merge ([W2 L1 19](../Week2_Lecture_1_Agent_Primitives/19_Pi_LangGraph_DeepSeek_Harnesses.md)) | Loops and merges | [LangGraph docs](https://docs.langchain.com/oss/python/langgraph/graph-api-control-flow) |

## 5. The lecture's four techniques

| Technique | What it is | Closest idea |
|---|---|---|
| Obvious questions | Ask what I know to load it, list modules, send subagents deeper | Self-querying, then branching |
| Rephrasing | Say everything by voice, let the agent restate it and add context | Restating before acting |
| Splitting and merging | Explore broadly, unify, repeat a couple of times | Tree and graph: branch, aggregate, refine |
| Mental models | Occam's razor, first principles, second-order effects, inversion | Branches with different perspectives |

## 6. In an agent

My proposal for exploring context:

1. Ask the obvious questions in the thread.
2. Ask for the list of modules, features or concepts.
3. One subagent per item, each returns findings with paths as evidence.
4. A merge step unifies them and flags conflicts. Repeat once or twice.
5. One pass with a mental model, such as inversion: "what would make this decision wrong?"
6. The final answer cites the evidence ([note 04](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md)).

Calls grow with branches times rounds, and a merge of summaries drops the evidence. Anthropic says multi-agent systems use about 15 times the tokens of a chat, and that most coding tasks have fewer parallelizable parts than research. For reasoning models, explicit chain of thought gives marginal gains and costs more time and tokens ([arXiv 2506.07142](https://arxiv.org/abs/2506.07142)).

## Cautions

- "Often improves the quality" for mental models is the lecture's claim. I found no measurement.
- A model that scores its own branches can be wrong ([note 04](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md)).
- The paper results are from 2022 and 2023 models.
- A merge that keeps no paths cannot be checked.

## Open questions

- Which task of mine justifies branching: a decision across modules, or a codebase question?
- How many rounds before the merge only repeats itself?
- Does an inversion pass change my answer on one real decision?

## Summary

ReAct is a chain of thought with actions and feedback. A tree adds branching and backing up, and a graph adds merging and loops. In agents I get them from parallel subagents, a judge and a merge step. I branch to explore context and keep the evidence.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | ReAct interleaves reasoning traces and actions, and reduces hallucination and error propagation seen in CoT | **Agrees** | [arXiv 2210.03629](https://arxiv.org/abs/2210.03629) | 2026-12-13 |
| 2 | ToT generalizes CoT, considers several paths, self-evaluates, looks ahead or backtracks | **Agrees** | [arXiv 2305.10601](https://arxiv.org/abs/2305.10601) | 2026-12-13 |
| 3 | GoT models thoughts as an arbitrary graph, with merging and feedback loops | **Agrees** | [arXiv 2308.09687](https://arxiv.org/abs/2308.09687) | 2026-12-13 |
| 4 | Self-Refine, Reflexion, Self-ask, self-consistency and LATS work as in section 3 | **Agrees** with the abstracts | the arXiv links in section 3 | 2026-12-13 |
| 5 | CoT adds little for reasoning models and costs more time and tokens | **Agrees** | [arXiv 2506.07142](https://arxiv.org/abs/2506.07142) | 2026-12-13 |
| 6 | Anthropic names parallelization (sectioning, voting), orchestrator-workers and evaluator-optimizer | **Agrees** | [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | 2026-12-13 |
| 7 | `/arena` frames a rubric, fans out, cross-judges, picks a base and grafts. `/swarm` fans out slices or races and aggregates | **Agrees** | the skill files [arena](https://github.com/cursor/plugins/blob/main/harness/pstack/claude-code/skills/arena/SKILL.md) and [swarm](https://github.com/cursor/plugins/blob/main/harness/pstack/claude-code/skills/swarm/SKILL.md) | 2026-12-13 |
| 8 | LangGraph supports loops through conditional edges, and fan-out with fan-in and a reducer | **Agrees** | Context7, [LangGraph docs](https://docs.langchain.com/oss/python/langgraph/graph-api-control-flow) | 2026-12-13 |
| 9 | Anthropic's multi-agent research system: +90.2% over a single agent on its internal eval, about 15 times the tokens of a chat | **Agrees**. Vendor-reported, internal eval | [Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system) | 2026-12-13 |
| 10 | Mental models improve the end result | **Lecture-specific (opinion)**. Not measured | the lecture | 2026-12-13 |
| 11 | Subagent branches and a merge reproduce ToT or GoT gains on context exploration | **Unverified**. The papers test reasoning tasks | none | 2026-12-13 |

## Sources

- The nine arXiv abstracts linked above and [arXiv 2506.07142](https://arxiv.org/abs/2506.07142), [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), [Multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system), the pstack skills `arena` and `swarm`, [LangGraph docs](https://docs.langchain.com/oss/python/langgraph/graph-api-control-flow), the lecture text
- The mapping in section 4 and the steps in section 6 are my own reasoning.
