# 20. Arena and swarm as a tree and a graph of thoughts, what the agent must change, and how LangGraph carries it

> `/arena` is a tree of depth one with a merge. `/swarm` is a partition or a race with an aggregate. To get a real tree or graph I add a controller above a normal agent loop: a ledger of branches, an evaluator, a budget and a merge contract. LangGraph still suits that, with the tree kept in state and a small cyclic graph as the controller.

Related: [21 The agent verifies the job](21_Agent_Verifies_Browserbase_AgentComputer.md) · [19 Chain, tree and graph of thoughts](19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) · [W2 L1 19 Pi, LangGraph](../Week2_Lecture_1_Agent_Primitives/19_Pi_LangGraph_DeepSeek_Harnesses.md) · [W2 L5 01 Code checks come first](../Week2_Lecture_5_Agent_Reliability/01_GEval_Scores_Rubrics_Code_Checks_Come_First.md) · [18 Lab](18_Lab_Interactive_Experiments_Agent-First_Approach.md) · [05 Enforcement has levels](05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) · [W3L3 06 Background agents find the edge cases, and I keep ](../Week3_Lecture_3_AI_Native_Product_development/06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md) · [W3L3 04 Verification skills](../Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [W3L3 03 Several reviewers find different things, up to a p](../Week3_Lecture_3_AI_Native_Product_development/03_Several_Reviewers_Find_Different_Things_Up_To_A_Point.md) · [Prototype a tree controller in LangGraph](../notes_for_later_use/2026-12-13-prototype-a-tree-controller-in-langgraph-s03e02-note-20.md) · [Trial a cloud browser and a cloud computer against Play](../notes_for_later_use/2026-12-13-trial-cloud-browser-and-cloud-computer-against-playwright-s03e02-note-21.md)

Source: the pstack skills `arena` and `swarm`, the LangGraph docs through Context7 (Send, loops, time travel, subgraphs), and the papers of note 19. I built and ran nothing. Checked 2026-12-13.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Branch | One attempt, a subagent with its own context and workspace | Candidate, path | A git branch |
| Frontier | The branches still open for expansion | Open list | The whole tree |
| Evaluator | A check or judge that scores a branch against a rubric | State evaluator, value function | The merge |
| Rubric | A short list of 3 to 6 concrete, gradeable criteria for what a good result looks like on this task, written before the run | Scoring guide, acceptance criteria | A vague wish such as "make it good" |
| Controller | The code above the agent loop that fans out, scores, prunes and stops | Orchestrator | A model |
| Ledger | A stored table of branches: id, parent, status, score, evidence | Search tree in state | The chat transcript |
| Reducer | A rule that merges parallel writes to one state key | Merge function | A summarizer |
| Checkpoint | A saved graph state after a step | Snapshot | A git commit |
| Fork | A new branch from an old checkpoint with changed state | Time travel | A copy of the repo |

## 1. The problem

Note 19 shows what tree and graph of thoughts are, and where `/arena` and `/swarm` resemble them. How exactly do they map, what must my agent gain to run them as a tree or graph, and can LangGraph, which I already run, do it?

## 2. Arena and swarm as operations

| Operation (ToT or GoT) | `/arena` | `/swarm` |
|---|---|---|
| Generate (branch) | Fan out N candidates on one brief | Slices, or N workers racing on identical briefs |
| Evaluate | A rubric, a cross-judge from another vendor, my own scoring | A check per worker: PASS, ISSUES or BLOCKED |
| Select or prune | Pick a base | A declared rule: first pass, rank all or best-of |
| Aggregate (GoT) | Graft the best parts of the losers into the base | One compact report |
| Refine (GoT loop) | Not built in | Not built in |
| Backtrack | Not built in | Not built in |

Both stop after one level. To make them a real tree, I run the same step again on the part that is still open: pick a base, then fan out on the sub-decision that was contested. To make a graph, I feed the grafted result back to the judge with a round cap. My view: `/arena` fits a design choice that is costly to reverse, and `/swarm` fits coverage, such as one worker per module of a context exploration.

### What the rubric is

A rubric is the list of questions the judge asks each candidate. `/arena` derives it in its first phase, before any candidate runs. Candidates see only the task, and the rubric is the picker's tool. Each criterion has to be gradeable: two people reading the same output would give the same answer. The arena skill says to score each candidate criterion by criterion, not on holistic feel.

| Weak criterion | Gradeable criterion |
|---|---|
| The design is clean | A new variant can be added by editing one file |
| It is reliable | Every failure path returns an error that names the cause |
| It is tested | A test fails when the main rule is broken, which I check by breaking it |

The same idea sits behind G-Eval scores in [W2 L5 01](../Week2_Lecture_5_Agent_Reliability/01_GEval_Scores_Rubrics_Code_Checks_Come_First.md). Where a criterion can be checked by code, code scores it first, and the judge scores the rest. The examples above are mine. The 3 to 6 criteria and the scoring rule come from the [arena skill](https://github.com/cursor/plugins/blob/main/harness/pstack/claude-code/skills/arena/SKILL.md).

## 3. What the agent must gain

An ordinary agent is one loop: thought, action, observation. The tree sits above it, and each branch runs that loop.

| Need | Today | Needed |
|---|---|---|
| State | The transcript | A ledger: id, parent, status, score, evidence path |
| Isolation | One workspace | One workspace per branch, as `/arena` gives with worktrees |
| Evaluator | Self-assessment | Code checks first, then a judge from another vendor, validated ([W2 L5 01](../Week2_Lecture_5_Agent_Reliability/01_GEval_Scores_Rubrics_Code_Checks_Come_First.md)). The tools those checks run on: [note 21](21_Agent_Verifies_Browserbase_AgentComputer.md) |
| Policy | None | Breadth, depth, round cap, token cap, stop rule |
| Merge contract | A free-text summary | Each branch returns claims with evidence paths and a confidence, and the merge flags conflicts |
| Backtrack | None | Return to a saved state and take the runner-up |
| Trace | A log | The tree with scores, so I can replay a branch |
| Gate | The permission prompt | A cost approval before the fan-out, and the usual risk gate on each branch |

## 4. LangGraph

Yes, it still suits. The tree is data in state, and the graph is a small controller that loops.

```mermaid
flowchart TD
    P["Plan: set the rubric and the budget"] --> X["Expand: pick the open branches"]
    X -->|"Send, one per branch"| B["Branch: a subgraph running the agent loop"]
    B --> E["Evaluate: score against the rubric"]
    E --> S["Select: prune, keep the frontier"]
    S -->|"frontier open, rounds left"| X
    S -->|"done or out of budget"| M["Aggregate: merge with a reducer"]
    M --> V["Verify: code checks"]
    V --> F["Final answer with evidence"]
```

| Tree element | LangGraph feature |
|---|---|
| Branch count decided at runtime | `Send` from a conditional edge, one invocation per item, in parallel |
| Collecting branch results | A reducer on a state key, such as list concatenation |
| A branch is an agent | A compiled subgraph used as a node, with its own state schema |
| Depth and rounds | A conditional edge back to the expand node, plus `recursion_limit`, which raises `GraphRecursionError` |
| Merge | An aggregate node after the reducer |
| Backtrack and alternatives | Checkpoints: replay from a past one, or fork with `update_state` and resume |
| Human gate and resume | `interrupt` and a checkpointer |

Two limits. Forking is a call on a thread, so inside a run the "frontier" lives in state, not in forks. And a branch that edits files needs a workspace per branch, which LangGraph does not provide: it comes from worktrees or a sandbox.

| Option | For | Against |
|---|---|---|
| LangGraph | Persistence, resume, human gates, a trace, and I run it | A graph to design, and the tree must live in state |
| A plain async loop | The simplest controller | I build resume and trace myself |
| Subagents and the pstack skills | No framework, coding branches with worktrees | The tree and ledger stay in the model's head |

## Cautions

- Cost grows with branches times rounds. Anthropic reports about 15 times the tokens of a chat for multi-agent research ([note 19](19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md)).
- A model judge scoring its own branches can be wrong. Code checks come first.
- A loop needs a cap. Without one the graph runs until `recursion_limit`.
- Fork and replay re-run later nodes, including model calls, so results may differ.

## Open questions

- Which task is worth a tree: a design with a costly reversal, or a codebase question across modules?
- Does a ledger in state beat a ledger in a file the branches write to?
- How many rounds before a merge only repeats itself?

## Summary

`/arena` is a one-level tree with a graft, `/swarm` is a partition or race with an aggregate. A real tree needs a ledger, an evaluator, a budget, isolation and a merge contract above a normal loop. LangGraph carries it with `Send`, reducers, subgraphs, a conditional loop and checkpoints, and a workspace per branch comes from outside.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | `Send` runs one invocation per item in parallel, and reducers merge writes to a shared key | **Agrees** | Context7, [LangGraph graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) | 2026-12-13 |
| 2 | A conditional edge back to a node makes a loop, and `recursion_limit` raises `GraphRecursionError` | **Agrees** | Context7, [control flow](https://docs.langchain.com/oss/python/langgraph/graph-api-control-flow) | 2026-12-13 |
| 3 | Replay re-runs nodes after a checkpoint, and fork uses `update_state` then resume | **Agrees** | Context7, [time travel](https://docs.langchain.com/oss/python/langgraph/use-time-travel) | 2026-12-13 |
| 4 | A compiled subgraph can be a node, with shared or separate state | **Agrees** | Context7, [subgraphs](https://docs.langchain.com/oss/python/langgraph/use-subgraphs) | 2026-12-13 |
| 5 | Phases of `/arena` and `/swarm` | **Agrees** | [arena](https://github.com/cursor/plugins/blob/main/harness/pstack/claude-code/skills/arena/SKILL.md), [swarm](https://github.com/cursor/plugins/blob/main/harness/pstack/claude-code/skills/swarm/SKILL.md) | 2026-12-13 |
| 6 | LangGraph docs contain a tree-of-thoughts or LATS tutorial | **Unverified**. Not found in the queries I ran, which were not exhaustive | Context7 | 2026-12-13 |
| 7 | The operation mapping and the controller design | **My own analysis** | none | 2026-12-13 |

## Sources

- LangGraph docs via Context7, the pstack skills above, [note 19](19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) and its sources
- Sections 2 to 4 are my own reasoning.
