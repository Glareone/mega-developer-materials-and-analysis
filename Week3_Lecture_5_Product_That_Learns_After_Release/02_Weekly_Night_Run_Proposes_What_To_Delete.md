# 2. A weekly night run proposes what to delete, an analyzer finds it, and I decide in the morning

> Agents add far more than they remove, so I schedule a cloud run that finds deletable code with a deterministic analyzer, sorts it into simplify tests, simplify logic and reorganize, and leaves small proposals for me. It never merges. The sources show it works at Uber's scale and fails often at GitHub's, so the safety rules matter more than the schedule.

Related: [01 Friction loop](01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [06 Agents over-build](06_Agents_Over_Build_So_I_Give_Context_First_And_Check_Size_Against_The_Ask.md) · [W3 L3 08 Product engineer position](../Week3_Lecture_3_AI_Native_Product_development/08_Product_Engineer_Position_Within_Organization.md) · [W3 L3 09 Cloud agents](../Week3_Lecture_3_AI_Native_Product_development/09_Cloud_Agents.md) · [W3 L2 06 PR template asks for cleanup](../Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [W3 L4 03 AI Working Guide and trust](../Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md) · [W3 L4 05 Quality gate by R level](../Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) · [Lecture 4: 10 Automation](../Lecture_4_Harness/10_Automation_Repository_Agents.md) · [W3 L5 03 Signals](03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md)

Source: the S03E05 lesson ("deleting is just as important as adding"), Claude Code scheduled-task docs read in full, the Codex automations page (a model summary of it), LangSmith cron and Pi scheduler results from search summaries, the GitHub Agentic Workflows dead-code post, Uber's AutoClean post and four arXiv abstracts. Checked 2026-12-27.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Deletion run | A scheduled agent run whose job is to remove or simplify, not to add | Dead code removal agent (GitHub), AutoClean (Uber) | A refactor I do by hand |
| Analyzer | A deterministic tool that finds candidates: unreachable code, stale flags, duplicates | Static analysis | The agent's own judgment |
| Proposal | A small PR or a report entry with the evidence, never a merge | Draft PR | A decision |
| Leftover | Code kept only because something else has not finished | Cruft ([Kody cleanup](https://github.com/kody-hq/kody/blob/main/docs/contributing/cleanup-after-migrations.md)) | Code nobody has read yet |

## 1. The problem

An agent adds code to make a task pass and rarely removes any. Nothing in my loop rewards deleting, so the repo only grows and agents then struggle to navigate it. I want a regular, cheap, reviewed pass that removes, with me deciding.

## 2. Why code piles up

| Source | What it reports | Weight |
|---|---|---|
| [arXiv 2602.17091](https://arxiv.org/abs/2602.17091) | "A notable portion" of AI-generated code is deleted during review. A model predicts which methods, AUC 87.1% | MSR '26 paper. Dataset AIDev, 33,596 agent PRs. Analyzed: 1,664 merged Python PRs from 197 projects |
| [OpenAI](https://openai.com/index/harness-engineering/) | A team spent every Friday (20% of the week) cleaning "AI slop", then encoded golden principles and ran background cleanup agents | One team's account |
| [GitClear](https://www.gitclear.com/write_only_mode_ai_research) | Copy-pasted lines rose from 8.3% to 12.3% of changes (2021 to 2024), and moved lines fell from 25% to under 10% | A vendor, from a search summary |

## 3. The weekly loop

```mermaid
flowchart LR
    T["Weekly trigger,<br/>at night"] --> A["Analyzers find candidates:<br/>dead code, stale flags,<br/>duplicates, weak tests"]
    A --> C["Agent sorts them:<br/>tests, logic, reorganize"]
    C --> P["Small proposals<br/>with evidence"]
    P --> M["Morning: I decide"]
    M -->|"approve"| G["Quality gate<br/>by R level"]
    G --> D["Merge by me"]
    D --> R["Measure: lines, flags,<br/>run cost, reverts"]
    M -->|"reject"| L["Record why,<br/>so it is not proposed again"]
    style M fill:#d44,stroke:#d44,color:#fff
    style G fill:#2a7,stroke:#2a7,color:#fff
```

## 4. Three kinds of proposal

| Kind | The agent proposes | Evidence before I approve | Risk |
|---|---|---|---|
| Simplify tests | Remove duplicate or weak tests, merge near-identical ones | A mutation check shows no loss of detected faults. Uber's own failure case was an agent deleting a test for behavior that should stay | High: tests are the proof |
| Simplify logic | Remove dead branches, unused flags and helpers | An analyzer lists them, the build and tests pass, the diff has deletions only (Uber's "no additions" check) | Low to medium |
| Reorganize to allow deletion | A plan, not code: which module split lets old methods go | I approve the plan, then a separate PR does it | Medium to high (R3) |

SmellBench reports that the best agent reached only a smell-elimination score of 50.34 (the abstract gives no unit), because agents see local smells and miss cross-file structure. So reorganizing stays a plan for me.

## 5. What makes a run safe

| Rule | Source |
|---|---|
| A deterministic analyzer finds candidates, the agent only judges them. DCE-LLM uses a small model to locate and an LLM to explain, over 94% F1 on its benchmark | [gh-aw](https://github.github.com/gh-aw/blog/2026-09-07-agent-of-the-day/), [DCE-LLM](https://arxiv.org/abs/2506.11076) |
| Fixers are scoped: a test fixer edits only test files. Four property checks reject a diff before a person sees it: no additions, semantics kept, no intent drift, no agent artifacts | [Uber](https://www.uber.com/nl/en/blog/ai-code-cleanup/) |
| The run declines when the analyzer output is messy, and lists a verification checklist in the PR | gh-aw |
| Small diffs: the example PR had 10 additions and 34 deletions in 4 files | gh-aw |
| No data drops, auth or token purges: one-way doors keep a person | [Kody cleanup](https://github.com/kody-hq/kody/blob/main/docs/principles/cleanup.md) |
| Pushes go to a `claude/` branch, and branch protection decides what it can touch | [Claude Code docs](https://code.claude.com/docs/en/routines) |
| Remove connectors the task does not need. The run acts as me | same |

## 6. Where to run it

| Runner | Fit | Limits I found |
|---|---|---|
| Claude Code cloud scheduled task | Weekly preset or a custom cron (UTC), clones the repo each run, works while my laptop is off | Research preview. Fresh clone each run, .NET not preinstalled, setup script cached about two days. No run more often than hourly. 100 scheduled runs per hour per account. Commits and PRs carry my GitHub identity. No inbox: results are in History |
| Codex automations | Local project or a background worktree, results in a Scheduled inbox | Machine and app must be on. Narrowest access advised. From a page summary |
| LangSmith cron | Cron on the Agent Server, per assistant, stateless threads | Beta for managed agents. Delete crons you no longer use, because they cost money. Search summary |
| Pi | In-session loops only fire while Pi is open | Unattended needs OS cron, CI or a hosted runner. Community packages. Search summary |
| GitHub Agentic Workflows | A daily scheduled workflow, as in the dead-code post | A blog post, not a product page |

My choice for a first trial (my own reasoning): a Claude Code cloud scheduled task, weekly, such as `7 2 * * 1` (a minute that is not on the hour, because many schedules fire on the hour), on one repo, with only the repo connector.

## Cautions

- **Reliability is low at first.** GitHub's own dead-code agent: three of the last five scheduled runs failed with agent-logic errors, two succeeded.
- **Passing CI does not prove correctness.** Uber says so, and builds property checks on top.
- **Uber's numbers are its own.** Over 16,000 flags and over 1,000,000 lines removed, with no acceptance rate reported.
- **Deleting evidence is a risk.** A cleanup must not remove test artifacts or ADRs ([W3 L3 04](../Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md)).
- **Every run costs usage.** Scheduled runs draw down my subscription like interactive ones.
- **Research on test bloat is thin.** Test suite minimization papers exist, but I found none on agent-written test bloat.

## Summary

A weekly night run with an analyzer, an agent that sorts candidates and small proposals for me is a documented pattern. I add the deletion rules: tests need a mutation check, reorganizing stays a plan, and one-way doors keep a person. I start with one repo and measure what the run saves and what it costs.

## Open questions

- Which analyzer finds dead code in my stack: Python, C# and TypeScript each need one.
- How do I measure that the repo got simpler: lines, flag count, or time for an agent to finish a task?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | AI-generated code is often deleted during review, a model predicts it at AUC 87.1% | **Agrees**: the AUC from the abstract, the dataset and sample from the HTML full text | [arXiv 2602.17091](https://arxiv.org/abs/2602.17091) | 2026-12-27 |
| 2 | Copy-paste rose from 8.3% to 12.3%, moved lines fell from 25% to under 10% | **Unverified**: a search summary of a vendor report. Verify before presenting | [GitClear](https://www.gitclear.com/write_only_mode_ai_research) | 2026-12-27 |
| 3 | A scheduled dead-code agent: 3 of the last 5 runs failed | **Agrees**, the blog's own count | [gh-aw](https://github.github.com/gh-aw/blog/2026-09-07-agent-of-the-day/) | 2026-12-27 |
| 4 | Uber removed over 16,000 flags and 1,000,000 lines, with a human reviewer | **Agrees**, a vendor's own post | [Uber](https://www.uber.com/nl/en/blog/ai-code-cleanup/) | 2026-12-27 |
| 5 | DCE-LLM reaches over 94% F1 on unused and unreachable code | **Agrees**, abstract, its own benchmark | [arXiv 2506.11076](https://arxiv.org/abs/2506.11076) | 2026-12-27 |
| 6 | The best agent reaches a smell-elimination score of 50.34 | **Agrees**, abstract, which gives no unit or scale | [arXiv 2606.05574](https://arxiv.org/abs/2606.05574) | 2026-12-27 |
| 7 | Cloud scheduled tasks: research preview, hourly minimum, `claude/` branches, runs as me, a fresh VM and clone each run, GraphQL blocked for `gh` | **Agrees**, read in full | [scheduled tasks](https://code.claude.com/docs/en/routines), [cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web), [environments](https://code.claude.com/docs/en/cloud-environments) | 2026-12-27 |
| 8 | Codex automations run locally or in a worktree and report to an inbox | **Unverified**: page summary only. Verify before presenting | [Codex automations](https://developers.openai.com/codex/app/automations) | 2026-12-27 |
| 9 | LangSmith crons exist and need deleting when unused | **Unverified**: search summary | [LangSmith cron jobs](https://docs.langchain.com/langsmith/cron-jobs) | 2026-12-27 |
| 10 | Pi has no official scheduler, community packages exist | **Unverified**: search summary. The "pi-until" and "pi-durable" packages named in S02E02 did not appear | [pi-loop](https://github.com/j3ssie/pi-loop) | 2026-12-27 |
| 11 | Maintenance agents should mostly remove things | **Lecture-specific**. OpenAI's cleanup agents support it | S03E05 lesson | 2026-12-27 |

## Sources

- S03E05 lesson, "Feedback loops". The [Kody cleanup docs](https://github.com/kody-hq/kody/blob/main/docs/contributing/cleanup-after-migrations.md).
- [Claude Code scheduled tasks](https://code.claude.com/docs/en/routines), [OpenAI harness engineering](https://openai.com/index/harness-engineering/), [GitHub gh-aw](https://github.github.com/gh-aw/blog/2026-09-07-agent-of-the-day/), [Uber AutoClean](https://www.uber.com/nl/en/blog/ai-code-cleanup/).
- arXiv [2602.17091](https://arxiv.org/abs/2602.17091), [2506.11076](https://arxiv.org/abs/2506.11076), [2606.05574](https://arxiv.org/abs/2606.05574).
- Sections 3, 4 and the choice in section 6 are my own reasoning.
