# 07. Research with AI: I go as far as I can still verify, not as far as the agent can reach

> My job moves to the meta level: I do not tell agents what to do, I make sure they know what to do and can do it. For research that means going as far as I can still verify, making the agent restate, teach and recall so I keep my own mental model, and treating a plan as something proven by code, not by prose.

Related: [06 Background agents and edge cases](06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md) · [05 Verification skills: evidence](05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) · [W3L1 01 Coder, engineer, product engineer](../Week3_Lecture_1_Product_Engineering/01_Coder_Engineer_Product_Engineer.md) · [W3L1 03 Risks of delegating work to the agent](../Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md) · [W3L1 10 Mind map and explain it back](../Week3_Lecture_1_Product_Engineering/10_Mind_Map_And_Explain_It_Back.md) · [W3L2 19 Chain, tree and graph of thoughts](../Week3_Lecture_2_SDLC_Development_Environment/19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) · [W3L2 09 Principles and structure](../Week3_Lecture_2_SDLC_Development_Environment/09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) · [08 Product engineer position within the organization](08_Product_Engineer_Position_Within_Organization.md)

Source: the lecture figure and text, Lauren Tan's "The Complete Guide to pstack Pt. 2" (X article, 2026-09-09, text pasted by me, the X page not opened), the pstack repo, Anthropic's study of AI assistance, and the essays in section 5, read 2026-12-19. I ran nothing.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Meta level | Making sure agents know what to do and can do it | Harness engineering | Telling agents each step |
| Edge of what I can verify | The line past which I cannot judge a claim | Verification boundary | The edge of the agent's context |
| Mental model | My compressed picture of how the system works | Domain knowledge | The agent's context window |
| Restate | The agent says the problem back in its own words before acting | Teach-back | A summary of the thread |
| Sign-off | My acceptance that I answer for the result | Approval | Clicking "looks good" |

## 1. The problem

The lecture says engineers still manage architecture, documentation, external services and infrastructure, and agents now do the work. My part is processes, schedules, efficiency, observability, stability and improvement. An agent reads more in a minute than I read in a day. If I accept it all, I own claims I cannot defend. If I accept only what I knew, I waste the agent.

## 2. The figure

![Research phase: six inputs around my competence, an edge of what I can verify, and four checks](img/research-and-exploration.png)

```mermaid
flowchart LR
    C["My competence"] --> R["Reach without AI"]
    R --> E["Explored with AI:<br/>much further than before"]
    E --> V{"Edge of what I can verify"}
    V -->|"inside"| S["Sign off"]
    V -->|"beyond my judgement"| X["Stop: ask, check elsewhere, keep as a question"]
    style V fill:#d44,stroke:#d44,color:#fff
    style S fill:#2a7,stroke:#2a7,color:#fff
```

Six inputs sit around me: conventions, prior decisions, product docs, the codebase map, constraints and the market. Red dots mark where exploration of each ends. For prior decisions and constraints a dotted line continues past the dashed edge, labelled "beyond our judgement" (my reading). The principle: I go as far as I can still verify, not as far as the agent can reach.

| Check before I accept a result | Passes when | Related |
|---|---|---|
| Can I explain it in my own words? | I can explain the result in my own words. The agent's rephrasing matching my intent is not enough | [W3L1 10](../Week3_Lecture_1_Product_Engineering/10_Mind_Map_And_Explain_It_Back.md) |
| Can I name how to check it? | A test, a source or evidence I can open | [05](05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) |
| Do separate explorations agree? | Split, merge and repeat give the same answer | [W3L2 19](../Week3_Lecture_2_SDLC_Development_Environment/19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) |
| Would I sign off on it? | Responsibility stays with me | [W3L1 03](../Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md) |

**Important in the figure:** the edge of what I can verify, not of what the agent reaches. **Not important:** the exact ring sizes.

## 3. How Lauren Tan supervises an agent that knows more than she does

She names two failure modes: the agent does not fully understand intent because it is under-specified, and it lacks context on how to do the work. Her fix is to prime the context, and to draw ideas out of the agent instead of dictating them.

| Technique | What it does | Maps to my check |
|---|---|---|
| Indirect prompt: "read this thread and restate the problem in your own words" | Compresses noise, exposes a misread early, avoids planting my own wrong hypothesis | 1 |
| `/teach`, which runs `/how` and `/why` | Explains what a thing is, how it works and why it is built so, until I understand it | 1 and 4 |
| `/recall` | Rebuilds my recent context from my chat history, so a fresh agent starts well | 3 |
| Tutorial first, using `/technical-writing` and Diátaxis | A concrete target the agent can check its work against | 2 |
| Prototype instead of an abstract plan | The agent answers its own questions with evidence | 2 |
| `/architect` and the arena | Competing designs, cross-judged, thrown away if the code proves them wrong | 3 |

She says she does not review abstract plans adversarially, because agents invent risks that never happen. The guide lists "polishing an abstract plan" as a pitfall, which agrees. She also notes the teaching helps the agent, which often states things without reading the code.

## 4. What the repo and the sources confirm

The skills exist. Their behaviour matches the descriptions only in part (see fact-check rows 4 and 5). For `teach` (it runs `how` and `why`), `how`, `why`, `recall`, `technical-writing` (Diátaxis plus other standards) and the prototype and multi-phase-plan playbooks. The plan playbook says a PR counts as verified only when unit, live and perf boxes are checked. The specifics I could not confirm are in the fact-check.

## 5. What others say

| Source | Position | Meaning for me |
|---|---|---|
| [Datadog](https://www.datadoghq.com/blog/ai/harness-first-agents/) | The bottleneck moved from writing code to trusting what was written | The edge of what I verify is the limit |
| [O'Reilly](https://www.oreilly.com/radar/the-right-amount-of-spec-for-agentic-development/) | Zero spec is costly vibe coding. A small task needs structured intent: goal, examples, non-goals, acceptance criteria | The plan states what and how it is proven |
| [Johnny Butler](https://world.hey.com/johnnybutler/spec-first-ai-is-just-waterfall-with-better-typing-35a91a66) | A heavy upfront spec is waterfall. Prototype, slice, get fast feedback | Agrees with prototyping over abstract plans |
| [Preston-Werner, 2010](https://tom.preston-werner.com/2010/08/23/readme-driven-development.html) | "Until you've written about your software, you have no idea what you'll be coding" | Tutorial first has a long history |
| [Anthropic, 2026](https://www.anthropic.com/research/AI-assistance-coding-skills) | 52 engineers learning a library: AI group 50% on a quiz, hand-coders 67% (d 0.738, p = 0.01), about two minutes faster, not significant. Largest gap on debugging. Those who asked for explanations kept more | Delegating understanding shrinks my ability to check. One library, short task, small sample |

The sources disagree on how much spec is right. They agree on a proof for each task and a bottleneck at verification.

## 6. How I check a claim for each input

These checks are my design.

| Input | How I check |
|---|---|
| Conventions | Open the file or rule the agent cites |
| Prior decisions | Open the decision record and read its status |
| Product docs | Open the document, not the summary |
| Codebase map | Follow a path and line, or run the search myself |
| Constraints | Name who owns it and where it is written |
| Market | Open the source and read its date. Until then it stays unverified |

A claim I cannot check goes into the plan as an open question. This is the rule behind the sourced links in the [feature map](../docs/feature-map/README.md).

## Cautions

- The figure and the guide are not measurements. I found no study of the principle, and no independent review of pstack's outcomes.
- Lauren Tan's own figures (2,000 PRs a month, 2,462 in August) are her claims.
- Separate explorations that read the same wrong source agree.
- The trial measures learning a library, not research quality.

## Summary

I let the agent explore as far as I can explain, check and sign for the result. I ask it to restate, teach and recall so my model stays mine. I prove a plan with prototypes and checks, not with long prose. Past my edge, a claim stays a question.

## Open questions

- How do I notice the edge moving inward before a bad decision shows it?
- Which of the six inputs do I verify least?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The figure shows six inputs, an edge, four checks and the principle | **Agrees** | lecture figure | 2026-12-19 |
| 2 | AI group 50% against 67%, about two minutes faster, largest gap on debugging | **Agrees** | [Anthropic](https://www.anthropic.com/research/AI-assistance-coding-skills), [arXiv 2601.20245](https://arxiv.org/abs/2601.20245) | 2026-12-19 |
| 3 | `/teach` runs `/how` and `/why` | **Agrees** | [teach SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/teach/SKILL.md) | 2026-12-19 |
| 4 | `/why` queries Git, Linear, Notion, Slack, Datadog, Sentry and a warehouse in parallel | **Unverified.** The skill file names commits and PR discussions and "other sources if the trail is thin", with no named tools. Verify before presenting | [why SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/why/SKILL.md) | 2026-12-19 |
| 5 | `/architect` has five phases with parallel runners, a cross-judge and a scrap step | **Differs.** The skill file sketches two shapes and points to the arena for a large design. The arena skill was not read for this note | [architect SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/architect/SKILL.md) | 2026-12-19 |
| 6 | 23 playbooks as of 0.15.0 | **Differs.** 22 playbook files at version 0.15.51 | [playbooks](https://github.com/cursor/plugins/tree/main/pstack/skills/poteto-mode/playbooks) | 2026-12-19 |
| 7 | An automated script validates every plan | **Unverified.** The plan playbook describes boxes for unit, live and perf checks and lists no validating script | [multi-phase-plan](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/multi-phase-plan.md) | 2026-12-19 |
| 8 | Diátaxis has four modes: tutorial, how-to, reference, explanation | **Agrees** | [diataxis.fr](https://diataxis.fr/) | 2026-12-19 |
| 9 | 2,000 PRs a month, 2,462 in August | **Unverified.** Author's claim | pasted article | 2026-12-19 |
| 10 | Prototyping beats abstract plans | **Lecture-specific and the author's opinion.** Essays agree and disagree. No controlled study found | section 5 | 2026-12-19 |

## Sources

- My own reasoning, not a sourced claim: Section 6.

- Lauren Tan, "The Complete Guide to pstack Pt. 2" (pasted), the [pstack repo](https://github.com/cursor/plugins/tree/main/pstack), [Diátaxis](https://diataxis.fr/), the essays and studies linked in section 5, the lecture figure and text.
