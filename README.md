# megadev-course

A personal knowledge base. It follows the order of the **MEGA.dev course** on building with AI agents, but it is not only the course. It also holds my own knowledge and experience.

**How it is organized.**
- **By lecture,** the way the course goes: one folder per lecture.
- **By topic inside each lecture:** one file per topic. A file does not retell the lecture. It follows how I get the things the lecture touches. I dive into the problem, add my own understanding and clarifications, and check the result against industry standards.
- **What it holds:** lecture notes, refined insights, challenge work and my experiments.

It is **not a codebase**. The output is Markdown with Mermaid diagrams that I re-read and present. This file is the map: the lecture grid, how to navigate, the list of references I check against, the reference setup the lecturer uses, and the rules every note follows.

**Three voices, kept apart.** In each note, what the lecture says, what I add, and what industry sources say are marked separately, so you can always tell which is which.

## The principle: every claim is checked

A lecture is one author's view at one moment. It can be outdated, stale, or wrong. So nothing is copied into a note unchecked.

- **I check each key claim against industry standards and current sources.** Vendor docs, specifications, papers and official repositories come first. Blogs and social posts come last.
- **The checks are current for Q4 2026 to Q1 2027.** Most are dated November and December 2026. Models, harnesses, prices and vendor docs change within weeks, so a "fact" here is only valid inside that window. Re-check before you present.
- **Every note from Lecture 3 on ends with a fact-check table.** Each claim gets a verdict, the source and the date:

| Verdict | Meaning |
|---|---|
| **Agrees** | A primary source supports it |
| **Differs** | A source says something different. The note says so plainly |
| **Outdated** | It was true once. I rewrite the sentence in the note body at once, in every note that repeats it |
| **Lecture-specific** | The lecturer's opinion or method. No outside source |
| **Unverified** | I could not check it. It stays marked "verify before presenting" |

- **I keep my own reasoning apart.** Each note's Sources section says which parts are mine and not from the lecture or the sources.
- **I check examples by running them or by reading their results,** and the note says which one I did. A search summary is not a primary source, and the note says when that is all we had.

**Coverage of the checks.** The Lecture 3 to Lecture 5 notes and the Week 2 and Week 3 notes carry fact-check tables. The Lecture 1 and 2 notes mark their sources and my own reasoning but have no fact-check tables, so their time-sensitive claims (models, tool behavior, limits, versions) have no check date.

```mermaid
flowchart LR
    L["Lecture, video or picture"] --> R["Refine: problem, words, simplest version"]
    R --> V["Check against industry standards and current sources"]
    V --> N["Note: with verdicts, dates and sources"]
    N -->|"fact outdated or wrong"| F["Fix the note body and every note that repeats it"]
    F --> N
```

## How a note is built

Every note has the same shape, so it is quick to scan:

1. `# N. Title` and a one-line summary starting with `>`.
2. A `Related:` line that links both ways. No broken relative links.
3. The sections (the exact order and minimums are in [.claude/rules/note-format.md](.claude/rules/note-format.md)): the problem, the words I pin down, the picture (its story, what is important, what is not), my view, the fact-check, cautions, summary, open questions, sources.
4. Diagrams are **Mermaid only**. No ASCII art.

## What to read first

- **Starting the course:** [how-to-start-mega-dev-challenge.md](how-to-start-mega-dev-challenge.md), then [mega-mcp-auth-issues.md](mega-mcp-auth-issues.md) if sign-in fails.
- **The core idea of Lecture 3:** [1 Simplify first](Lecture_3_Simplify_Codebase_&_Knowledge_Base/01_Simplify_First_Knowledge_Guardrails.md). Fix the codebase first, and keep knowledge as a last resort with a type and a way to review it.
- **The context model behind everything:** [Lecture 2: 4 Context window](Lecture_2_Context_Agents_md_Skills_Tools/4_context_window.md).

## How to navigate

I search in three steps, not by file names: this README for the structure, the README of the matching folder for a table of its notes (name, short description, keywords), then the note itself. Review reminders have their own index.

```mermaid
flowchart LR
    R["Root README: lecture grid"] --> F["Folder README: notes grid"]
    F --> N["Note"]
    F --> RM["Related review reminders"]
    RM --> N
    style F fill:#d44,stroke:#d44,color:#fff
```

## Lecture grid

| Folder | Course day | What was discussed | Keywords | Notes | README |
|---|---|---|---|---|---|
| [Lecture_1_Mechanics_Behind_Generative_AI](Lecture_1_Mechanics_Behind_Generative_AI/) | Week 1, lecture 1 | How a model tokenizes and predicts text, ChatML, how a harness wraps the loop with tools, MCP and skills | tokens, next token, chatml, harness, tools, mcp, skills, code mode | 17 | [README](Lecture_1_Mechanics_Behind_Generative_AI/README.md) |
| [Lecture_2_Context_Agents_md_Skills_Tools](Lecture_2_Context_Agents_md_Skills_Tools/) | Week 1, lecture 2 | What the harness puts in front of the model: AGENTS.md, hooks, skills, router skills, tools, prompt injection, subagents | context window, agents.md, hooks, skills, tools, subagents | 14 | [README](Lecture_2_Context_Agents_md_Skills_Tools/README.md) |
| [Lecture_3_Simplify_Codebase_&_Knowledge_Base](Lecture_3_Simplify_Codebase_&_Knowledge_Base/) | Week 1, lecture 3 | Fix the codebase before writing knowledge, then build the knowledge base for agents and help them reach the right files | simplify, dumb questions, knowledge base, decision models, task board | 14 | [README](Lecture_3_Simplify_Codebase_&_Knowledge_Base/README.md) |
| [Lecture_4_Harness](Lecture_4_Harness/) | Week 1, lecture 4 (S01E04) | Harness lock-in and portability, fleets of agents, Pi and Herdr, model routing and cost per task | lock-in, plugins, fleet, herdr, orca, cost per task, sota | 18 | [README](Lecture_4_Harness/README.md) |
| [Lecture_5_Workflows_not_tool_sets](Lecture_5_Workflows_not_tool_sets/) | Week 1, lecture 5 (S01E05) | Skills and agents as workflows, review before the merge, fleet on a remote seat and a safe local lab | workflow skills, executable markdown, reviewer agent, fleet lab, threat model | 15 | [README](Lecture_5_Workflows_not_tool_sets/README.md) |
| [Week2_Lecture_1_Agent_Primitives](Week2_Lecture_1_Agent_Primitives/) | Week 2, lecture 1 (S02E01) | Agent primitives: prompts, the loop with limits, context and tool access, memory, evals, the harness | agent loop, tool search, memory, evals, harness, hooks, caching, code mode | 27 | [README](Week2_Lecture_1_Agent_Primitives/README.md) |
| [Week2_Lecture_2_Building_an_Agent](Week2_Lecture_2_Building_an_Agent/) | Week 2, lecture 2 (S02E02) | Building an agent: classifiers and decision models, workflows, cache and models, durable and always-on agents | classification, langgraph, model routing, cache, durability, wake and reflect, million-step execution, voting | 25 | [README](Week2_Lecture_2_Building_an_Agent/README.md) |
| [Week2_Lecture_3_MCP_MCP+Resources_Skills](Week2_Lecture_3_MCP_MCP+Resources_Skills/) | Week 2, lecture 3 (S02E03) | MCP beyond tools: resources, skills, instructions, events, apps, confirmations, sandboxes | mcp skills, router skill, hateoas, server instructions, mcp events, sandbox, mcp apps | 20 | [README](Week2_Lecture_3_MCP_MCP+Resources_Skills/README.md) |
| [Week2_Lecture_4_A2A_Multi+Agent+Collaboration](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/) | Week 2, lecture 4 (S02E04) | A2A and multi-agent collaboration: when a task earns a subagent, agents as services, delegation, access to resources | subagent, handoff, judge, fan-out, hierarchy, team, swarm, verifier, recovery, json-rpc, agent card, tool boundary, client and server, exposure, binding, front door, replicas, checkpointer, permissions, contracts, manager agent, self-healing, long runs, autonomy, quorum, replanning, HITL as DAG | 22 | [README](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/README.md) |
| [Week2_Lecture_5_Agent_Reliability](Week2_Lecture_5_Agent_Reliability/) | Week 2, lecture 5 (S02E05) | Agent reliability: guardrails, observability and evals, with the judge metrics and where they run | tool call validation, pydantic, code mode sandbox, egress proxy, vendor sandboxes, findings from production data, multi-turn cases, eval anatomy, generalization, g-eval, deepeval, deterministic checks, rouge, bertscore, pass^k, jev, hosting options, jev as judge, local eval stack, guardrails, topic scope, strategy for a change comparison, campaign stages, flaky cases, replay as evidence, data residency | 17 | [README](Week2_Lecture_5_Agent_Reliability/README.md) |
| [Week3_Lecture_1_Product_Engineering](Week3_Lecture_1_Product_Engineering/) | Week 3, lecture 1 (S03E01) | Product engineering: output to outcome, ownership, judgment, primitives and leverage | product engineer, outcome, ownership, software factory, delegation, abstraction, data connections, autonomy levels, permissions, code review, acceptance criteria, change quality, definition of done, subscriptions, primitives, adapters, product manager, learning with mind maps, books | 11 | [README](Week3_Lecture_1_Product_Engineering/README.md) |
| [Week3_Lecture_2_SDLC_Development_Environment](Week3_Lecture_2_SDLC_Development_Environment/) | Week 3, lecture 2 (S03E02) | Translating intent into agent work: the AGENTS.md map, decision records, evidence and enforcement, review and visualization of a change, lab experiments, chain, tree and graph of thoughts with arena and swarm, and verification tools such as Playwright, Browserbase and Agent Computer | AGENTS.md, ADR, enforcement, CodeRabbit, show-me, lab, tree of thoughts, arena, swarm, Browserbase, Agent Computer | 21 | [README](Week3_Lecture_2_SDLC_Development_Environment/README.md) |
| [Week3_Lecture_3_AI_Native_Product_development](Week3_Lecture_3_AI_Native_Product_development/) | Week 3, lecture 3 (S03E03) | AI-native product development: deterministic skills, several AI reviewers, a PR review skill blueprint, verification skills and feature maps, background agents and the plan, research with AI, the engineer's position, cloud agents and feedback signals | deterministic skill, AI reviewer, CodeRabbit, Bugbot, Devin, blueprint, verification skill, feature map, background agents, research phase, organization, cloud agents, signals, sandbox | 10 | [README](Week3_Lecture_3_AI_Native_Product_development/README.md) |
| [Week3_Lecture_4_Verify_Outcome](Week3_Lecture_4_Verify_Outcome/) | Week 3, lecture 4 (S03E04) | Verifying product outcomes: how much evidence a change needs by risk and kind of change, how agents forge proof, a ticket written for an agent, and how my AI Working Guide levels meet the confidence curve | acceptance, evidence, confidence curve, one-way door, forged evidence, Gherkin, Definition of Done, AI Working Guide, gate, system diff, quality gate | 5 | [README](Week3_Lecture_4_Verify_Outcome/README.md) |
| [notes_for_later_use](notes_for_later_use/) | Weeks 2 and 3, all episodes | Short review reminders: what I want to check, decide or revisit later, by episode and lecture note | review, reminder, open question | 85 | [README](notes_for_later_use/README.md) |
| [real_researchers](real_researchers/) | Outside the course | Short research on real product questions: why a client pays for my agent, what the market does, and proposals with diagrams | build or buy, MCP, harness, outcome pricing, AG-UI, A2A, failure-driven checks | 2 | [README](real_researchers/README.md) |
| Course setup | Before lecture 1 | How to connect an agent to the course and start a Challenge, and known sign-in issues | challenge, mcp, sign-in | 2 | [how-to-start-mega-dev-challenge.md](how-to-start-mega-dev-challenge.md), [mega-mcp-auth-issues.md](mega-mcp-auth-issues.md) |

## Improvement map

### 1. MCP

How a server and the harness share context, tools, events and confirmations. Sign-in problems are in [mega-mcp-auth-issues.md](mega-mcp-auth-issues.md).

| Topic | Notes |
|---|---|
| Resources as static context, sampling, plugins | [W2 L3 01 MCP Resources Static Context And…](Week2_Lecture_3_MCP_MCP+Resources_Skills/01_MCP_Resources_Static_Context_And_Sampling.md), [W2 L3 02 MCP Resources Plugins](Week2_Lecture_3_MCP_MCP+Resources_Skills/02_MCP_Resources_Plugins.md), [Lecture 1 12 mcp resources and skills](Lecture_1_Mechanics_Behind_Generative_AI/12_mcp_resources_and_skills.md) |
| Skills over MCP, router skills, search over skills | [W2 L3 03 MCP Skills And Tools](Week2_Lecture_3_MCP_MCP+Resources_Skills/03_MCP_Skills_And_Tools.md), [W2 L3 04 Router Skill Across MCP Server…](Week2_Lecture_3_MCP_MCP+Resources_Skills/04_Router_Skill_Across_MCP_Server_Skills_And_Harness.md), [W2 L3 06 Search Over Skills Instead Of…](Week2_Lecture_3_MCP_MCP+Resources_Skills/06_Search_Over_Skills_Instead_Of_Listing_Them.md) |
| Tool results that guide the next call, policy text from rules | [W2 L3 05 HATEOAS In MCP Tool Results…](Week2_Lecture_3_MCP_MCP+Resources_Skills/05_HATEOAS_In_MCP_Tool_Results_Spotify_Example.md), [W2 L3 07 MCP Resource Policy Text From…](Week2_Lecture_3_MCP_MCP+Resources_Skills/07_MCP_Resource_Policy_Text_From_The_Check_Rules.md) |
| Server instructions and harness support | [W2 L3 08 MCP Server Instructions And Harness…](Week2_Lecture_3_MCP_MCP+Resources_Skills/08_MCP_Server_Instructions_And_Harness_Support.md) |
| Many servers: tool loading and code mode | [W2 L3 09 MCP Tools Loading And Code…](Week2_Lecture_3_MCP_MCP+Resources_Skills/09_MCP_Tools_Loading_And_Code_Mode_With_Many_Servers.md), [Lecture 1 10 code mode](Lecture_1_Mechanics_Behind_Generative_AI/10_code_mode.md), [Lecture 1 11 cli and mcp](Lecture_1_Mechanics_Behind_Generative_AI/11_cli_and_mcp.md) |
| Events and lifecycle hooks | [W2 L3 13 MCP Events And Lifecycle Hooks](Week2_Lecture_3_MCP_MCP+Resources_Skills/13_MCP_Events_And_Lifecycle_Hooks.md), [W2 L3 14 MCP Events In Real Systems](Week2_Lecture_3_MCP_MCP+Resources_Skills/14_MCP_Events_In_Real_Systems.md) |
| Apps and human confirmation across channels | [W2 L3 15 MCP Apps And The Lecturers…](Week2_Lecture_3_MCP_MCP+Resources_Skills/15_MCP_Apps_And_The_Lecturers_Preview_Tool.md), [W2 L3 16 Human Confirmation Across AG UI…](Week2_Lecture_3_MCP_MCP+Resources_Skills/16_Human_Confirmation_Across_AG-UI_A2A_And_MCP_Channels.md) |

### 2. Performance

Keeping runs fast, cheap and able to finish: context, memory, models, cost and long runs.

| Topic | Notes |
|---|---|
| Context window, compaction, caching, prompt layout | [Lecture 2 04 context window](Lecture_2_Context_Agents_md_Skills_Tools/4_context_window.md), [W2 L1 06 Context Window And Compaction](Week2_Lecture_1_Agent_Primitives/06_Context_Window_And_Compaction.md), [W2 L1 07 Context Tool Awareness Avoids Compression](Week2_Lecture_1_Agent_Primitives/07_Context_Tool_Awareness_Avoids_Compression.md), [W2 L1 24 KV Cache And Prompt Caching](Week2_Lecture_1_Agent_Primitives/24_KV_Cache_And_Prompt_Caching.md), [W2 L1 27 Prompt Layout Tagged Chapters](Week2_Lecture_1_Agent_Primitives/27_Prompt_Layout_Tagged_Chapters.md), [W2 L2 09 Cache Hit Rate And P90…](Week2_Lecture_2_Building_an_Agent/09_Cache_Hit_Rate_And_P90_Latency.md), [W2 L2 10 Cache And Context Window](Week2_Lecture_2_Building_an_Agent/10_Cache_And_Context_Window.md) |
| Memory | [W2 L1 10 Memory](Week2_Lecture_1_Agent_Primitives/10_Memory.md), [W2 L1 11 Memory Known Problems](Week2_Lecture_1_Agent_Primitives/11_Memory_Known_Problems.md), [W2 L1 12 Memory Audit Ledger In Memory…](Week2_Lecture_1_Agent_Primitives/12_Memory_Audit_Ledger_In_Memory_Or_State.md), [W2 L1 13 Memory Operations](Week2_Lecture_1_Agent_Primitives/13_Memory_Operations.md), [W2 L2 16 Memory Centric Approach With Events](Week2_Lecture_2_Building_an_Agent/16_Memory_Centric_Approach_With_Events.md) |
| Models, routing and cost per task | [Lecture 4 08 Settings Model Routing Cost](Lecture_4_Harness/08_Settings_Model_Routing_Cost.md), [Lecture 4 16 SOTA And Reasoning Effort](Lecture_4_Harness/16_SOTA_And_Reasoning_Effort.md), [Lecture 4 17 Cost Per Task](Lecture_4_Harness/17_Cost_Per_Task.md), [W2 L2 11 Model Routing In LangGraph](Week2_Lecture_2_Building_an_Agent/11_Model_Routing_In_LangGraph.md), [W2 L2 13 LLM Adapters And Gateway](Week2_Lecture_2_Building_an_Agent/13_LLM_Adapters_And_Gateway.md) |
| Loop limits and step budgets | [W2 L1 03 Agent Loop Stop Limits Recovery](Week2_Lecture_1_Agent_Primitives/03_Agent_Loop_Stop_Limits_Recovery.md), [W2 L1 15 Trace A Run And Size…](Week2_Lecture_1_Agent_Primitives/15_Trace_A_Run_And_Size_Its_Step_Limit.md), [W2 L1 18 Harness Around The Loop](Week2_Lecture_1_Agent_Primitives/18_Harness_Around_The_Loop.md) |
| Durable and long-running agents | [W2 L2 22 Long Horizon Runs Concurrency Durability…](Week2_Lecture_2_Building_an_Agent/22_Long_Horizon_Runs_Concurrency_Durability_Watchers.md), [W2 L2 24 Pi Durable How It Recovers…](Week2_Lecture_2_Building_an_Agent/24_Pi_Durable_How_It_Recovers_Long_Running_Tasks.md), [W2 L2 26 Million Steps Need Tiny Agents…](Week2_Lecture_2_Building_an_Agent/26_Million_Steps_Need_Tiny_Agents_Voting_And_Discarding.md), [W2 L4 15 A2A Behind Front Door Long…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/15_A2A_Behind_Front_Door_Long_Work_Must_Survive_A_Closed_Channel.md), [W2 L4 17 Checkpointer Restores The Agent Redis…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/17_Checkpointer_Restores_The_Agent_Redis_Records_Coordinate_The_Pods.md), [Lecture 1 17 ambient durable agents](Lecture_1_Mechanics_Behind_Generative_AI/17_ambient_durable_agents.md) |
| Portability and lock-in | [Lecture 4 01 Harness Lock in Keep Doors…](Lecture_4_Harness/01_Harness_Lock-in_Keep_Doors_Open.md), [Lecture 4 02 Agent Runner Portability](Lecture_4_Harness/02_Agent_Runner_Portability.md), [W2 L1 17 Extend Adjust Or Leave The…](Week2_Lecture_1_Agent_Primitives/17_Extend_Adjust_Or_Leave_The_Framework.md), [W2 L1 19 Pi LangGraph DeepSeek Harnesses](Week2_Lecture_1_Agent_Primitives/19_Pi_LangGraph_DeepSeek_Harnesses.md), [W2 L1 23 Self Configuring Harness](Week2_Lecture_1_Agent_Primitives/23_Self_Configuring_Harness.md) |

### 3. Agent tools and skills

What the agent can call and what procedures it follows, and how to improve both.

| Topic | Notes |
|---|---|
| Tools: search, loading, code mode | [Lecture 1 10 code mode](Lecture_1_Mechanics_Behind_Generative_AI/10_code_mode.md), [Lecture 2 11 tool upfront vs tool discovery](Lecture_2_Context_Agents_md_Skills_Tools/11_tool_upfront_vs_tool_discovery.md), [W2 L1 08 Tool Search Instead Of Many…](Week2_Lecture_1_Agent_Primitives/08_Tool_Search_Instead_Of_Many_Tools.md), [W2 L1 09 Tool Search And Proxy Gateway](Week2_Lecture_1_Agent_Primitives/09_Tool_Search_And_Proxy_Gateway.md), [W2 L1 25 Tool Execution Instead Of Tool…](Week2_Lecture_1_Agent_Primitives/25_Tool_Execution_Instead_Of_Tool_Calls.md) |
| Tool results, repair and eviction | [Lecture 2 10 tool results context to file…](Lecture_2_Context_Agents_md_Skills_Tools/10_tool_results_context_to_file_and_back.md), [W2 L2 15 Tool Navigation And Flexibility](Week2_Lecture_2_Building_an_Agent/15_Tool_Navigation_And_Flexibility.md), [W2 L2 19 Evict Tool Results To Memory…](Week2_Lecture_2_Building_an_Agent/19_Evict_Tool_Results_To_Memory_By_Reference.md), [W2 L2 20 Repair Tool Calls Before A…](Week2_Lecture_2_Building_an_Agent/20_Repair_Tool_Calls_Before_A_Step_Is_Spent.md) |
| Skill design and routing | [Lecture 1 13 skills and context](Lecture_1_Mechanics_Behind_Generative_AI/13_skills_and_context.md), [Lecture 2 05 skills](Lecture_2_Context_Agents_md_Skills_Tools/5_skills.md), [Lecture 2 06 router skills](Lecture_2_Context_Agents_md_Skills_Tools/6_router_skills.md), [W2 L1 02 Rethinking The Skills](Week2_Lecture_1_Agent_Primitives/02_Rethinking_The_Skills.md) |
| Improving skills: code, focus, invocation, evals | [Lecture 2 07 skill shaper how to improve…](Lecture_2_Context_Agents_md_Skills_Tools/7_skill_shaper_how_to_improve_skills.md), [W2 L2 14 Execution Flows Skill Tool Or…](Week2_Lecture_2_Building_an_Agent/14_Execution_Flows_Skill_Tool_Or_Workflow.md), [Lecture 5 01 Skill Or Agent For Explore…](Lecture_5_Workflows_not_tool_sets/01_Skill_Or_Agent_For_Explore_Loops.md), [Lecture 5 04 Executable Markdown Skills As Programs](Lecture_5_Workflows_not_tool_sets/04_Executable_Markdown_Skills_As_Programs.md), [Lecture 5 08 Skills As Building Blocks](Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md), [Lecture 3 13 Knowledge Skill Anatomy](Lecture_3_Simplify_Codebase_&_Knowledge_Base/13_Knowledge_Skill_Anatomy.md), [Lecture 4 18 Sharing Approved Skills AI Marketplace](Lecture_4_Harness/18_Sharing_Approved_Skills_AI_Marketplace.md) |
| Verification skills: create and maintain | [W3 L3 04 Verification Skills Generate The…](Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md), [W3 L3 05 Verification Skills Evidence When…](Week3_Lecture_3_AI_Native_Product_development/05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) |
| Hooks | [Lecture 2 03 lifecycle hooks](Lecture_2_Context_Agents_md_Skills_Tools/3_lifecycle_hooks.md), [Lecture 2 13 hooks in practice](Lecture_2_Context_Agents_md_Skills_Tools/13_hooks_in_practice.md), [W2 L1 20 Loop Hooks Declared](Week2_Lecture_1_Agent_Primitives/20_Loop_Hooks_Declared.md) |
| Skills I wrote | [review-loop](.claude/skills/review-loop/README.md), [write-adr](.claude/skills/write-adr/SKILL.md), [feature-map](.claude/skills/feature-map/SKILL.md), [create-verification-skill](.claude/skills/create-verification-skill/SKILL.md), [maintain-verification-skill](.claude/skills/maintain-verification-skill/SKILL.md) |

### 4. Guardrails

Keeping the agent inside limits and proving that it works: validation, isolation, approval, evals.

| Topic | Notes |
|---|---|
| Tool call validation and guardrail placement | [W2 L5 05 Guardrails Sit At Intervention Points…](Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md), [W2 L5 06 Keeping Users On Topic Is…](Week2_Lecture_5_Agent_Reliability/06_Keeping_Users_On_Topic_Is_A_Classifier_Gate_Plus_Scoped_Tools_Not_A_Guarantee.md), [W2 L5 10 Every Tool Call Passes Four…](Week2_Lecture_5_Agent_Reliability/10_Every_Tool_Call_Passes_Four_Code_Checks_Shape_Value_State_And_Approval_Because_A_Model_Schema_Does_Not_Enforce_Ranges.md), [W2 L5 11 Pydantic Validates The Tool Boundary…](Week2_Lecture_5_Agent_Reliability/11_Pydantic_Validates_The_Tool_Boundary_PydanticAI_Is_Not_Needed_And_It_Protects_Tool_Search_Code_Execution_Memory_And_MCP_Tools_Only_As_The_First_Layer.md) |
| Sandboxes and isolation | [W2 L5 12 Sandbox Code Mode](Week2_Lecture_5_Agent_Reliability/12_Sandbox_Code_Mode.md), [W2 L5 13 Sandbox Anthropic OpenAI Sandbox Thoughts](Week2_Lecture_5_Agent_Reliability/13_Sandbox_Anthropic_OpenAI_Sandbox_Thoughts.md), [W2 L3 17 Workspaces And Code Sandboxes In…](Week2_Lecture_3_MCP_MCP+Resources_Skills/17_Workspaces_And_Code_Sandboxes_In_Frameworks.md), [W2 L3 18 Where The Sandbox Attaches Tool…](Week2_Lecture_3_MCP_MCP+Resources_Skills/18_Where_The_Sandbox_Attaches_Tool_Node_Backend_Or_Run_Config.md), [W2 L3 20 Sandbox Against Jailbreak And Prompt…](Week2_Lecture_3_MCP_MCP+Resources_Skills/20_Sandbox_Against_Jailbreak_And_Prompt_Injection_Per_Tenant.md), [Lecture 2 09 tools prompt injection](Lecture_2_Context_Agents_md_Skills_Tools/9_tools_prompt_injection.md), [W2 L2 12 Sandbox For Agent Code Pi…](Week2_Lecture_2_Building_an_Agent/12_Sandbox_For_Agent_Code_Pi_And_Search_Execute.md) |
| Threat models and fleet risks | [Lecture 5 10 Fleet Lab Threat Model](Lecture_5_Workflows_not_tool_sets/10_Fleet_Lab_Threat_Model.md), [Lecture 5 14 Four Risks Before The First…](Lecture_5_Workflows_not_tool_sets/14_Four_Risks_Before_The_First_Run.md), [Lecture 5 15 Run Gate And Remaining Fleet…](Lecture_5_Workflows_not_tool_sets/15_Run_Gate_And_Remaining_Fleet_Risks.md), [W2 L2 17 Auto Penetration Testing Of My…](Week2_Lecture_2_Building_an_Agent/17_Auto_Penetration_Testing_Of_My_Agent.md) |
| Human approval | [W2 L1 04 HITL And Execution Isolation](Week2_Lecture_1_Agent_Primitives/04_HITL_And_Execution_Isolation.md), [W2 L1 14 Tool Approval Durable Waits](Week2_Lecture_1_Agent_Primitives/14_Tool_Approval_Durable_Waits.md), [W2 L3 16 Human Confirmation Across AG UI…](Week2_Lecture_3_MCP_MCP+Resources_Skills/16_Human_Confirmation_Across_AG-UI_A2A_And_MCP_Channels.md) |
| Evals, observability, replay | [W2 L1 16 Evals For Agent Changes](Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md), [W2 L5 01 GEval Scores Rubrics Code Checks…](Week2_Lecture_5_Agent_Reliability/01_GEval_Scores_Rubrics_Code_Checks_Come_First.md), [W2 L5 07 Strategy Runs Per Case Follow…](Week2_Lecture_5_Agent_Reliability/07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md), [W2 L5 08 A Campaign Runs In Three…](Week2_Lecture_5_Agent_Reliability/08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md), [W2 L5 09 A Flaky Case Is Read…](Week2_Lecture_5_Agent_Reliability/09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md), [W2 L5 14 Replay Is Evidence Only As…](Week2_Lecture_5_Agent_Reliability/14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md), [W2 L5 15 An LLM Reads Aggregates And…](Week2_Lecture_5_Agent_Reliability/15_An_LLM_Reads_Aggregates_And_Sampled_Traces_To_Propose_Findings_But_Code_Computes_The_Numbers_And_Every_Finding_Must_Pass_A_Check_Before_It_Becomes_A_Change.md), [W2 L5 17 An Eval Is Target Dataset…](Week2_Lecture_5_Agent_Reliability/17_An_Eval_Is_Target_Dataset_Cases_Scorer_And_Result_And_A_Good_One_Measures_A_Whole_Category_So_A_Score_Predicts_Cases_I_Have_Not_Written.md) |
| Outside checks and the agent proving its work | [W2 L4 18 Resource Is Protected Only Where…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md), [W2 L4 20 Loop Counter Stops A Run…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/20_Loop_Counter_Stops_A_Run_Only_An_Outside_Check_Says_It_Worked.md), [W3 L2 04 Done Is A Claim Until…](Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md), [W3 L2 21 Agent Verifies Browserbase AgentComputer](Week3_Lecture_2_SDLC_Development_Environment/21_Agent_Verifies_Browserbase_AgentComputer.md), [W3 L3 04 Verification Skills Generate The…](Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md), [W3 L3 05 Verification Skills Evidence When…](Week3_Lecture_3_AI_Native_Product_development/05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md), [W3 L4 01 Evidence Matches The Risk…](Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md), [W3 L4 05 Quality Gate By R Level](Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) |

### 5. Taxonomy and governance

Names, levels and written decisions that keep a team and its agents aligned.

| Topic | Notes |
|---|---|
| Decisions and principles | [W3 L2 01 ADRs Keep The Why In…](Week3_Lecture_2_SDLC_Development_Environment/01_ADRs_Keep_The_Why_In_The_Repo.md), [W3 L2 09 Principles And Structure Keep Agents…](Week3_Lecture_2_SDLC_Development_Environment/09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md), [W3 L2 10 DDD Over ADRs Works When…](Week3_Lecture_2_SDLC_Development_Environment/10_DDD_Over_ADRs_Works_When_The_Domain_Is_Complex_And_Code_Can_Carry_The_Model.md) |
| The agent map and the AI work guide | [W3 L2 02 AGENTS md Is A Map…](Week3_Lecture_2_SDLC_Development_Environment/02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md), [W3 L2 03 Primitive Pages Or An AI…](Week3_Lecture_2_SDLC_Development_Environment/03_Primitive_Pages_Or_An_AI_Work_Guide.md) |
| Levels: enforcement, doors, delegation risk | [W3 L2 05 Enforcement Has Levels And Text…](Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md), [W3 L2 06 PR Template Door Decides What…](Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md), [W3 L1 03 Risks Of Delegating Work to…](Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md), [W3 L4 03 AI Working Guide Levels Say Who…](Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md) |
| Naming the patterns: subagent, worker, A2A, team, swarm | [Lecture 2 12 subagents vs workers](Lecture_2_Context_Agents_md_Skills_Tools/12_subagents_vs_workers.md), [W2 L4 01 Five Reasons A Task Earns…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/01_Five_Reasons_A_Task_Earns_A_Subagent.md), [W2 L4 02 Worker And Judge Are Two…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md), [W2 L4 06 Leader Coordinator Worker](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/06_Leader_Coordinator_Worker.md), [W2 L4 07 Team Of Agents](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/07_Team_Of_Agents.md), [W2 L4 08 Swarm](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/08_Swarm.md), [W2 L4 12 A2A Client And Server Are…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/12_A2A_Client_And_Server_Are_Roles_Per_Task.md), [W2 L4 13 Agent Card Is What I…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/13_Agent_Card_Is_What_I_Publish.md) |
| Classification and decision models | [W2 L2 02 ClassificationModel vs DecisionModel](Week2_Lecture_2_Building_an_Agent/02_ClassificationModel_vs_DecisionModel.md), [Lecture 3 08 Decision Models Search And Memory](Lecture_3_Simplify_Codebase_&_Knowledge_Base/08_Decision_Models_Search_And_Memory.md) |
| Primitives and adapters | [W3 L1 07 Grokbot Subscriptions Primitive](Week3_Lecture_1_Product_Engineering/07_Grokbot_Subscriptions_Primitive.md), [W3 L1 08 Primitive vs Adapters](Week3_Lecture_1_Product_Engineering/08_Primitive_vs_Adapters.md) |

### 6. AI-native team and process

How people and agents work together day to day.

| Topic | Notes |
|---|---|
| Roles, delegation and judgment | [W3 L1 01 Coder Engineer Product Engineer](Week3_Lecture_1_Product_Engineering/01_Coder_Engineer_Product_Engineer.md), [W3 L1 09 Product Engineer vs Product Manager](Week3_Lecture_1_Product_Engineering/09_Product_Engineer_vs_Product_Manager.md), [W3 L1 10 Mind Map And Explain It…](Week3_Lecture_1_Product_Engineering/10_Mind_Map_And_Explain_It_Back.md), [W3 L1 11 Books For Product Engineers](Week3_Lecture_1_Product_Engineering/11_Books_For_Product_Engineers.md), [W3 L3 07 Research Phase Go As Far…](Week3_Lecture_3_AI_Native_Product_development/07_Research_Phase_Go_As_Far_As_I_Can_Verify_Not_As_Far_As_The_Agent_Reaches.md), [W3 L3 08 Product Engineer Position Within…](Week3_Lecture_3_AI_Native_Product_development/08_Product_Engineer_Position_Within_Organization.md) |
| Connecting the agent to the data | [W3 L1 02 Connecting Agent To The Data](Week3_Lecture_1_Product_Engineering/02_Connecting_Agent_To_The_Data.md) |
| Knowledge base for agents | [Lecture 3 01 Simplify First Knowledge Guardrails](Lecture_3_Simplify_Codebase_&_Knowledge_Base/01_Simplify_First_Knowledge_Guardrails.md), [Lecture 3 05 Knowledge As Files For Agents](Lecture_3_Simplify_Codebase_&_Knowledge_Base/05_Knowledge_As_Files_For_Agents.md), [Lecture 3 11 Knowledge Base Problems And Known…](Lecture_3_Simplify_Codebase_&_Knowledge_Base/11_Knowledge_Base_Problems_And_Known_Techniques.md), [Lecture 3 14 Broader Context Task Board](Lecture_3_Simplify_Codebase_&_Knowledge_Base/14_Broader_Context_Task_Board.md) |
| Asking the right questions first | [Lecture 3 02 Dumb Questions Rule](Lecture_3_Simplify_Codebase_&_Knowledge_Base/02_Dumb_Questions_Rule.md), [Lecture 3 03 Agent Asks Dumb Questions](Lecture_3_Simplify_Codebase_&_Knowledge_Base/03_Agent_Asks_Dumb_Questions.md), [Lecture 3 04 Ask Why](Lecture_3_Simplify_Codebase_&_Knowledge_Base/04_Ask_Why.md), [W3 L2 08 Grill With Docs Interviews The…](Week3_Lecture_2_SDLC_Development_Environment/08_Grill_With_Docs_Interviews_The_Plan_And_Writes_The_Docs.md) |
| Team tool stack and automation | [Lecture 4 04 Computers md Fleet Infrastructure](Lecture_4_Harness/04_Computers_md_Fleet_Infrastructure.md), [Lecture 4 09 Teamwork Knowledge Base Tool Stack](Lecture_4_Harness/09_Teamwork_Knowledge_Base_Tool_Stack.md), [Lecture 4 10 Automation Repository Agents](Lecture_4_Harness/10_Automation_Repository_Agents.md), [Lecture 4 11 Cloud Coding Agents](Lecture_4_Harness/11_Cloud_Coding_Agents.md) |
| Fleets and orchestration | [Lecture 4 07 Multi Agent Coordination](Lecture_4_Harness/07_Multi_Agent_Coordination.md), [Lecture 4 13 Herdr vs Orca Agent Orchestration](Lecture_4_Harness/13_Herdr_vs_Orca_Agent_Orchestration.md), [Lecture 4 14 What Agent Fleets Need Beyond…](Lecture_4_Harness/14_What_Agent_Fleets_Need_Beyond_Spawning.md), [Lecture 5 06 Run The Fleet On A…](Lecture_5_Workflows_not_tool_sets/06_Run_The_Fleet_On_A_Remote_Seat.md), [Lecture 5 07 Herdr Or Orca For My…](Lecture_5_Workflows_not_tool_sets/07_Herdr_Or_Orca_For_My_Fleet.md), [Lecture 5 09 Local Fleet Lab Sandboxes And…](Lecture_5_Workflows_not_tool_sets/09_Local_Fleet_Lab_Sandboxes_And_Worktrees.md) |
| Agent-first lab and the AI factory | [W3 L2 17 AI Factory And Code Lenses](Week3_Lecture_2_SDLC_Development_Environment/17_AI_Factory_And_Code_Lenses.md), [W3 L2 18 Lab Interactive Experiments Agent First…](Week3_Lecture_2_SDLC_Development_Environment/18_Lab_Interactive_Experiments_Agent-First_Approach.md), [Lecture 5 03 The Gap Build Speed Vs…](Lecture_5_Workflows_not_tool_sets/03_The_Gap_Build_Speed_Vs_Keeping_Up.md), [Lecture 5 05 Agents Maintain The Tools I…](Lecture_5_Workflows_not_tool_sets/05_Agents_Maintain_The_Tools_I_Review.md) |
| Scaling past one machine | [W3 L3 09 Cloud Agents](Week3_Lecture_3_AI_Native_Product_development/09_Cloud_Agents.md), [Lecture 4 11 Cloud Coding Agents](Lecture_4_Harness/11_Cloud_Coding_Agents.md) |

### 7. SDLC and pull request review

From the ticket to the merge: quality, evidence, review, and showing what changed.

| Topic | Notes |
|---|---|
| Quality before the pull request | [W3 L1 04 PR Quality Starts In The…](Week3_Lecture_1_Product_Engineering/04_PR_Quality_Starts_In_The_Ticket.md), [W3 L1 05 Change Quality Recommendations](Week3_Lecture_1_Product_Engineering/05_Change_Quality_Recommendations.md), [W3 L1 06 Done Means The User Can](Week3_Lecture_1_Product_Engineering/06_Done_Means_The_User_Can.md), [W3 L4 02 A Ticket For An Agent…](Week3_Lecture_4_Verify_Outcome/02_JIRA_Ticket_What_To_Add_And_Why.md) |
| Evidence, the PR template, CodeRabbit checks | [W3 L2 04 Done Is A Claim Until…](Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md), [W3 L2 06 PR Template Door Decides What…](Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md), [W3 L2 07 CodeRabbit Checks The Description And…](Week3_Lecture_2_SDLC_Development_Environment/07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md) |
| Review before the merge | [Lecture 5 02 Merge Review Second Pair Of…](Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md), [Lecture 5 11 Reviewer Agent And Revision Loop](Lecture_5_Workflows_not_tool_sets/11_Reviewer_Agent_And_Revision_Loop.md), [Lecture 5 12 The Way Back After The…](Lecture_5_Workflows_not_tool_sets/12_The_Way_Back_After_The_Merge.md), [Lecture 5 13 How The Sol Loop Got…](Lecture_5_Workflows_not_tool_sets/13_How_The_Sol_Loop_Got_Here.md) |
| Deterministic review flow and the skill blueprint | [W3 L3 01 PR Review Deterministic Skills](Week3_Lecture_3_AI_Native_Product_development/01_PR_Review_Deterministic_Skills.md), [W3 L3 02 PR Review Skill Blueprint](Week3_Lecture_3_AI_Native_Product_development/02_PR_Review_Skill_Blueprint.md) |
| Several reviewers and what industry does | [W3 L3 03 Several Reviewers Find Different Things…](Week3_Lecture_3_AI_Native_Product_development/03_Several_Reviewers_Find_Different_Things_Up_To_A_Point.md) |
| Showing a change | [W3 L2 11 Anatomy Skill Draws An Idea…](Week3_Lecture_2_SDLC_Development_Environment/11_Anatomy_Skill_Draws_An_Idea_As_A_Working_Machine_At_A_High_Cost.md), [W3 L2 12 Show Me Skill Replaces Prose…](Week3_Lecture_2_SDLC_Development_Environment/12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md), [W3 L2 13 An Interactive Review Page Lets…](Week3_Lecture_2_SDLC_Development_Environment/13_An_Interactive_Review_Page_Lets_The_Human_Judge_A_Change_Before_It_Is_Built.md), [W3 L2 14 CodeRabbitExplain vs GithubImage vs PlaywrightToHaveScreenshot…](Week3_Lecture_2_SDLC_Development_Environment/14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md), [W3 L2 15 One Map With Zoom Levels…](Week3_Lecture_2_SDLC_Development_Environment/15_One_Map_With_Zoom_Levels_Counts_And_A_Lens_Lets_Me_Move_Between_Levels.md), [W3 L2 16 Show Diff Change Tools](Week3_Lecture_2_SDLC_Development_Environment/16_Show_Diff_Change_Tools.md), [W3 L4 04 The system-diff skill](Week3_Lecture_4_Verify_Outcome/04_System_Diff_Skill.md) |
| Exploring with trees and swarms | [W3 L2 19 Chain Tree Graph Of Thoughts…](Week3_Lecture_2_SDLC_Development_Environment/19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md), [W3 L2 20 Arena Swarm ToT GoT And…](Week3_Lecture_2_SDLC_Development_Environment/20_Arena_Swarm_ToT_GoT_And_LangGraph.md), [W3 L3 06 Background Agents Find Edge Cases…](Week3_Lecture_3_AI_Native_Product_development/06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md) |
| Feedback and signals for agents | [W3 L3 10 Feedback Structures For Agents](Week3_Lecture_3_AI_Native_Product_development/10_Feedback_Structures_For_Agents.md), [W3 L3 05 Verification Skills Evidence](Week3_Lecture_3_AI_Native_Product_development/05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) |
| Gating, guardrails, confidence and trust | [W3 L4 01 Evidence Matches The Risk…](Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md), [W3 L4 03 AI Working Guide Levels Say Who…](Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md), [W3 L2 04 Done Is A Claim Until…](Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md), [W3 L2 05 Enforcement Has Levels And Text…](Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md), [W3 L2 06 PR Template Door Decides What…](Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md), [W3 L2 07 CodeRabbit Checks The Description And…](Week3_Lecture_2_SDLC_Development_Environment/07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md), [W3 L1 03 Risks Of Delegating Work to…](Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md), [W2 L5 05 Guardrails Sit At Intervention Points…](Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md), [W3 L4 05 Quality Gate By R Level](Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) |

## Where to find what

For a topic that runs across lectures. Each link opens one note, and the folder README shows its neighbors.

| Topic | Notes |
|---|---|
| MCP resources, instructions, events, apps | [W2 L3 01](Week2_Lecture_3_MCP_MCP+Resources_Skills/01_MCP_Resources_Static_Context_And_Sampling.md), [W2 L3 08](Week2_Lecture_3_MCP_MCP+Resources_Skills/08_MCP_Server_Instructions_And_Harness_Support.md), [W2 L3 13](Week2_Lecture_3_MCP_MCP+Resources_Skills/13_MCP_Events_And_Lifecycle_Hooks.md), [W2 L3 15](Week2_Lecture_3_MCP_MCP+Resources_Skills/15_MCP_Apps_And_The_Lecturers_Preview_Tool.md) |
| Skills: design, routing, sharing, search | [Lecture 2 05](Lecture_2_Context_Agents_md_Skills_Tools/5_skills.md), [Lecture 2 06](Lecture_2_Context_Agents_md_Skills_Tools/6_router_skills.md), [W2 L1 02](Week2_Lecture_1_Agent_Primitives/02_Rethinking_The_Skills.md), [Lecture 5 08](Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md), [Lecture 4 18](Lecture_4_Harness/18_Sharing_Approved_Skills_AI_Marketplace.md), [W2 L3 03](Week2_Lecture_3_MCP_MCP+Resources_Skills/03_MCP_Skills_And_Tools.md), [W2 L3 04](Week2_Lecture_3_MCP_MCP+Resources_Skills/04_Router_Skill_Across_MCP_Server_Skills_And_Harness.md), [W2 L3 06](Week2_Lecture_3_MCP_MCP+Resources_Skills/06_Search_Over_Skills_Instead_Of_Listing_Them.md) |
| Tools: schemas, errors, loading, search, code mode | [Lecture 1 10](Lecture_1_Mechanics_Behind_Generative_AI/10_code_mode.md), [Lecture 2 08](Lecture_2_Context_Agents_md_Skills_Tools/8_tools_native_and_external.md), [Lecture 2 11](Lecture_2_Context_Agents_md_Skills_Tools/11_tool_upfront_vs_tool_discovery.md), [W2 L1 08](Week2_Lecture_1_Agent_Primitives/08_Tool_Search_Instead_Of_Many_Tools.md), [W2 L1 25](Week2_Lecture_1_Agent_Primitives/25_Tool_Execution_Instead_Of_Tool_Calls.md), [W2 L2 15](Week2_Lecture_2_Building_an_Agent/15_Tool_Navigation_And_Flexibility.md), [W2 L3 09](Week2_Lecture_3_MCP_MCP+Resources_Skills/09_MCP_Tools_Loading_And_Code_Mode_With_Many_Servers.md) |
| Tool results and hints | [Lecture 2 10](Lecture_2_Context_Agents_md_Skills_Tools/10_tool_results_context_to_file_and_back.md), [W2 L2 19](Week2_Lecture_2_Building_an_Agent/19_Evict_Tool_Results_To_Memory_By_Reference.md), [W2 L2 20](Week2_Lecture_2_Building_an_Agent/20_Repair_Tool_Calls_Before_A_Step_Is_Spent.md), [W2 L3 05](Week2_Lecture_3_MCP_MCP+Resources_Skills/05_HATEOAS_In_MCP_Tool_Results_Spotify_Example.md) |
| Context window, caching, compaction | [Lecture 2 04](Lecture_2_Context_Agents_md_Skills_Tools/4_context_window.md), [W2 L1 06](Week2_Lecture_1_Agent_Primitives/06_Context_Window_And_Compaction.md), [W2 L1 24](Week2_Lecture_1_Agent_Primitives/24_KV_Cache_And_Prompt_Caching.md), [W2 L2 09](Week2_Lecture_2_Building_an_Agent/09_Cache_Hit_Rate_And_P90_Latency.md), [W2 L2 10](Week2_Lecture_2_Building_an_Agent/10_Cache_And_Context_Window.md) |
| Memory | [W2 L1 10](Week2_Lecture_1_Agent_Primitives/10_Memory.md), [W2 L1 11](Week2_Lecture_1_Agent_Primitives/11_Memory_Known_Problems.md), [W2 L1 13](Week2_Lecture_1_Agent_Primitives/13_Memory_Operations.md), [W2 L2 16](Week2_Lecture_2_Building_an_Agent/16_Memory_Centric_Approach_With_Events.md) |
| System prompt and instructions | [W2 L1 01](Week2_Lecture_1_Agent_Primitives/01_Advanced_Prompt_Techniques.md), [W2 L1 05](Week2_Lecture_1_Agent_Primitives/05_Instructions_Five_Parts_And_Enforcement.md), [W2 L3 10](Week2_Lecture_3_MCP_MCP+Resources_Skills/10_Sys_Prompt_vs_Skills_Content_And_Threats.md), [W2 L3 11](Week2_Lecture_3_MCP_MCP+Resources_Skills/11_How_To_Adjust_System_Prompt_And_Make_It_Flexible.md) |
| Harness, loop, hooks | [Lecture 1 05](Lecture_1_Mechanics_Behind_Generative_AI/05_lesson_harnesses_providers_steering.md), [Lecture 2 01](Lecture_2_Context_Agents_md_Skills_Tools/1_Harness.md), [Lecture 2 03](Lecture_2_Context_Agents_md_Skills_Tools/3_lifecycle_hooks.md), [W2 L1 18](Week2_Lecture_1_Agent_Primitives/18_Harness_Around_The_Loop.md), [W2 L1 20](Week2_Lecture_1_Agent_Primitives/20_Loop_Hooks_Declared.md), [Lecture 4 01](Lecture_4_Harness/01_Harness_Lock-in_Keep_Doors_Open.md), [W3L1 07](Week3_Lecture_1_Product_Engineering/07_Grokbot_Subscriptions_Primitive.md) |
| Sandboxes and security | [Lecture 2 09](Lecture_2_Context_Agents_md_Skills_Tools/9_tools_prompt_injection.md), [W2 L5 05](Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md), [W2 L5 10](Week2_Lecture_5_Agent_Reliability/10_Every_Tool_Call_Passes_Four_Code_Checks_Shape_Value_State_And_Approval_Because_A_Model_Schema_Does_Not_Enforce_Ranges.md), [W2 L5 11](Week2_Lecture_5_Agent_Reliability/11_Pydantic_Validates_The_Tool_Boundary_PydanticAI_Is_Not_Needed_And_It_Protects_Tool_Search_Code_Execution_Memory_And_MCP_Tools_Only_As_The_First_Layer.md), [W2 L5 12](Week2_Lecture_5_Agent_Reliability/12_Sandbox_Code_Mode.md), [W2 L5 13](Week2_Lecture_5_Agent_Reliability/13_Sandbox_Anthropic_OpenAI_Sandbox_Thoughts.md), [W2 L2 12](Week2_Lecture_2_Building_an_Agent/12_Sandbox_For_Agent_Code_Pi_And_Search_Execute.md), [W2 L2 17](Week2_Lecture_2_Building_an_Agent/17_Auto_Penetration_Testing_Of_My_Agent.md), [Lecture 5 10](Lecture_5_Workflows_not_tool_sets/10_Fleet_Lab_Threat_Model.md), [W2 L3 17](Week2_Lecture_3_MCP_MCP+Resources_Skills/17_Workspaces_And_Code_Sandboxes_In_Frameworks.md), [W2 L3 20](Week2_Lecture_3_MCP_MCP+Resources_Skills/20_Sandbox_Against_Jailbreak_And_Prompt_Injection_Per_Tenant.md), [W3L1 02](Week3_Lecture_1_Product_Engineering/02_Connecting_Agent_To_The_Data.md), [W3L1 03](Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md) |
| Human approval and confirmation | [W2 L1 14](Week2_Lecture_1_Agent_Primitives/14_Tool_Approval_Durable_Waits.md), [W2 L3 15](Week2_Lecture_3_MCP_MCP+Resources_Skills/15_MCP_Apps_And_The_Lecturers_Preview_Tool.md), [W2 L3 16](Week2_Lecture_3_MCP_MCP+Resources_Skills/16_Human_Confirmation_Across_AG-UI_A2A_And_MCP_Channels.md), [W3L1 03](Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md) |
| Workflows and durable runs | [W2 L2 26](Week2_Lecture_2_Building_an_Agent/26_Million_Steps_Need_Tiny_Agents_Voting_And_Discarding.md), [W2 L2 06](Week2_Lecture_2_Building_an_Agent/06_Workflow_vs_LangGraph.md), [W2 L2 22](Week2_Lecture_2_Building_an_Agent/22_Long_Horizon_Runs_Concurrency_Durability_Watchers.md), [W2 L2 24](Week2_Lecture_2_Building_an_Agent/24_Pi_Durable_How_It_Recovers_Long_Running_Tasks.md), [W2 L1 03](Week2_Lecture_1_Agent_Primitives/03_Agent_Loop_Stop_Limits_Recovery.md), [Lecture 5 01](Lecture_5_Workflows_not_tool_sets/01_Skill_Or_Agent_For_Explore_Loops.md), [W3L1 07](Week3_Lecture_1_Product_Engineering/07_Grokbot_Subscriptions_Primitive.md), [W3L1 08](Week3_Lecture_1_Product_Engineering/08_Primitive_vs_Adapters.md) |
| Fleets and orchestration | [Lecture 4 07](Lecture_4_Harness/07_Multi_Agent_Coordination.md), [Lecture 4 13](Lecture_4_Harness/13_Herdr_vs_Orca_Agent_Orchestration.md), [Lecture 4 14](Lecture_4_Harness/14_What_Agent_Fleets_Need_Beyond_Spawning.md), [Lecture 5 06](Lecture_5_Workflows_not_tool_sets/06_Run_The_Fleet_On_A_Remote_Seat.md), [Lecture 5 09](Lecture_5_Workflows_not_tool_sets/09_Local_Fleet_Lab_Sandboxes_And_Worktrees.md) |
| Models, routing and cost | [Lecture 4 08](Lecture_4_Harness/08_Settings_Model_Routing_Cost.md), [Lecture 4 17](Lecture_4_Harness/17_Cost_Per_Task.md), [W2 L2 01](Week2_Lecture_2_Building_an_Agent/01_LLM_vs_Classification.md), [W2 L2 11](Week2_Lecture_2_Building_an_Agent/11_Model_Routing_In_LangGraph.md), [W2 L2 13](Week2_Lecture_2_Building_an_Agent/13_LLM_Adapters_And_Gateway.md) |
| Evals and review | [W2 L1 15](Week2_Lecture_1_Agent_Primitives/15_Trace_A_Run_And_Size_Its_Step_Limit.md), [W2 L1 16](Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md), [Lecture 5 02](Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md), [W2 L3 12](Week2_Lecture_3_MCP_MCP+Resources_Skills/12_Self_Evolution_Of_Harness_On_Event.md), [W2 L5 01](Week2_Lecture_5_Agent_Reliability/01_GEval_Scores_Rubrics_Code_Checks_Come_First.md), [W2 L5 02](Week2_Lecture_5_Agent_Reliability/02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md), [W2 L5 03](Week2_Lecture_5_Agent_Reliability/03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md), [W2 L5 07](Week2_Lecture_5_Agent_Reliability/07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md), [W2 L5 08](Week2_Lecture_5_Agent_Reliability/08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md), [W2 L5 09](Week2_Lecture_5_Agent_Reliability/09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md), [W2 L5 14](Week2_Lecture_5_Agent_Reliability/14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md), [W2 L5 04](Week2_Lecture_5_Agent_Reliability/04_Local_Eval_Stack_With_Only_The_Judge_Endpoint_Exposed.md), [W3L1 04](Week3_Lecture_1_Product_Engineering/04_PR_Quality_Starts_In_The_Ticket.md), [W3L1 05](Week3_Lecture_1_Product_Engineering/05_Change_Quality_Recommendations.md), [W3L1 06](Week3_Lecture_1_Product_Engineering/06_Done_Means_The_User_Can.md) |
| Knowledge base | [Lecture 3 01](Lecture_3_Simplify_Codebase_&_Knowledge_Base/01_Simplify_First_Knowledge_Guardrails.md), [Lecture 3 05](Lecture_3_Simplify_Codebase_&_Knowledge_Base/05_Knowledge_As_Files_For_Agents.md), [Lecture 3 13](Lecture_3_Simplify_Codebase_&_Knowledge_Base/13_Knowledge_Skill_Anatomy.md), [Lecture 5 05](Lecture_5_Workflows_not_tool_sets/05_Agents_Maintain_The_Tools_I_Review.md) |
| Verification, edge cases, research phase, signals (W3 L3) | [W3 L3 04](Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md), [W3 L3 06](Week3_Lecture_3_AI_Native_Product_development/06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md), [W3 L3 07](Week3_Lecture_3_AI_Native_Product_development/07_Research_Phase_Go_As_Far_As_I_Can_Verify_Not_As_Far_As_The_Agent_Reaches.md), [W3 L3 10](Week3_Lecture_3_AI_Native_Product_development/10_Feedback_Structures_For_Agents.md) |
| Evidence by risk, tickets for agents, confidence, trust and system diff (W3 L4) | [W3 L4 01 Evidence Matches The Risk…](Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md), [W3 L4 02 A Ticket For An Agent…](Week3_Lecture_4_Verify_Outcome/02_JIRA_Ticket_What_To_Add_And_Why.md), [W3 L4 03 AI Working Guide Levels Say Who…](Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md), [W3 L4 04 The System Diff Skill](Week3_Lecture_4_Verify_Outcome/04_System_Diff_Skill.md), [W3 L4 05 Quality Gate By R Level](Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) |

## Example skills

### Example skills I keep

These are pinned, verbatim copies of other people's skills, kept as examples of good structure. They sit in `.claude/skills/`, where Claude Code loads project skills, so the model can read them. Each has a `SOURCE.md` with the repository, commit, version and license. Read the code before you run anything. The status of each copy is in [CHANGELOG.md](CHANGELOG.md).

| Folder | What it is |
|---|---|
| [.claude/skills/explainer/](.claude/skills/explainer/SOURCE.md) | The `explainer` skill: Markdown with data blocks to an interactive HTML page |
| [.claude/skills/anatomy/](.claude/skills/anatomy/SOURCE.md) | The `anatomy` skill: draws an idea as an isometric SVG figure. A pinned copy |
| [.claude/skills/knowledge/](.claude/skills/knowledge/SOURCE.md) | The `knowledge` skill: designs a knowledge base and leaves it a skill of its own |
| [.claude/skills/system-diff/](.claude/skills/system-diff/SOURCE.md) | The `system-diff` skill by overment: one gray HTML page per PR, five layers, a checker script. A pinned copy, scripts read and not run |

### Example skills I wrote

| Folder | What it is |
|---|---|
| [.claude/skills/review-loop/](.claude/skills/review-loop/README.md) | A `review-loop` skill and a read-only `review-second-eyes` agent (`model: claude-sonnet-5-5` in its header): independent review before the PR, then the PR until CI and bots are green, `MAX = 3` rounds per loop, no merge. Built from [Lecture 5: 02](Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md). |
| [.claude/skills/feature-map/](.claude/skills/feature-map/SKILL.md) | `feature-map`: build a map of features with labelled links, list what a change touches, record what a fix taught. The map of these notes is in [docs/feature-map/](docs/feature-map/README.md) |
| [.claude/skills/create-verification-skill/](.claude/skills/create-verification-skill/SKILL.md), [.claude/skills/maintain-verification-skill/](.claude/skills/maintain-verification-skill/SKILL.md) | My versions of the pstack verification skills, adapted for Claude Code with a deliberate-break check, reuse of existing tests and a user yes before any launch. Based on [W3 L3 04](Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) and [05](Week3_Lecture_3_AI_Native_Product_development/05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) |
| [.agents/fleet-lab/](.agents/fleet-lab/README.md) | `fleet-plan`, `fleet-run` and `fleet-worker` skills for Pi and Claude Code, a Pi runner script (a worktree per item, `xargs -P` cap), a Claude worker agent with `isolation: worktree`, and an installer that puts the skills in `.agents/skills/` with `.claude/skills/` symlinks. Built from [Lecture 5: 09](Lecture_5_Workflows_not_tool_sets/09_Local_Fleet_Lab_Sandboxes_And_Worktrees.md). Windows versions (`install.ps1`, `run-pi-workers.ps1`). Shell logic tested with a stub `pi`. No model run yet. Read [Lecture 5: 10](Lecture_5_Workflows_not_tool_sets/10_Fleet_Lab_Threat_Model.md) before any run |

## The lecturer's reference setup

The tools and workflows the lecturer names across the lectures. They show what the course aims at. They are the lecturer's choices, not my recommendations, and I have not checked each tool's fit. Each section names the lecture it comes from.

### Tool stack the MEGA team uses (S01E04)

| Category | Tools |
|---|---|
| Observability and product telemetry | [PostHog](https://posthog.com/), [Axiom](https://axiom.co/docs) |
| Build, storage and remote reach | [Vercel](https://vercel.com/), [Minio](https://www.min.io/), [Depot](https://depot.dev/), [Cloudflare](https://www.cloudflare.com/) with [Alchemy](https://alchemy.run/), [Tailscale](https://tailscale.com/), [UploadThing](https://uploadthing.com/) |
| Agent surfaces and harnesses | [Pi](https://pi.dev/), [Herdr](https://herdr.dev/), [Moshi](https://getmoshi.app/), [OpenRouter](https://openrouter.com/) |
| Typed app substrate | [XState](https://stately.ai/docs/xstate), [Effect](https://effect.website/), [oxlint](https://oxc.rs/), [mdsvex](https://svelte.dev/docs/cli/mdsvex) |
| Auth and backend | [Clerk](https://clerk.com/), [Convex](https://www.convex.dev/) |
| Work the agent can write | [Linear](https://linear.app/), [Stripe](https://stripe.com/), [Resend](https://resend.com/), [Attio](https://attio.com/) |
| Design | [Paper](https://paper.design/), [Figma](https://figma.com/) |

The lecturer says not everything on the list will be useful for everyone. It is also a source of inspiration for finding new tools and refreshing a stack. My reading of why each category matters for agents is in [Lecture 4: 09 Teamwork](Lecture_4_Harness/09_Teamwork_Knowledge_Base_Tool_Stack.md).

### Automated workflows that run in the background (S01E04)

Agents that integrate with GitHub: [Claude Code](https://code.claude.com/docs/en/github-actions), [Cursor](https://cursor.com/docs/cli/github-actions), [Devin](https://devin.ai/) and [CodeRabbit](https://www.coderabbit.ai/). They can be called in GitHub comments and pull requests, and events in the repository can trigger them. The lecturer lists these uses:

1. Keep documentation, a knowledge base, or even the entire website up to date
2. Convert an issue into a pull request enriched with the necessary context
3. Review pull requests as soon as they are created and leave a brief comment ([pr-review-rules example](https://github.com/MEGA-DOT-DEV/examples/tree/main/examples/pr-review-rules))
4. Autonomously fix small bugs and publish the changes
5. Detect issues in code and dependencies
6. Assign pull requests to the person responsible for a given feature
7. Gather data from external systems or even from people
8. Handle routine tasks such as cleaning up dead code

My notes on these uses, with triggers and the human review step, are in [Lecture 4: 10 Automation](Lecture_4_Harness/10_Automation_Repository_Agents.md).

### Repository the lecturer asks to study (S01E04)

[overment/limen](https://github.com/overment/limen) is a working coordinator, workers and supervisor setup built from plain text files, git worktrees, Pi extensions and Herdr, with a small CLI. The lecturer says that if one thing is taken from S01E04, it should be this: play with the repository, chat about it with an AI agent, and extract ideas or modify it to fit your needs. His steps to apply it:

1. Run `limen init`
2. Shape `vision.md` and `styleguide.md` together with an agent
3. Install Pi and Herdr
4. Open Pi and ask it to implement something

limen runs on macOS and Linux. My notes read the commit `01fc400`: [Lecture 4: 07 Multi-agent coordination](Lecture_4_Harness/07_Multi_Agent_Coordination.md) describes the design, and [15 Pi and limen behind the scenes](Lecture_4_Harness/15_Pi_Limen_Behind_The_Scenes.md) covers how to try it and the ideas I take from it.

### Skills and workflows the lecturer names (S01E05)

| Name | What it does | Notes |
|---|---|---|
| sol-loop | Asks a second model family to review a change, fixes, repeats up to three loops, then files a PR | [13](Lecture_5_Workflows_not_tool_sets/13_How_The_Sol_Loop_Got_Here.md#2-how-the-sol-loop-got-here-seven-edits) |
| File PR | Files a concise PR with a good title and description, using bad and good examples | [08](Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md) |
| Babysit PR, watch pull request | Keeps watching a PR until reviewers and CI are green | [08](Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md) |
| File upload | Shows a video in a PR without committing it to the repo | [08](Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md) |
| PR comment skill | Makes an agent say that it, and which model, wrote a comment | [08](Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md) |
| Full Send, Full Stop | Workflow skills: to a merged PR, or to a PR ready for me | [08](Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md) |
| Nightly PR triage | A scheduled prompt: cheap delegates audit PRs, strong delegates verify, a list of eight or fewer | [04](Lecture_5_Workflows_not_tool_sets/04_Executable_Markdown_Skills_As_Programs.md) |
| [T3 Code](https://github.com/pingdotgg/t3code) | The lecturer's GUI harness for Codex, Claude and others | [13](Lecture_5_Workflows_not_tool_sets/13_How_The_Sol_Loop_Got_Here.md#2-how-the-sol-loop-got-here-seven-edits) |
| [Matt Pocock's skills](https://github.com/mattpocock/skills) | Includes the grilling skill used to settle a plan with the agent | [08](Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md) |

### Tools the lecturer names (S02E01)

| Name | What it does | Notes |
|---|---|---|
| [AI SDK](https://vercel.com/ai-sdk) | Vercel's TypeScript toolkit for multi-provider model calls, tools and agent loops. The lecturer prefers official SDKs over it | [21](Week2_Lecture_1_Agent_Primitives/21_AI_SDK_Or_Official_SDKs.md) |
| [Pi](https://github.com/earendil-works/pi) | Minimal terminal agent harness, loop in `packages/agent` | [19](Week2_Lecture_1_Agent_Primitives/19_Pi_LangGraph_DeepSeek_Harnesses.md), [20](Week2_Lecture_1_Agent_Primitives/20_Loop_Hooks_Declared.md) |
| [Goose](https://github.com/aaif-goose/goose) | Open-source agent harness named as a loop implementation | [03](Week2_Lecture_1_Agent_Primitives/03_Agent_Loop_Stop_Limits_Recovery.md) (loop source not read) |
| DeepSeek Harness paper ([arXiv 2608.25512](https://arxiv.org/abs/2608.25512)) | A composability paper, not an agent harness | [19](Week2_Lecture_1_Agent_Primitives/19_Pi_LangGraph_DeepSeek_Harnesses.md) |
| [mem0](https://mem0.ai/), [supermemory](https://supermemory.ai/), [Hindsight](https://hindsight.vectorize.io/), [lamarck](https://github.com/johnlindquist/lamarck) | Agent memory projects | [10](Week2_Lecture_1_Agent_Primitives/10_Memory.md) |
| [Treg](https://github.com/superdesigndev/treg) | Hosted proxy and registry for external tools | [09](Week2_Lecture_1_Agent_Primitives/09_Tool_Search_And_Proxy_Gateway.md) |
| [Mastra](https://mastra.ai/) | Agent framework used in the transcript demo, worked example only | [15](Week2_Lecture_1_Agent_Primitives/15_Trace_A_Run_And_Size_Its_Step_Limit.md), [16](Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md) |

### Tools the lecturer names (S02E02)

| Name | What it does | Notes |
|---|---|---|
| Jev ([LLM Gateway docs](https://docs.llmgateway.io/features/system-one)) | TypeSafe's hosted decision model: typed answers with per-option probabilities | [01](Week2_Lecture_2_Building_an_Agent/01_LLM_vs_Classification.md), [04](Week2_Lecture_2_Building_an_Agent/04_Jev_And_Microsoft_Decision_1.md) |
| [Microsoft-Decision-1](https://ai.azure.com/catalog/models/Microsoft-Decision-1) | Microsoft's decision model on Foundry, Qwen3.5-9B post-trained, preview. Not named by the lecturer, added as the Azure counterpart | [04](Week2_Lecture_2_Building_an_Agent/04_Jev_And_Microsoft_Decision_1.md) |
| [Mastra](https://mastra.ai/) | Framework with `createStep`, suspend and resume, named in the S02E02 article and the transcript demo | [06](Week2_Lecture_2_Building_an_Agent/06_Workflow_vs_LangGraph.md) |
| [OpenRouter](https://openrouter.com/), [Amazon Bedrock](https://aws.amazon.com/bedrock/model-choice/), [Azure AI Foundry](https://azure.microsoft.com/en-us/products/ai-foundry/models) | Provider gateways named in the S02E02 article | Not yet covered |
| [pi-durable](https://github.com/earendil-works/pi/tree/main/packages/durable), [pi-until](https://github.com/joelhooks/pi-until) | Durable execution and watchers for Pi, named in the S02E02 article | Not yet covered |

### Tools the lecturer names (S02E03)

| Name | What it does | Notes |
|---|---|---|
| [Streamable MCP server template](https://github.com/iceener/streamable-mcp-server-template) | The lecturer's TypeScript template for MCP servers | [01](Week2_Lecture_3_MCP_MCP+Resources_Skills/01_MCP_Resources_Static_Context_And_Sampling.md) (not read) |
| [Spotify MCP server](https://github.com/iceener/spotify-streamable-mcp-server) | The lecturer's personal MCP server, used as the example of shaping tools | [05](Week2_Lecture_3_MCP_MCP+Resources_Skills/05_HATEOAS_In_MCP_Tool_Results_Spotify_Example.md) |
| [Goose](https://github.com/aaif-goose/goose) | Client in the transcript that shows an MCP elicitation form | [15](Week2_Lecture_3_MCP_MCP+Resources_Skills/15_MCP_Apps_And_The_Lecturers_Preview_Tool.md) (elicitation compared with MCP Apps) |
| [Mastra](https://mastra.ai/) | Framework in the transcript for MCP resources, code mode and skills | [01](Week2_Lecture_3_MCP_MCP+Resources_Skills/01_MCP_Resources_Static_Context_And_Sampling.md) (resources), [17](Week2_Lecture_3_MCP_MCP+Resources_Skills/17_Workspaces_And_Code_Sandboxes_In_Frameworks.md) (workspace) |

### Tools and skills the lecture names (S03E01)

| Name | What it does | Notes |
|---|---|---|
| [unknown-unknowns skill](https://github.com/overment/skills/tree/main/skills/unknown-unknowns) | Suggests questions I did not know to ask | [10](Week3_Lecture_1_Product_Engineering/10_Mind_Map_And_Explain_It_Back.md) |
| Review and Recommend skill (Kent) | Gathers context, lists options with effort and one-way or two-way door, recommends one | Not yet covered |
| [Grok Bot](https://docs.grok.com/grok-bot/routine-triggers) | Routines woken by triggers, the example for the Subscriptions primitive | [07](Week3_Lecture_1_Product_Engineering/07_Grokbot_Subscriptions_Primitive.md) |
| [Agent Ready](https://www.agentready.org/) | Named for looking at what existing systems can offer agents | Not yet covered |

### Tools and skills the lecture names (S03E03)

| Name | What it does | Notes |
|---|---|---|
| [create-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md), [maintain-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/maintain-verification-skill/SKILL.md) | Generate a skill that drives my app, and keep its feature map honest | [W3 L3 04](Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) |
| CodeRabbit, Bugbot, Devin | AI reviewers that find different things | [W3 L3 03](Week3_Lecture_3_AI_Native_Product_development/03_Several_Reviewers_Find_Different_Things_Up_To_A_Point.md) |
| [Claude Code cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web), [Codex cloud](https://learn.chatgpt.com/docs/cloud) | Cloud agents for work beyond one machine | [W3 L3 09](Week3_Lecture_3_AI_Native_Product_development/09_Cloud_Agents.md) |
| [security-audit skill](https://github.com/cloudflare/security-audit-skill), [Sentry](https://sentry.io/) | Scheduled security checks, errors reported to agents | [W3 L3 10](Week3_Lecture_3_AI_Native_Product_development/10_Feedback_Structures_For_Agents.md) |
| The speaker's `ship` package | Walks the steps to merge and deploy | Not read |

### Tools and skills the lecture names (S03E04)

| Name | What it does | Notes |
|---|---|---|
| [Kody validate workflow](https://github.com/kody-hq/kody/blob/main/.github/workflows/validate.yml) | About 30 deterministic checks as one quality gate on GitHub Actions | [W3 L4 05](Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) |
| [/system-diff skill](https://github.com/overment/skills/tree/main/skills/system-diff) | Builds a system diff page for one PR: answer, decisions, map, parts, files | [W3 L4 04](Week3_Lecture_4_Verify_Outcome/04_System_Diff_Skill.md) |
| [VMPal](https://vmpal.com/) | Virtual machines on Apple silicon for GUI tests an agent can drive | Not yet covered |
| [Clerk](https://clerk.com/) | Sign-in service the lab tests with a special mode | Not yet covered |
| [Superwhisper](https://superwhisper.com/) | Voice notes with comments on a system diff | Not yet covered |
| [Claude Code cloud routines](https://code.claude.com/docs/en/routines) | Scheduled or event-triggered routines that read job history | Not yet covered |
| Bugbot, CodeRabbit, Devin | Reviewers on the example PR | [W3 L3 03](Week3_Lecture_3_AI_Native_Product_development/03_Several_Reviewers_Find_Different_Things_Up_To_A_Point.md) |

## Repository rules

The rules for working in this repo are in [AGENTS.md](AGENTS.md). [CLAUDE.md](CLAUDE.md) only imports it. The main ones:

- Check what already exists before writing. Extend or link, do not duplicate.
- Fact-check the lecturer. Fix outdated facts in the body and everywhere they repeat.
- Diagrams are Mermaid only.
- **Content scope:** the notes hold how I think, analyze and struggle. They never hold Aras business secrets, customer data, PII, credentials or other Restricted Data. Examples are abstracted.
- Never read or print `.env`, `github.pat` or `configuration.txt`.
- Do not commit unless asked. One branch per lecture.
- These notes are drafted with AI assistance (Claude Code). When you share one outside this repository, add: "Prepared with AI assistance; reviewed and validated by [Name]."

## References I check against

Each note lists its own sources. These are the main ones I rely on, grouped by kind. I prefer the ones at the top.

### Vendor and project documentation

- Claude Code docs: [best practices](https://code.claude.com/docs/en/best-practices), [memory](https://code.claude.com/docs/en/memory), [subagents](https://code.claude.com/docs/en/sub-agents), [scheduled tasks](https://code.claude.com/docs/en/routines)
- Anthropic engineering: [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), [Claude Code best practices](https://www.anthropic.com/research/claude-code-best-practices)
- GitHub: [webhook events and payloads](https://docs.github.com/en/webhooks/webhook-events-and-payloads)
- Letta (MemGPT): [memory tiers](https://docs.letta.com/letta_memgpt)
- Cline: [Memory Bank](https://docs.cline.bot/best-practices/memory-bank) (a community pattern)

### Specifications and formats

- [Agent Skills specification](https://agentskills.io/specification)
- [AGENTS.md](https://agents.md/)
- [Open Knowledge Format (OKF) v0.2](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)
- [MDX](https://mdxjs.com/docs/what-is-mdx/) and [mdsvex](https://mdsvex.pngwn.io/docs)
- [MADR](https://adr.github.io/madr/) (Markdown architectural decision records)

### Papers

- [Evaluating AGENTS.md: are repository-level context files helpful for coding agents? (arXiv 2602.11988)](https://arxiv.org/abs/2602.11988)
- [Language models don't always say what they think (arXiv 2305.04388)](https://arxiv.org/abs/2305.04388)
- [Towards understanding sycophancy in language models (arXiv 2310.13548)](https://arxiv.org/abs/2310.13548)
- [Reasoning models don't always say what they think (Anthropic)](https://www.anthropic.com/research/reasoning-models-dont-say-think)
- [Psychological safety and learning behavior in work teams (Edmondson, 1999)](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Group_Performance/Edmondson%20Psychological%20safety.pdf)

### Course material and examples

- [MEGA-DOT-DEV/examples](https://github.com/MEGA-DOT-DEV/examples): the course examples I read (`file-picker`, `unreached-notes`, `cleanup-routine-drift`, `knowledge-health-check`) and my fork [Glareone/mega-dev-examples](https://github.com/Glareone/mega-dev-examples)
- [overment/skills](https://github.com/overment/skills): the author's skills (`explainer`, `knowledge`, `skill-shaper`)
- [dzhng/jevgrep](https://github.com/dzhng/jevgrep) and [Karpathy's llm-wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

### Methods and practice (lower trust, often secondary)

- [Diátaxis](https://diataxis.fr/), [Evergreen notes](https://notes.andymatuschak.org/z5E5QawiXCMbtNtupvxeoEX), [KCS v6 Practices Guide](https://library.serviceinnovation.org/KCS/KCS_v6/KCS_v6_Practices_Guide)
- [Cognition: SWE-grep](https://cognition.com/blog/swe-grep)
- Blogs and write-ups are used only to find a topic. The note that uses them marks them as lower trust.

### Lectures 1 and 2

Their sources are listed at the bottom of each note. They lean on the Model Context Protocol site, the Claude and OpenAI developer docs, the OWASP GenAI project, Simon Willison on prompt injection, and the Claude Code docs.
