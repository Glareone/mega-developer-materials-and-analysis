# Week 3, Lecture 2: Translating intent into agent work

> The repo carries intent for the agent: a short entry map, and decisions it can read.

Source: the S03E02 lesson slides (ADR template, AGENTS.md map). Related: [Week 3, Lecture 1: Product engineering](../Week3_Lecture_1_Product_Engineering/README.md) · [root README](../README.md)

## What this lecture covered

```mermaid
flowchart LR
    A["AGENTS.md<br/>a short map"] --> D["docs/<br/>one hop away"]
    A --> G["AI Work Guide and<br/>primitive pages"]
    D --> DEC["decisions/<br/>ADRs"]
    D --> ARC["architecture/"]
    D --> RUN["runbooks/"]
    A --> E["Evidence and enforcement:<br/>PR template, CodeRabbit"]
    E --> V["Verification tools:<br/>Playwright, Browserbase,<br/>Agent Computer"]
    A --> S["Showing a change:<br/>show-me, review page,<br/>lenses"]
    A --> L["Lab and<br/>reasoning patterns:<br/>CoT, ToT, GoT, arena, swarm"]
    L --> V
    style A fill:#d44,stroke:#d44,color:#fff
```

## Notes

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [01](01_ADRs_Keep_The_Why_In_The_Repo.md) | ADRs keep the why in the repo, and the consequences are the part that matters | The lecturer's 23-line template against MADR 4.0.0 and mine, the docs layout, what I changed and why | ADR, MADR, decisions, docs structure, consequences, decision log, exit criterion |
| [02](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) | AGENTS.md is a map, and I limit its content, not its line count | The lecturer's 20-line map, vendor size guidance, the ETH study, my two-question test | AGENTS.md, CLAUDE.md, context size, progressive disclosure, Claude Code, Codex |
| [03](03_Primitive_Pages_Or_An_AI_Work_Guide.md) | Primitive pages hold one rule each, the AI Work Guide holds the standard operating procedures | Two shapes for agent guidance, a comparison, what information goes in which, guardrails and shared responsibility | primitive pages, AI Work Guide, SOP, guardrails, shared responsibility, escalation |
| [04](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) | "Done" is a claim until the agent shows evidence a gate can check | Three layers of verification, false-success studies, Claude Code and Playwright guidance, evidence per kind of change, the CI gate | verification, evidence, Playwright, false success, Stop hook, required checks, PR |
| [05](05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) | Enforcement has levels, and text is the weakest | Six levels from AGENTS.md to repository rules, my `.env` setup on the ladder, PR creation moved down in five steps, the SDLC view | enforcement, permissions, hooks, sandbox, token scope, branch protection, gh CLI, draft PR |
| [06](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) | The PR template asks for the door, and a one-way door must show more | The lecturer's PR template, what each door adds, CodeRabbit custom checks for description sufficiency, how strong the check is | PR template, one-way door, two-way door, cleanup, CodeRabbit, pre-merge check, Check Run |
| [07](07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md) | CodeRabbit checks the description and rates the risk, and a human decides the one-way door | The version 2 settings for description, evidence, door labels, merge risk and review effort, a first configuration to test, review depth by class of PR | CodeRabbit, custom check, merge risk, auto approval, labeling, review effort, evidence |
| [08](08_Grill_With_Docs_Interviews_The_Plan_And_Writes_The_Docs.md) | grill-with-docs interviews the plan and writes the glossary and ADRs as it goes | Matt Pocock's skill: rounds, frontier, three ADR gates, what it writes, differences from my ADRs, known problems | grill-with-docs, grilling, domain-modeling, glossary, ADR, interview |
| [09](09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) | Principles and structure keep agents on course, and ADRs stay for what code cannot hold | Lauren Tan's pstack against an ADR archive: the fix ranking, `/why`, the decision log, ablation, what I take | principles, ADR, pstack, encode lessons in structure, ablation, decision log |
| [10](10_DDD_Over_ADRs_Works_When_The_Domain_Is_Complex_And_Code_Can_Carry_The_Model.md) | DDD over ADRs works when the domain is complex and the code can carry the model | Joel Hooks, Effect Schema and CAFE against ADRs; where Microsoft, Fowler and practitioners say DDD starts to pay off | DDD, Effect Schema, CAFE, bounded context, ubiquitous language, ADR |
| [11](11_Anatomy_Skill_Draws_An_Idea_As_A_Working_Machine_At_A_High_Cost.md) | The anatomy skill draws an idea as a working machine, and it costs hours and a toolchain | wheresryan22's isometric figure skill: workflow, sizes, cost, risk, my read-only copy | anatomy, isometric, SVG, WebGL, skill review |
| [12](12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) | The show-me skill replaces prose with the smallest visual | HumanLayer's skill: views by topic, design and PR use, adaptation to my Mermaid-only rule | show-me, call tree, component tree, Mermaid, visual-pr |
| [13](13_An_Interactive_Review_Page_Lets_The_Human_Judge_A_Change_Before_It_Is_Built.md) | An interactive review page lets me judge a change before it is built | One agent-made HTML review page: rules first, live before and after, my comments mapped to changes, decisions; where it sits among visuals | review page, before and after, design round, decisions, presenting changes |
| [14](14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) | CodeRabbit Explain vs GitHub image diff vs Playwright screenshots vs Mermaid vs show-me: which tool shows which part of a change | Five tools compared by layer, question, input, output, who judges and whether they can fail a build; materials checked; Mermaid as a diff | CodeRabbit Explain, image diff, Playwright, Mermaid, show-me, visual comparison |
| [15](15_One_Map_With_Zoom_Levels_Counts_And_A_Lens_Lets_Me_Move_Between_Levels.md) | One map with zoom levels, counts and a lens lets agent and developer move between levels | A figure with three zoom levels, breadcrumb, lenses and counts, set beside the C4 model and my README levels; a coverage check | zoom levels, C4 model, breadcrumb, lens, coverage count |
| [16](16_Show_Diff_Change_Tools.md) | Tools for showing a change: some are proven for years, some are months old | Comparison of Mermaid, GitHub image diff, Playwright, Storybook, show-me, anatomy and CodeRabbit Explain: age, what each proves, what to adopt, pilot and review | maturity, proven, fresh, visual regression, show-me, Playwright, Storybook |
| [17](17_AI_Factory_And_Code_Lenses.md) | AI Factory & Code Lenses: one graph, a few lenses, three zoom levels and counts that must add up | A knowledge graph with lenses and coverage checks; what three 2026 papers on code graphs for agents say; Markdown first | knowledge graph, lens, zoom, coverage, code graph, RepoAtlas, Codebase-Memory |
| [18](18_Lab_Interactive_Experiments_Agent-First_Approach.md) | A lab gives me and the agent a seconds-long loop with scenarios, checks and artifacts | The lecture's lab (file, app or module): the loop, what shortens it, an agent-first checklist, against views, review pages and evals, two candidate labs | lab, scenario, embedded agent, checks, artifacts, feedback loop |
| [19](19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) | Chain, tree and graph of thoughts, self-reflection and self-querying: how they differ and how I use them to explore context | Chain of thought against reasoning and acting (ReAct); tree, graph, self-refine and Reflexion compared; analogues in agent practice (arena, orchestrator-workers, evaluator-optimizer); the lecture's four steering techniques; a six-step subagent exploration | chain of thought, ReAct, tree of thoughts, graph of thoughts, self-refine, Reflexion, self-querying, subagents |
| [20](20_Arena_Swarm_ToT_GoT_And_LangGraph.md) | Arena and swarm as a tree and a graph of thoughts, what the agent must change, and how LangGraph carries it | Mapping of arena and swarm to ToT and GoT operations; agent changes (ledger, evaluator, budget, merge contract); a LangGraph controller with Send, reducers, subgraphs, loops and checkpoints | arena, swarm, LangGraph, Send, checkpoints, controller, ledger |
| [21](21_Agent_Verifies_Browserbase_AgentComputer.md) | The agent verifies the job: build the tools first, then pick the environment | Playwright, Browserbase and Agent Computer compared by layer, price and fit; when moving is worth it; a trial plan | verification, Playwright, Browserbase, Agent Computer, CDP, sandbox |

## Related review reminders

All reminders for this episode. The index by episode is [notes_for_later_use/README.md](../notes_for_later_use/README.md).

| File | What to review | Note |
|---|---|---|
| [2026-12-13-add-product-context-beyond-the-code-s03e02-note-02.md](../notes_for_later_use/2026-12-13-add-product-context-beyond-the-code-s03e02-note-02.md) | Decide where vision, progress and current work live for the agent | 02 |
| [2026-12-13-review-coderabbit-checks-for-description-evidence-risk-s03e02-note-07.md](../notes_for_later_use/2026-12-13-review-coderabbit-checks-for-description-evidence-risk-s03e02-note-07.md) | Try the CodeRabbit checks in warning mode on past PRs | 07 |
| [2026-12-13-try-grill-with-docs-on-a-real-plan-s03e02-note-08.md](../notes_for_later_use/2026-12-13-try-grill-with-docs-on-a-real-plan-s03e02-note-08.md) | Read the tweet and try the skill on one real plan | 08 |
| [2026-12-13-organize-my-principles-of-work-s03e02-note-09.md](../notes_for_later_use/2026-12-13-organize-my-principles-of-work-s03e02-note-09.md) | Pick a short list of principle names and decide where they live | 09 |
| [2026-12-13-review-anatomy-skill-copy-s03e02-note-11.md](../notes_for_later_use/2026-12-13-review-anatomy-skill-copy-s03e02-note-11.md) | Review the anatomy skill copy | 11 |
| [2026-12-13-try-show-me-for-design-and-pr-outlines-s03e02-note-12.md](../notes_for_later_use/2026-12-13-try-show-me-for-design-and-pr-outlines-s03e02-note-12.md) | Try show-me for design and PR outlines | 12 |
| [2026-12-13-try-an-interactive-review-page-for-a-change-s03e02-note-13.md](../notes_for_later_use/2026-12-13-try-an-interactive-review-page-for-a-change-s03e02-note-13.md) | Try an interactive review page for a change | 13 |
| [2026-12-13-write-a-state-grid-and-try-three-layer-comparison-s03e02-note-14.md](../notes_for_later_use/2026-12-13-write-a-state-grid-and-try-three-layer-comparison-s03e02-note-14.md) | Write a state grid and try the three-layer comparison | 14 |
| [2026-12-13-add-a-coverage-check-to-my-readmes-s03e02-note-15.md](../notes_for_later_use/2026-12-13-add-a-coverage-check-to-my-readmes-s03e02-note-15.md) | Add a coverage check to my READMEs | 15 |
| [2026-12-13-review-visualization-tools-on-2027-01-13-s03e02-note-16.md](../notes_for_later_use/2026-12-13-review-visualization-tools-on-2027-01-13-s03e02-note-16.md) | Review the change-visualization tools on 2027-01-13 | 16 |
| [2026-12-13-choose-my-lenses-and-read-code-graph-tools-s03e02-note-17.md](../notes_for_later_use/2026-12-13-choose-my-lenses-and-read-code-graph-tools-s03e02-note-17.md) | Choose my lenses and read the code-graph tools | 17 |
| [2026-12-13-build-my-first-lab-s03e02-note-18.md](../notes_for_later_use/2026-12-13-build-my-first-lab-s03e02-note-18.md) | Build my first lab | 18 |
| [2026-12-13-try-split-and-merge-context-exploration-s03e02-note-19.md](../notes_for_later_use/2026-12-13-try-split-and-merge-context-exploration-s03e02-note-19.md) | Try split-and-merge context exploration | 19 |
| [2026-12-13-prototype-a-tree-controller-in-langgraph-s03e02-note-20.md](../notes_for_later_use/2026-12-13-prototype-a-tree-controller-in-langgraph-s03e02-note-20.md) | Prototype a tree controller in LangGraph, and test arena and swarm | 20 |
| [2026-12-13-trial-cloud-browser-and-cloud-computer-against-playwright-s03e02-note-21.md](../notes_for_later_use/2026-12-13-trial-cloud-browser-and-cloud-computer-against-playwright-s03e02-note-21.md) | Trial a cloud browser and a cloud computer against Playwright | 21 |
| [2026-12-13-shared-method-for-experiments-on-notes-19-21-s03e02.md](../notes_for_later_use/2026-12-13-shared-method-for-experiments-on-notes-19-21-s03e02.md) | Shared method for experiments on reasoning patterns and verification | 19, 20, 21 |
