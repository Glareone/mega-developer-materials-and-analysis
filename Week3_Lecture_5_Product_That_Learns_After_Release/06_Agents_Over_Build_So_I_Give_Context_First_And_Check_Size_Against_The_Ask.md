# 6. Agents over-build when they lack context, so I give them the why first and check the size of the change against the ask before and after the code

> My agent's code works but is bloated: some parts exist "because we can", others because the agent did not know what was already there. Studies show the pattern is common. A short minimal-change prompt helps on average, and the lasting fix is a plan check before the code, a tripwire during it and a size check at review, all fed with the decisions behind the code.

Related: [05 When the agent stops](05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md) · [07 Returning signal](07_Returning_Signal_Reopens_The_Fix_And_I_Link_Fixes_To_Find_The_Root_Cause.md) · [02 Weekly night run](02_Weekly_Night_Run_Proposes_What_To_Delete.md) · [W3 L3 03 Several reviewers](../Week3_Lecture_3_AI_Native_Product_development/03_Several_Reviewers_Find_Different_Things_Up_To_A_Point.md) · [W3 L3 04 Feature map](../Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [Reminder: a simplicity check in my workflow](../notes_for_later_use/2026-12-27-add-a-simplicity-check-to-my-agent-workflow-s03e05-note-06.md)

Source: the S03E05 lesson, section "Synthesis" (root causes, over- and under-engineering, agents overriding each other). Two arXiv papers and Anthropic's prompting guide read 2026-12-27. Reviewer prompts are practitioner material.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Over-engineering | A change larger or wider than the ask needs | Scope creep, gold plating | A thorough fix |
| Creep ratio (the paper's Over-Engineering Score, OES) | The agent's changed lines divided by the reference fix's changed lines | Size ratio | A correctness score |
| Creep | Changed lines in files the reference fix did not touch | Out-of-scope change | A related refactor I asked for |
| Tripwire | A deterministic check during the work that stops it when the diff leaves the plan | Guardrail | A review at the end |
| Decision record | A short note saying why a change was made | ADR | A commit message |

## 1. The problem

On hard tasks my agent produces something that works and is larger than it should be. When I ask why, the answers are "because we can" or "I did not know that was there". I want it to build less, and I want the agent to know the context that explains why existing code looks the way it does.

## 2. Two sources of bloat

| Source | What it looks like | What the research measured |
|---|---|---|
| Doing more than asked ("because we can") | Unrequested tests, defensive checks, docs, wider fixes | Of 681 extra hunks, shares of labels: unsolicited tests 32.7%, scope expansion 17.3%, defensive code 10.8%, documentation 7.5% |
| Missing context ("I did not know") | A second way of doing what the code already does, or a fix in the wrong place | Rewriting (a different algorithm than the reference) 29.0% of labels |

The lesson adds that agents also oversimplify and miss edge cases, and that several agents override each other when nothing records why a change was made.

## 3. What the studies and vendors say

| Source | Finding | Weight |
|---|---|---|
| [Don't Over-Engineer It](https://arxiv.org/abs/2612.04613) | On 6,790 agent patches from 14 agents, the median size was 0.67 to 8.20 times the reference fix. Patches of 1 to 1.5 times resolved 59.6%, and those above 10 times 34.8% | Workshop preprint, observational, one run per cell, SWE-bench setup |
| Same paper, the prompt | A short minimal-change prompt cut the size by 40% on average (13 of 14 models). Resolution did not change in aggregate, yet GPT-5.4 lost 7.6 points and Sonnet 4.6 gained 6.4. Without test files the cut is 14% | Same |
| [SlopCodeBench](https://arxiv.org/abs/2603.24755) | Agent code was 2.3 times more verbose and 2.0 times more eroded than 473 open-source repos, and erosion rose in 77% of trajectories. Quality guidance cut the start by up to a third but not the decline | Preprint, 15 agents |
| [Anthropic prompting guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | Opus 4.5 and 4.6 tend to add files, abstractions and unrequested flexibility, and the guide offers a prompt that starts "Avoid over-engineering" | Vendor, partly read through a summary |

So a prompt helps at the start and does not stop drift over time. The check has to sit in the workflow.

## 4. Where the simplicity check goes

```mermaid
flowchart LR
    C["Context first:<br/>earlier issues, decisions,<br/>feature map"] --> P["Plan with a scope challenge<br/>and a NOT in scope list"]
    P --> R{"Plan review:<br/>bigger than the ask?"}
    R -->|"yes"| P
    R -->|"no"| I["Implement"]
    I --> T{"Tripwire: files or lines<br/>outside the plan?"}
    T -->|"yes"| S["Stop and ask me"]
    T -->|"no"| V["Review: size against the ask"]
    V --> G["Quality gate by R level"]
    style T fill:#d44,stroke:#d44,color:#fff
    style C fill:#2a7,stroke:#2a7,color:#fff
```

| Stage | Check | Source |
|---|---|---|
| Before the code | Ask what existing code already solves it and what the minimum set of changes is. Treat more than 8 files or more than 2 new classes as a smell. The plan lists what is not in scope | A practitioner's plan-review skill, untested |
| Before the code | A plan reviewer says first if the plan is larger than the request. It blocks only on rules the project already states, and anything it adds is advice | Reviewer prompts from agent packages, untested |
| During | A tripwire compares the diff with the plan: files not named, new dependencies, new abstractions. It stops the run and asks me | My idea, no study found |
| At review | Size against the ask, the creep ratio and the extras listed in section 2 | Adapted from the paper's metrics |
| Weekly | The deletion run in [02](02_Weekly_Night_Run_Proposes_What_To_Delete.md) proposes deletions for me to review and merge | Note 02 |

Without a reference fix I use the plan as the yardstick: changed lines in files the plan did not name, divided by the lines it planned. This is my adaptation of the paper's creep measure.

## 5. Context first

The lesson's root-cause slide shows the agent digging through earlier issues, recorded decisions and product context to find one cause behind two symptoms, and waiting for approval before fixing at the root. To avoid "I did not know", the agent gets before it plans:
- the earlier issues and decisions touching the same area, and the feature map for what depends on it;
- the question "what existing code already does this?";
- a decision record written in the same pull request as each change, so the next agent sees why the code is as it is.

## 6. The cheap first layer, and its limit

The paper's prompt, prepended to the system prompt: "Make the MINIMAL change needed to solve the problem. Do not add tests, documentation, type annotations, error handling, or refactoring unless explicitly requested. Your patch should modify as few lines as possible while correctly resolving the issue." The authors tested it with an agent that could not run tests. In a setup where agents run tests they suggest "do not commit unrequested tests" instead, which they did not test.

## Cautions

- **Minimal is not correct.** The acceptance criteria stay as the floor, and the lesson warns that oversimplifying misses edge cases.
- **A prompt can cost correctness on some models.** I run it on ten of my tasks before I keep it.
- **The reviewer can over-build too.** Its blocking findings need an existing rule, and it has a cap.
- **The research is thin.** Nothing I found tests a verifier that intervenes during the work.

## Summary

Agents over-build and lack context, so I give the why first, check the plan against the ask, trip a wire when the diff leaves the plan, and review size at the end.

## Open questions

- Which tripwire is cheap enough to run on every task: files named, new dependencies, or lines outside the plan?
- Where do decision records live so that an agent finds them before it plans?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Agent patches are often far larger than the reference, and 1 to 1.5 times resolves best | **Agrees**: a workshop preprint, observational, authors call the zone motivation, not causal | [arXiv 2612.04613](https://arxiv.org/abs/2612.04613) | 2026-12-27 |
| 2 | A short minimal-change prompt cuts size by 40% with no aggregate resolution change | **Agrees**: per-model effects go both ways | same | 2026-12-27 |
| 3 | Agent code is 2.3 times more verbose and degrades over iterations | **Agrees**: abstract | [arXiv 2603.24755](https://arxiv.org/abs/2603.24755) | 2026-12-27 |
| 4 | Opus 4.5 and 4.6 tend to over-engineer, and the guide offers a prompt | **Agrees in part**: the passage came through a summary of the page. Verify before presenting | [Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | 2026-12-27 |
| 5 | A scope challenge and a NOT in scope list at plan review reduce bloat | **Unverified**: practitioner prompts, no measurement | [plan-exit-review skill](https://gist.github.com/garrytan/001f9074cab1a8f545ebecbc73a813df) | 2026-12-27 |
| 6 | A mid-task verifier reduces over-engineering | **Unverified**: I found no study | | 2026-12-27 |
| 7 | Agents over- and under-engineer, and override each other without a recorded why | **Lecture-specific** | S03E05 lesson | 2026-12-27 |

## Sources

- S03E05 lesson, "Synthesis". arXiv [2612.04613](https://arxiv.org/abs/2612.04613), [2603.24755](https://arxiv.org/abs/2603.24755).
- [Anthropic prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), [plan-exit-review skill](https://gist.github.com/garrytan/001f9074cab1a8f545ebecbc73a813df).
- Sections 4 and 5 are my own reasoning.
