# 01. PR review deterministic skills: a script runs the steps and prints the next instruction

> A deterministic skill is a short `SKILL.md` that calls a script. The script walks fixed stages like a state machine, checks the real state, and prints only the instruction for the current stage. The code guarantees order and checks, and the model keeps only the judgment between stages.

Related: [W3L2 05 Enforcement has levels](../Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) · [W3L2 04 Done is a claim](../Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [Lecture 5, 11 Reviewer agent and revision loop](../Lecture_5_Workflows_not_tool_sets/11_Reviewer_Agent_And_Revision_Loop.md) · [review-loop skill](../.claude/skills/review-loop/README.md) · [03 Several reviewers](03_Several_Reviewers_Find_Different_Things_Up_To_A_Point.md) · [02 PR review skill blueprint](02_PR_Review_Skill_Blueprint.md) · [W3L3 08 Product engineer position within the organization](08_Product_Engineer_Position_Within_Organization.md) · [W3L3 04 Verification skills](04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [W3 L4 05 The quality gate by R level](../Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md)

Source: the S03E03 transcript, the part on step two (the pull request flow). Anthropic's skills post and docs, the Claude Code skills and hooks guides, LangChain's workflow guide, Stripe's Minions post, GitHub's Agentic Workflows docs, Vercel's skills eval and three arXiv abstracts, all read 2026-12-14. I ran nothing.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Deterministic skill | A skill whose steps run as code, so the same input gives the same steps | Scripted skill | A skill that only asks the model to follow steps |
| State machine | Fixed stages, with a rule for moving from one to the next | Workflow graph | A free agent loop |
| Progressive disclosure | The agent gets each piece of context only when it needs it | Staged loading | Hiding information from the user |
| Hook | A shell command that Claude Code runs at a lifecycle point | Event handler | A skill |
| Workflow | A predetermined code path in a set order | Pipeline | An agent |
| Risk policy | A rule that says which changes may merge alone | Merge gate | A reviewer's opinion |

## 1. The problem

A skill written as prose depends on the model reading all steps and following them in order, on every run. I want to know what it means to make a skill deterministic, what that guarantees, and what it does not.

## 2. What the speaker does

The speaker's skill for shipping a pull request (PR) is very short. It tells the agent to run one `npx` command from his own package. Each run of the command moves one stage forward and prints what to do next.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Reviewing: mark ready, AI reviewers start
    Reviewing --> Reviewing: fix comments, CI reruns
    Reviewing --> Merge: CI and reviewers green, and low or medium risk or human says yes
    Merge --> Deploy: merged
    Deploy --> Verify: watch the workflow
    Verify --> Report: health endpoint is up
    Report --> [*]: refile friction, post to chat
```

The speaker, in his words: "it's effectively a state machine inside a deterministic code, but every step gives it the necessary context that it needs." He also says to turn skills into deterministic code to save tokens, to be more reliable and repeatable, and to keep it portable across agents.

| Stage | What the code does | What stays with the model |
|---|---|---|
| Ready | Moves the PR out of draft | Nothing |
| Review loop | Checks CI and reviewer status | Fixing each comment |
| Merge | Applies the low, medium or high risk policy | Classifying the risk |
| Deploy | Watches the run and the health endpoint | Deciding what to do if it fails |

## 3. What "deterministic" guarantees

The script is deterministic once it runs. Whether it runs is still the model's choice, unless a hook forces it.

| Layer | Who guarantees it | Source |
|---|---|---|
| Steps written in `SKILL.md` | The model reads and follows them, or does not | [Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview.md) |
| A bundled script | Code. Claude runs it through bash and only its output enters the context | same page |
| A hook | The harness: certain actions always happen, not by the model's choice | [Hooks guide](https://code.claude.com/docs/en/hooks-guide) |

Anthropic gives two reasons for scripts: sorting by generating tokens costs far more than running the algorithm, and "many applications require the deterministic reliability that only code can provide" ([Anthropic engineering post](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)). LangChain draws the same line: workflows have predetermined code paths, agents define their own process ([LangGraph guide](https://docs.langchain.com/oss/python/langgraph/workflows-agents.md)). So this skill is a workflow wrapped around an agent, which fits the levels of [W3L2 05](../Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md).

## 4. The context benefit

Each run prints only the current stage, so the model never reads the plan for a merge it will not reach. The speaker's example is a PR that ends up closed: the merge instructions never enter the context.

```mermaid
flowchart LR
    B["Bad: SKILL.md lists 12 steps.<br/>The model holds all 12 and may skip one"]
    G["Good: SKILL.md says run the ship command.<br/>It prints stage 3 of 7, what was checked<br/>and the one thing to do next"]
    style B fill:#d44,stroke:#d44,color:#fff
    style G fill:#2a7,stroke:#2a7,color:#fff
```

## 5. What the industry says and does

| Who | What they do or find | Source |
|---|---|---|
| Stripe | Minions run on "blueprints": workflows defined in code where each node is either deterministic code or an agent loop. "Run configured linters" and "Push changes" call no LLM. CI runs once or twice, then the branch goes back to a human. "Putting LLMs into contained boxes compounds into system-wide reliability upside" | [Stripe](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) |
| GitHub | Agentic Workflows: Markdown with YAML frontmatter compiled to Actions. Read-only by default, and writes only through declared safe outputs, so the agent holds no direct write access. Public preview | [GitHub](https://github.github.com/gh-aw/introduction/overview/) |
| Claude Code | A skill line written as `!` plus a command runs before the model sees the skill, so live state arrives as text. `disable-model-invocation: true` stops the model from starting a skill itself | [Skills docs](https://code.claude.com/docs/en/skills) |
| Vercel | In an eval, the skill was never invoked in 56% of cases and the pass rate equalled the no-docs baseline (53%) | [Vercel](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals) |
| Research | SkillsBench: curated skills lift the pass rate from 33.9% to 50.5%, and skills with at most three modules beat larger bundles. AIP compiles skills into a graph of scripts: 53% to 67% pass rate on 27 tasks. SIGIL compiles a skill into a harness: up to 100% adherence against 26.2 to 54.0% for direct execution, with 21 to 45% fewer tokens on three of four models | [SkillsBench](https://arxiv.org/abs/2602.12670), [AIP](https://arxiv.org/abs/2606.04781), [SIGIL](https://arxiv.org/abs/2607.27309) |

The speaker stops at "a script prints the next step". Stripe and the compilers go further: the procedure itself is code, and the model is called only for the nodes that need judgment. Vercel's result is the reason a hook or an explicit slash command matters, because a skill the model may skip can be skipped. The AIP and SIGIL numbers are the authors' own, on their own task sets.

## 6. How I would use it

My proposal for the `review-loop` skill, which today holds its steps in prose: a small script that reads `gh` state, prints the current stage and the next instruction, and returns a non-zero exit code when a check fails. The hard rules live in the script: the round cap and no merge. The model keeps what needs judgment: reading the reviewer's findings and deciding what is a real problem. A hook makes sure it runs. A `/ship` command with model invocation disabled only controls who starts the skill: the model still has to call the script. A line in the skill that starts with `!` runs the command before the model sees the skill, so that is the call that does not depend on the model. `review-loop` allows three rounds per loop, while Stripe stops after one or two, so I compare the two on my own PRs.

## Cautions

- A script is code I must read before I run it. This repo requires my yes before any execution.
- A script that merges on its own needs an explicit risk policy and a human gate on high risk.
- Script output enters the model's context. If it prints PR comments, those are untrusted text.
- The AIP and SIGIL gains come from the papers' authors, not from replications.
- The speaker's package is his own. I did not read its code, so I do not know what it does beyond his description.

## Summary

Deterministic means the order and the checks live in code, and the model is called for judgment. One short skill calls a script, and the script prints the next stage. A hook, or a `!` command line that runs before the model sees the skill, is what guarantees the script is called. Stripe and recent papers go further and make the whole procedure code.

## Open questions

- Which of my skills have steps that must happen in order every time?
- Do I want the script to call `gh` directly, or a thin wrapper I can test?
- Which stage needs a hook so it cannot be skipped?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Skill scripts run through bash, their code stays out of the context, and only output enters it | **Agrees** | [Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview.md) | 2026-12-14 |
| 2 | Code is deterministic, so the workflow is consistent and repeatable | **Agrees** | [Anthropic engineering post](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) | 2026-12-14 |
| 3 | A hook makes certain actions always happen, not by the model's choice | **Agrees** | [Hooks guide](https://code.claude.com/docs/en/hooks-guide) | 2026-12-14 |
| 4 | Workflows have predetermined code paths and agents choose their own | **Agrees** | [LangGraph guide](https://docs.langchain.com/oss/python/langgraph/workflows-agents.md) | 2026-12-14 |
| 5 | Turning skills into deterministic code saves tokens and is more reliable | **Lecture-specific (opinion)**. The speaker gives no measurement | the transcript | 2026-12-14 |
| 6 | The speaker's `ship` package does what he describes | **Unverified**. I did not read the package. Verify before presenting | the transcript | 2026-12-14 |
| 7 | Stripe mixes deterministic nodes and agent nodes in code, and caps CI at one or two rounds | **Agrees** | [Stripe](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) | 2026-12-14 |
| 8 | A skill the model may skip is a risk | **Agrees**. 56% never invoked in one vendor eval | [Vercel](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals) | 2026-12-14 |
| 9 | Compiling skills into scripts or harnesses improves adherence | **Agrees** with the abstracts. Authors' own results, no replication | [AIP](https://arxiv.org/abs/2606.04781), [SIGIL](https://arxiv.org/abs/2607.27309) | 2026-12-14 |

## Sources

- My own reasoning, not a sourced claim: The proposed script and hook for `review-loop`.

- [Anthropic engineering post on Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills), [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview.md), [Claude Code hooks guide](https://code.claude.com/docs/en/hooks-guide), [LangGraph workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents.md), [Stripe Minions](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2), [GitHub Agentic Workflows](https://github.github.com/gh-aw/introduction/overview/), [Claude Code skills](https://code.claude.com/docs/en/skills), [Vercel](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals), [SkillsBench](https://arxiv.org/abs/2602.12670), the S03E03 transcript
- Section 6 is my own reasoning.
