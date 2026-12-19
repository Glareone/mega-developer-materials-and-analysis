# 06. Background agents find the edge cases, and I keep the plan under control with evidence, a round cap and my own decisions

> In the lecture's crossfade example three background agents explore, research and draw a dependency graph while the main thread stays short, and the plan grows from three steps (v1) to three steps plus three edge cases (v2) to a plan with a gapless exemption and a fade-length setting (v3). Edge cases come from four sources with four kinds of evidence. A plan stays safe when each case has a source and a check, rounds are capped, and numbers stay my decision.

Related: [04 Verification skills](04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [05 Evidence](05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) · [W3L2 19 Chain, tree and graph of thoughts](../Week3_Lecture_2_SDLC_Development_Environment/19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) · [W3L2 20 Arena, swarm, ToT, GoT](../Week3_Lecture_2_SDLC_Development_Environment/20_Arena_Swarm_ToT_GoT_And_LangGraph.md) · [W2 L4 10 Parallel recovery needs independence](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/10_Parallel_Recovery_Needs_Independence_And_Selection.md) · [feature map](../docs/feature-map/README.md) · [07 Research: go as far as I can verify](07_Research_Phase_Go_As_Far_As_I_Can_Verify_Not_As_Far_As_The_Agent_Reaches.md) · [08 Product engineer position within the organization](08_Product_Engineer_Position_Within_Organization.md) · [09 Cloud agents](09_Cloud_Agents.md) · [10 Feedback structures](10_Feedback_Structures_For_Agents.md)

Source: the lecture figure, the Claude Code sub-agents page, and my notes linked above, read 2026-12-19. I ran nothing.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Main thread | The conversation I talk to. It keeps only short results | Parent agent | A worker |
| Background agent | A subagent that works in its own context and returns a summary | Subagent | A teammate in a team |
| Shared notes | A file the agents write findings to | Scratchpad | The plan |
| Edge case | A situation the first plan did not cover, such as pause mid-fade | Corner case | A bug |
| Stop rule | The condition that ends the rounds | Round cap | A deadline |

## 1. The problem

I ask for crossfade and say the plan must handle edge cases. A plan found by agents can look complete and still hide invented cases, missed cases, or numbers the agents decided for me. This note asks what cases I meet in practice and how I read them.

## 2. What the figure shows

![Main thread, three background agents with shared notes, and a plan that grows from v1 to v3](img/feature-map-cross-fade-example.png)

```mermaid
sequenceDiagram
    participant U as Me
    participant M as Main thread
    participant B as Background agents
    participant N as Shared notes
    participant P as Plan
    U->>M: add crossfade, find the best way to handle edge cases
    M->>B: spawn explore, research, visualize
    B->>N: skip during fade, offline track no preload, pause mid-fade
    B->>N: fade 0 to 12 s elsewhere, gapless albums exempt, graph queue to player
    N->>P: v1 three steps, v2 plus three edge cases, v3 plus gapless exemption and fade length setting
    U->>M: should gapless albums fade?
    M-->>U: agent 2 found they should be exempt
    U->>P: approve, max fade 8 s
```

I read the story this way: the main thread stays short because results return as summaries. The edge cases arrive from the code (explore), from outside (research) and from my own question. The plan is a short note of intent, and the numbers are mine. What does not matter is the music app.

## 3. Where an edge case comes from

| Source | Example in the figure | Evidence it needs |
|---|---|---|
| The code | Offline track has no preload | A path and line, and a link in the feature map |
| The outside world | Other players fade for 0 to 12 s, gapless albums are exempt | A named source and its date |
| My own question | Should gapless albums fade? | My answer, recorded as a decision |
| The agents' imagination | Pause mid-fade | A check that reproduces it, or it stays a question |

## 4. Real cases and how I read them

| Case | Signal | How I read it | What I check |
|---|---|---|---|
| A case from the code that the map lacks | Explore finds "no preload", the map has no such link | The map drifted | Add the link with its source (feature-map, record what a fix taught) |
| A number from research | "0 to 12 s in other players" | A range, not a requirement. External text can be wrong or old | Source and date. Claude Code scans each subagent's final report for text imitating its own output, but I still read it |
| Two agents disagree or repeat | Same case twice, or opposite advice | The paths were not independent | Merge step flags conflicts, as in [W3L2 19](../Week3_Lecture_2_SDLC_Development_Environment/19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) |
| The plan grows every round | 3 steps, then plus 3 cases, then plus 2 | Scope creep | Cap the rounds, for example 3 as in `review-loop`, and park cases that have no evidence |
| An invented case | A case with no path, no source and no reproduction | Plausible text, not a finding | Drop it or move it to open questions |
| A case nobody found | The plan is silent on something real | Unknown unknowns | Ask the inversion question "what would make this plan wrong?" and read the tests |
| Agents write the same notes file | Lines overwritten or out of order | A race | One file per agent, the main thread merges |
| A number the agents chose | "Max fade 8 s" appears as fact | A decision hidden as a finding | List decisions apart from facts. Only I set limits |
| A wrong dependency graph | Queue to player is drawn backwards | Wrong build order | Check it against the code before ordering the steps |
| A case with no check | A bullet with no recipe | Prose, not proof | Give it a "How to verify" line in the map, and break it on purpose once ([note 05](05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md)) |
| Cost and slots | Three agents times several rounds | Tokens grow with branches times rounds | Anthropic puts multi-agent use near 15 times a chat ([W3L2 19](../Week3_Lecture_2_SDLC_Development_Environment/19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md)). Claude Code allows at least 20 concurrent subagents by default |
| A small change | One feature, no links | The ceremony costs more than it saves | Use the impact list alone |

## 5. What keeps it under control

| Control | What it prevents |
|---|---|
| One line of evidence per edge case, with a path or a source | Invented cases |
| A "How to verify" recipe per case, seen failing once | Cases that cannot fail |
| A round cap and a stop rule | A plan that never ends |
| Independent agents with different questions | Repeated paths |
| One writer per file | Overwrites |
| A separate list of decisions for me | Numbers decided by agents |
| Short summaries in the main thread, detail in the notes | A full context |
| Record what each fix taught in the map | The same miss next time |

## 6. What the plan holds, and how involved I stay

The lecturer adds three rules. The plan says what must be done and how the result will be proven, not how to do it. It stays short and links to external files for detail. And the feedback loop stays as short as possible until the system can run long tasks without supervision. How much I take part then depends on the feature and on how far I trust the system.

| The plan holds | The plan leaves out |
|---|---|
| The outcome in the user's words | The steps and the code structure |
| The proof: a command, a screenshot, a stored value | How to implement it |
| Edge cases, each with a source and a check | The research itself, which sits in the shared notes |
| Open decisions for me | Numbers the agents chose |

| My trust in the system for this feature | Where I stay involved | Loop |
|---|---|---|
| Low: a new area, a one-way door, no check yet | I approve the plan and read each step | One step |
| Medium: a known area with a working check | I approve the plan and the final proof | One feature |
| High: a verified check and a gate outside the agent | I approve the plan, the gate decides the rest | A long task |

The table is my mapping of the lecturer's idea. The vendor docs agree with its core: Claude "stops when the work looks done", so without a check that returns pass or fail that "makes you the test suite", and with one it "can keep going on its own". Claude Code also offers modes that move the approval point: plan, acceptEdits, auto and bypassPermissions.

## 7. My skills to review and use on real products

| Skill | Role in this loop | What I review before using it |
|---|---|---|
| [feature-map](../.claude/skills/feature-map/SKILL.md) | Build the map, list what a change touches, record what a fix taught | Does the impact list match a real change? Are links sourced? |
| [create-verification-skill](../.claude/skills/create-verification-skill/SKILL.md) | Generate the driver and its proof recipes | The deliberate-break step, reuse of tests, the evidence folder |
| [maintain-verification-skill](../.claude/skills/maintain-verification-skill/SKILL.md) | Keep the map and driver true | The per-feature table and the replay of recorded breaks |
| [review-loop](../.claude/skills/review-loop/README.md) | The round cap and the independent reviewer | Is a cap of three rounds enough? |
| [write-adr](../.claude/skills/write-adr/SKILL.md) | Record a decision the plan surfaces | Is the Confirmation section a real check? |

The map of these notes is in [docs/feature-map](../docs/feature-map/README.md).

## Cautions

- The figure is the lecture's illustration. I found no study that measures this loop.
- Nested subagents are allowed by default up to three layers below the main conversation. That multiplies the cost, so I keep one layer unless a task needs more.
- Claude Code limits and defaults change. The 20-subagent default needs v2.1.217 or later.

## Open questions

- How many rounds does a real change need before the plan stops moving?
- Should the decision list live in the plan or in the feature map?

## Summary

Background agents let the main thread stay short while the plan collects edge cases. Edge cases come from code, outside sources, my questions and the agents' imagination, and only the first three carry evidence by default. I keep control with evidence per case, a verify recipe, a round cap, one writer per file and my own decisions. The plan states what and how it is proven, stays short, and my involvement follows my trust in the check.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The figure shows three background agents, shared notes and a plan that grows to v3 | **Agrees** with the figure | lecture figure | 2026-12-19 |
| 2 | A subagent runs in its own context, tool calls stay out of the main context and a summary returns | **Agrees** | [Claude Code sub-agents](https://code.claude.com/docs/en/sub-agents) | 2026-12-19 |
| 3 | Claude Code scans each subagent's final report and escapes text that imitates its own output | **Agrees** | same page, "Subagent output scanning" | 2026-12-19 |
| 4 | At least 20 subagents run at once by default (v2.1.217 or later), and nesting is allowed up to three layers | **Agrees**, may change | same page | 2026-12-19 |
| 5 | Multi-agent use is near 15 times the tokens of a chat | **Agrees** (read on the primary page: about 15 times the tokens of a chat) | [W3L2 19](../Week3_Lecture_2_SDLC_Development_Environment/19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) | 2026-12-13 |
| 6 | The loop improves plans | **Lecture-specific (opinion).** No measurement found. Verify before presenting | none | 2026-12-19 |
| 7 | The plan states what and how it is proven, stays short, and loops stay short until unsupervised runs are trusted | **Lecture-specific.** Agrees with the vendor advice to give the agent a check that returns pass or fail | [Claude Code best practices](https://code.claude.com/docs/en/best-practices), the lecturer | 2026-12-19 |
| 8 | Claude Code has plan, acceptEdits, auto and bypassPermissions modes | **Agrees** | [CLI reference](https://code.claude.com/docs/en/cli-reference) | 2026-12-19 |
| 9 | Sections 3 to 7 tables | **My own reasoning** | none | 2026-12-19 |

## Sources

- [Claude Code sub-agents](https://code.claude.com/docs/en/sub-agents), [best practices](https://code.claude.com/docs/en/best-practices), the lecture figure, and the notes in the Related line.
