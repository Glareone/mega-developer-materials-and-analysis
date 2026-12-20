# 02. PR review skill blueprint: fixed steps go into code, the skill stays small, it must actually run, and I measure with and without

> Six levers improve a skill: keep it focused, move fixed steps into code (Stripe's blueprint), compile the procedure into a harness, make sure the model invokes it, give it live state, and compare runs with and without it. Each has evidence from 2026 sources, and each connects to notes I already have.

Related: [01 PR review deterministic skills](01_PR_Review_Deterministic_Skills.md) · [Lecture 2: 5 Skills](../Lecture_2_Context_Agents_md_Skills_Tools/5_skills.md) · [Lecture 2: 7 Skill shaper](../Lecture_2_Context_Agents_md_Skills_Tools/7_skill_shaper_how_to_improve_skills.md) · [W2 L1 02 Rethinking the skills](../Week2_Lecture_1_Agent_Primitives/02_Rethinking_The_Skills.md) · [W2 L2 14 Execution flows](../Week2_Lecture_2_Building_an_Agent/14_Execution_Flows_Skill_Tool_Or_Workflow.md) · [Lecture 3: 13 Knowledge skill anatomy](../Lecture_3_Simplify_Codebase_&_Knowledge_Base/13_Knowledge_Skill_Anatomy.md) · [Lecture 4: 18 Sharing approved skills](../Lecture_4_Harness/18_Sharing_Approved_Skills_AI_Marketplace.md) · [Lecture 5: 01 Skill or agent](../Lecture_5_Workflows_not_tool_sets/01_Skill_Or_Agent_For_Explore_Loops.md) · [Lecture 5: 04 Executable Markdown](../Lecture_5_Workflows_not_tool_sets/04_Executable_Markdown_Skills_As_Programs.md) · [Lecture 5: 08 Skills as building blocks](../Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md) · [W3L2 11 Anatomy skill](../Week3_Lecture_2_SDLC_Development_Environment/11_Anatomy_Skill_Draws_An_Idea_As_A_Working_Machine_At_A_High_Cost.md) · [04 Verification skills](04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [W3L3 08 Product engineer position within the organization](08_Product_Engineer_Position_Within_Organization.md) · [W3L3 05 Verification skills](05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) · [W3 L4 04 The system-diff skill](../Week3_Lecture_4_Verify_Outcome/04_System_Diff_Skill.md)

Source: Stripe's Minions post, Vercel's skills eval, the Claude Code skills docs, the abstracts of SkillsBench, AIP and SIGIL, read 2026-12-14, and the notes linked above. I ran nothing.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Blueprint | A workflow defined in code whose nodes are either deterministic code or an agent loop | Hybrid workflow | A prompt template |
| Skill compilation | Turning a written skill into an executable graph or harness | Skill to workflow | Minifying a file |
| Invocation | The model deciding to load and use a skill | Triggering | Installing a skill |
| Adherence | Whether the run followed the procedure the skill prescribes | Compliance | Task success |
| Paired evaluation | The same tasks run with and without the skill | A/B test | A single run |
| Dynamic context injection | A command in the skill that runs before the model reads it, so output replaces the line | Preprocessing | A tool call |

## 1. The problem

My repo has many notes on writing skills. I want one place that says which levers improve a skill I already have, what evidence backs each, and where my earlier notes cover it.

## 2. The six levers

| # | Lever | Evidence | Where I already cover it |
|---|---|---|---|
| 1 | Keep it focused. Short description, a router, few modules | SkillsBench: skills with at most three modules beat larger bundles | [W2 L1 02](../Week2_Lecture_1_Agent_Primitives/02_Rethinking_The_Skills.md), [Lecture 5: 08](../Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md) |
| 2 | Move fixed steps into code. Judgment stays in text | Stripe blueprints: linters and pushes run no LLM. Anthropic: scripts run without loading code into context | [W2 L2 14](../Week2_Lecture_2_Building_an_Agent/14_Execution_Flows_Skill_Tool_Or_Workflow.md), [Lecture 5: 04](../Lecture_5_Workflows_not_tool_sets/04_Executable_Markdown_Skills_As_Programs.md), [01](01_PR_Review_Deterministic_Skills.md) |
| 3 | Compile the whole procedure | AIP: 53% to 67% pass rate on 27 tasks. SIGIL: up to 100% adherence against 26.2 to 54.0% | New here |
| 4 | Make it run. An explicit rule, a command or a hook | Vercel: skill never invoked in 56% of cases, no gain over baseline. An explicit instruction raised invocation to 95%+ and the pass rate from 53% to 79% | [Lecture 2: 7](../Lecture_2_Context_Agents_md_Skills_Tools/7_skill_shaper_how_to_improve_skills.md) covers triggers |
| 5 | Inject live state with a command line in the skill | Claude Code docs: the command runs before the model sees the skill | New here |
| 6 | Measure paired, with and without the skill | SkillsBench: 33.9% to 50.5% across 18 configurations, with deterministic verifiers | [Lecture 2: 7](../Lecture_2_Context_Agents_md_Skills_Tools/7_skill_shaper_how_to_improve_skills.md) evals, [W2 L1 16](../Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md) |

## 3. The blueprint

Stripe's words: a blueprint "is like a collection of agent skills interwoven with deterministic code". The agent nodes get wide latitude. The code nodes guarantee that certain subtasks always happen.

```mermaid
flowchart LR
    I["Implement task<br/>agent node"] --> L["Run linters<br/>code node"]
    L --> P["Push changes<br/>code node"]
    P --> C{"CI green?"}
    C -->|"no, first failure"| F["Fix CI failures<br/>agent node"]
    F --> L
    C -->|"no, second failure"| H["Back to a human"]
    C -->|"yes"| D["Done"]
    style L fill:#2a7,stroke:#2a7,color:#fff
    style P fill:#2a7,stroke:#2a7,color:#fff
    style I fill:#d44,stroke:#d44,color:#fff
    style F fill:#d44,stroke:#d44,color:#fff
```

Stripe says writing code for small, anticipated decisions, such as "always lint changes at the end of a run", saves tokens and CI cost and leaves the agent fewer chances to go wrong.

## 4. A worked example from my skills

| Skill | Fixed step now in prose | Lever |
|---|---|---|
| `write-adr` | "Confirmation is always present" | 2: a check script that fails an ADR without the section |
| `review-loop` | Round cap and no merge | 2 and 4: a script plus a hook or explicit command |
| Any skill I copy in | Unknown | 6: run five cases with and without before I trust it |

These rows are my proposal. I did not build any of them.

## Cautions

- AIP and SIGIL numbers are the authors' own, on their task sets, with no replication. SIGIL's 11 skills are compliance-critical, so gains may be smaller for open-ended skills.
- Vercel's result is for one task family and one model setup. It shows the risk, not the rate.
- A script is code to read before I run it, and this repo asks for my yes first.
- Compiling a skill removes the model's room to improve on it. That is the point for compliance steps and a cost for exploratory ones.

## Summary

I improve a skill by narrowing it, moving fixed steps into code, making sure it runs, and measuring with and without it. A blueprint interleaves code nodes and agent nodes, and recent papers compile whole skills into harnesses. The evidence is early, so I test on my own skills first.

## Open questions

- Which of my skills have a step that must always happen?
- Does a paired run on `review-loop` show any gain from the skill?
- Where is the line between a skill that should stay prose and one that should become a blueprint?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Focused skills with at most three modules beat larger bundles, and skills lift the average pass rate from 33.9% to 50.5% | **Agrees** (abstract) | [SkillsBench](https://arxiv.org/abs/2602.12670) | 2026-12-14 |
| 2 | A blueprint mixes deterministic nodes and agent nodes, and CI runs once or twice | **Agrees** | [Stripe](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) | 2026-12-14 |
| 3 | Compiling skills raises pass rate and adherence | **Agrees** with the abstracts. Authors' results | [AIP](https://arxiv.org/abs/2606.04781), [SIGIL](https://arxiv.org/abs/2607.27309) | 2026-12-14 |
| 4 | The skill was never invoked in 56% of cases, and an explicit instruction raised the pass rate to 79% | **Agrees**. Vendor eval, one task family | [Vercel](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals) | 2026-12-14 |
| 5 | A command in a skill runs before the model reads it | **Agrees** | [Claude Code skills](https://code.claude.com/docs/en/skills) | 2026-12-14 |

## Sources

- My own reasoning, not a sourced claim: The worked example for my skills.

- [Stripe Minions, part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2), [Vercel](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals), [Claude Code skills](https://code.claude.com/docs/en/skills), [SkillsBench](https://arxiv.org/abs/2602.12670), [AIP](https://arxiv.org/abs/2606.04781), [SIGIL](https://arxiv.org/abs/2607.27309)
- Sections 2 (the grouping) and 4 are my own reasoning.
