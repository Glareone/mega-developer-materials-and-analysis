# megadev-course

A personal knowledge base. It follows the order of the **MEGA.dev course** on building with AI agents, and it also holds my own knowledge and experience: lecture notes, refined insights, challenge work and experiments. It is **not a codebase**. The output is Markdown with Mermaid diagrams that I re-read and present.

Each lecture has a folder, and each topic of the lecture has one file. A file does not retell the lecture: it follows how I get the things the lecture touches, adds my own understanding, and checks the result against industry standards. What the lecture says, what I add and what industry sources say are marked separately in each note.

## Contents

- [Find a note by topic](#find-a-note-by-topic): seven groups, one table each
  - [MCP](#mcp)
  - [Performance](#performance)
  - [Agent tools and skills](#agent-tools-and-skills)
  - [Guardrails](#guardrails)
  - [Taxonomy and governance](#taxonomy-and-governance)
  - [AI-native team and process](#ai-native-team-and-process)
  - [SDLC and pull request review](#sdlc-and-pull-request-review)
- [Start here](#start-here): where to begin and how I search
- [How control over an agent is split](#how-control-over-an-agent-is-split): five layers, from what it may do to what I do after an incident
- [How a product learns after release](#how-a-product-learns-after-release): signals, changes mapped to problems and features, and the product memory
- [Lectures](#lectures): one row per course day, with its folder README
- [Skills](#skills): pinned copies of other people's skills, and the skills I wrote
- [The lecturer's reference setup](#the-lecturers-reference-setup): tools and workflows the lectures name, one table
- [How claims are checked](#how-claims-are-checked): the verdicts and the coverage of the checks
- [Repository rules](#repository-rules): the main rules from AGENTS.md
- [References I check against](#references-i-check-against): vendor docs, specifications, papers

## Find a note by topic

A topic that runs across lectures sits in one group. Each link opens one note, and the folder README shows its neighbors.

### MCP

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

### Performance

Keeping runs fast, cheap and able to finish: context, memory, models, cost and long runs.

| Topic | Notes |
|---|---|
| Context window, compaction, caching, prompt layout | [Lecture 2 04 context window](Lecture_2_Context_Agents_md_Skills_Tools/4_context_window.md), [W2 L1 06 Context Window And Compaction](Week2_Lecture_1_Agent_Primitives/06_Context_Window_And_Compaction.md), [W2 L1 07 Context Tool Awareness Avoids Compression](Week2_Lecture_1_Agent_Primitives/07_Context_Tool_Awareness_Avoids_Compression.md), [W2 L1 24 KV Cache And Prompt Caching](Week2_Lecture_1_Agent_Primitives/24_KV_Cache_And_Prompt_Caching.md), [W2 L1 27 Prompt Layout Tagged Chapters](Week2_Lecture_1_Agent_Primitives/27_Prompt_Layout_Tagged_Chapters.md), [W2 L2 09 Cache Hit Rate And P90…](Week2_Lecture_2_Building_an_Agent/09_Cache_Hit_Rate_And_P90_Latency.md), [W2 L2 10 Cache And Context Window](Week2_Lecture_2_Building_an_Agent/10_Cache_And_Context_Window.md) |
| Memory | [W2 L1 10 Memory](Week2_Lecture_1_Agent_Primitives/10_Memory.md), [W2 L1 11 Memory Known Problems](Week2_Lecture_1_Agent_Primitives/11_Memory_Known_Problems.md), [W2 L1 12 Memory Audit Ledger In Memory…](Week2_Lecture_1_Agent_Primitives/12_Memory_Audit_Ledger_In_Memory_Or_State.md), [W2 L1 13 Memory Operations](Week2_Lecture_1_Agent_Primitives/13_Memory_Operations.md), [W2 L2 16 Memory Centric Approach With Events](Week2_Lecture_2_Building_an_Agent/16_Memory_Centric_Approach_With_Events.md) |
| Models, routing and cost per task | [Lecture 4 08 Settings Model Routing Cost](Lecture_4_Harness/08_Settings_Model_Routing_Cost.md), [Lecture 4 16 SOTA And Reasoning Effort](Lecture_4_Harness/16_SOTA_And_Reasoning_Effort.md), [Lecture 4 17 Cost Per Task](Lecture_4_Harness/17_Cost_Per_Task.md), [W2 L2 11 Model Routing In LangGraph](Week2_Lecture_2_Building_an_Agent/11_Model_Routing_In_LangGraph.md), [W2 L2 13 LLM Adapters And Gateway](Week2_Lecture_2_Building_an_Agent/13_LLM_Adapters_And_Gateway.md), [W2 L2 01 LLM vs Classification](Week2_Lecture_2_Building_an_Agent/01_LLM_vs_Classification.md) |
| Loop limits and step budgets | [W2 L1 03 Agent Loop Stop Limits Recovery](Week2_Lecture_1_Agent_Primitives/03_Agent_Loop_Stop_Limits_Recovery.md), [W2 L1 15 Trace A Run And Size…](Week2_Lecture_1_Agent_Primitives/15_Trace_A_Run_And_Size_Its_Step_Limit.md), [W2 L1 18 Harness Around The Loop](Week2_Lecture_1_Agent_Primitives/18_Harness_Around_The_Loop.md) |
| Durable and long-running agents | [W2 L2 22 Long Horizon Runs Concurrency Durability…](Week2_Lecture_2_Building_an_Agent/22_Long_Horizon_Runs_Concurrency_Durability_Watchers.md), [W2 L2 24 Pi Durable How It Recovers…](Week2_Lecture_2_Building_an_Agent/24_Pi_Durable_How_It_Recovers_Long_Running_Tasks.md), [W2 L2 26 Million Steps Need Tiny Agents…](Week2_Lecture_2_Building_an_Agent/26_Million_Steps_Need_Tiny_Agents_Voting_And_Discarding.md), [W2 L4 15 A2A Behind Front Door Long…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/15_A2A_Behind_Front_Door_Long_Work_Must_Survive_A_Closed_Channel.md), [W2 L4 17 Checkpointer Restores The Agent Redis…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/17_Checkpointer_Restores_The_Agent_Redis_Records_Coordinate_The_Pods.md), [Lecture 1 17 ambient durable agents](Lecture_1_Mechanics_Behind_Generative_AI/17_ambient_durable_agents.md) |
| Portability and lock-in | [Lecture 4 01 Harness Lock in Keep Doors…](Lecture_4_Harness/01_Harness_Lock-in_Keep_Doors_Open.md), [Lecture 4 02 Agent Runner Portability](Lecture_4_Harness/02_Agent_Runner_Portability.md), [W2 L1 17 Extend Adjust Or Leave The…](Week2_Lecture_1_Agent_Primitives/17_Extend_Adjust_Or_Leave_The_Framework.md), [W2 L1 19 Pi LangGraph DeepSeek Harnesses](Week2_Lecture_1_Agent_Primitives/19_Pi_LangGraph_DeepSeek_Harnesses.md), [W2 L1 23 Self Configuring Harness](Week2_Lecture_1_Agent_Primitives/23_Self_Configuring_Harness.md) |
| Workflows | [W2 L2 06 Workflow vs LangGraph](Week2_Lecture_2_Building_an_Agent/06_Workflow_vs_LangGraph.md), [W2 L1 03 Agent Loop Stop Limits Recovery](Week2_Lecture_1_Agent_Primitives/03_Agent_Loop_Stop_Limits_Recovery.md), [Lecture 5 01 Skill Or Agent For Explore Loops](Lecture_5_Workflows_not_tool_sets/01_Skill_Or_Agent_For_Explore_Loops.md), [W3 L1 07 Grokbot Subscriptions Primitive](Week3_Lecture_1_Product_Engineering/07_Grokbot_Subscriptions_Primitive.md), [W3 L1 08 Primitive vs Adapters](Week3_Lecture_1_Product_Engineering/08_Primitive_vs_Adapters.md) |

### Agent tools and skills

What the agent can call and what procedures it follows, and how to improve both.

| Topic | Notes |
|---|---|
| Tools: search, loading, code mode | [Lecture 1 10 code mode](Lecture_1_Mechanics_Behind_Generative_AI/10_code_mode.md), [Lecture 2 11 tool upfront vs tool discovery](Lecture_2_Context_Agents_md_Skills_Tools/11_tool_upfront_vs_tool_discovery.md), [W2 L1 08 Tool Search Instead Of Many…](Week2_Lecture_1_Agent_Primitives/08_Tool_Search_Instead_Of_Many_Tools.md), [W2 L1 09 Tool Search And Proxy Gateway](Week2_Lecture_1_Agent_Primitives/09_Tool_Search_And_Proxy_Gateway.md), [W2 L1 25 Tool Execution Instead Of Tool…](Week2_Lecture_1_Agent_Primitives/25_Tool_Execution_Instead_Of_Tool_Calls.md), [Lecture 2 08 tools native and external](Lecture_2_Context_Agents_md_Skills_Tools/8_tools_native_and_external.md) |
| Tool results, repair and eviction | [Lecture 2 10 tool results context to file…](Lecture_2_Context_Agents_md_Skills_Tools/10_tool_results_context_to_file_and_back.md), [W2 L2 15 Tool Navigation And Flexibility](Week2_Lecture_2_Building_an_Agent/15_Tool_Navigation_And_Flexibility.md), [W2 L2 19 Evict Tool Results To Memory…](Week2_Lecture_2_Building_an_Agent/19_Evict_Tool_Results_To_Memory_By_Reference.md), [W2 L2 20 Repair Tool Calls Before A…](Week2_Lecture_2_Building_an_Agent/20_Repair_Tool_Calls_Before_A_Step_Is_Spent.md) |
| Skill design and routing | [Lecture 1 13 skills and context](Lecture_1_Mechanics_Behind_Generative_AI/13_skills_and_context.md), [Lecture 2 05 skills](Lecture_2_Context_Agents_md_Skills_Tools/5_skills.md), [Lecture 2 06 router skills](Lecture_2_Context_Agents_md_Skills_Tools/6_router_skills.md), [W2 L1 02 Rethinking The Skills](Week2_Lecture_1_Agent_Primitives/02_Rethinking_The_Skills.md) |
| Improving skills: code, focus, invocation, evals | [Lecture 2 07 skill shaper how to improve…](Lecture_2_Context_Agents_md_Skills_Tools/7_skill_shaper_how_to_improve_skills.md), [W2 L2 14 Execution Flows Skill Tool Or…](Week2_Lecture_2_Building_an_Agent/14_Execution_Flows_Skill_Tool_Or_Workflow.md), [Lecture 5 01 Skill Or Agent For Explore…](Lecture_5_Workflows_not_tool_sets/01_Skill_Or_Agent_For_Explore_Loops.md), [Lecture 5 04 Executable Markdown Skills As Programs](Lecture_5_Workflows_not_tool_sets/04_Executable_Markdown_Skills_As_Programs.md), [Lecture 5 08 Skills As Building Blocks](Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md), [Lecture 3 13 Knowledge Skill Anatomy](Lecture_3_Simplify_Codebase_&_Knowledge_Base/13_Knowledge_Skill_Anatomy.md), [Lecture 4 18 Sharing Approved Skills AI Marketplace](Lecture_4_Harness/18_Sharing_Approved_Skills_AI_Marketplace.md) |
| Verification skills: create and maintain | [W3 L3 04 Verification Skills Generate The…](Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md), [W3 L3 05 Verification Skills Evidence When…](Week3_Lecture_3_AI_Native_Product_development/05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) |
| Hooks | [Lecture 2 03 lifecycle hooks](Lecture_2_Context_Agents_md_Skills_Tools/3_lifecycle_hooks.md), [Lecture 2 13 hooks in practice](Lecture_2_Context_Agents_md_Skills_Tools/13_hooks_in_practice.md), [W2 L1 20 Loop Hooks Declared](Week2_Lecture_1_Agent_Primitives/20_Loop_Hooks_Declared.md) |
| Skills I wrote | [review-loop](.claude/skills/review-loop/README.md), [write-adr](.claude/skills/write-adr/SKILL.md), [feature-map](.claude/skills/feature-map/SKILL.md), [create-verification-skill](.claude/skills/create-verification-skill/SKILL.md), [maintain-verification-skill](.claude/skills/maintain-verification-skill/SKILL.md) |
| System prompt and instructions | [W2 L1 05 Instructions Five Parts And Enforcement](Week2_Lecture_1_Agent_Primitives/05_Instructions_Five_Parts_And_Enforcement.md), [W2 L3 10 Sys Prompt vs Skills Content And…](Week2_Lecture_3_MCP_MCP+Resources_Skills/10_Sys_Prompt_vs_Skills_Content_And_Threats.md), [W2 L3 11 How To Adjust System Prompt And…](Week2_Lecture_3_MCP_MCP+Resources_Skills/11_How_To_Adjust_System_Prompt_And_Make_It_Flexible.md), [W2 L1 01 Advanced Prompt Techniques](Week2_Lecture_1_Agent_Primitives/01_Advanced_Prompt_Techniques.md) |
| Harness and the loop | [Lecture 1 05 lesson harnesses providers steering](Lecture_1_Mechanics_Behind_Generative_AI/05_lesson_harnesses_providers_steering.md), [Lecture 2 01 Harness](Lecture_2_Context_Agents_md_Skills_Tools/1_Harness.md), [W2 L1 18 Harness Around The Loop](Week2_Lecture_1_Agent_Primitives/18_Harness_Around_The_Loop.md), [W2 L1 20 Loop Hooks Declared](Week2_Lecture_1_Agent_Primitives/20_Loop_Hooks_Declared.md), [Lecture 4 01 Harness Lock-in Keep Doors Open](Lecture_4_Harness/01_Harness_Lock-in_Keep_Doors_Open.md) |

### Guardrails

Keeping the agent inside limits and proving that it works: validation, isolation, approval, evals.

| Topic | Notes |
|---|---|
| Tool call validation and guardrail placement | [W2 L5 05 Guardrails Sit At Intervention Points…](Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md), [W2 L5 06 Keeping Users On Topic Is…](Week2_Lecture_5_Agent_Reliability/06_Keeping_Users_On_Topic_Is_A_Classifier_Gate_Plus_Scoped_Tools_Not_A_Guarantee.md), [W2 L5 10 Every Tool Call Passes Four…](Week2_Lecture_5_Agent_Reliability/10_Every_Tool_Call_Passes_Four_Code_Checks_Shape_Value_State_And_Approval_Because_A_Model_Schema_Does_Not_Enforce_Ranges.md), [W2 L5 11 Pydantic Validates The Tool Boundary…](Week2_Lecture_5_Agent_Reliability/11_Pydantic_Validates_The_Tool_Boundary_PydanticAI_Is_Not_Needed_And_It_Protects_Tool_Search_Code_Execution_Memory_And_MCP_Tools_Only_As_The_First_Layer.md) |
| Sandboxes and isolation | [W2 L5 12 Sandbox Code Mode](Week2_Lecture_5_Agent_Reliability/12_Sandbox_Code_Mode.md), [W2 L5 13 Sandbox Anthropic OpenAI Sandbox Thoughts](Week2_Lecture_5_Agent_Reliability/13_Sandbox_Anthropic_OpenAI_Sandbox_Thoughts.md), [W2 L3 17 Workspaces And Code Sandboxes In…](Week2_Lecture_3_MCP_MCP+Resources_Skills/17_Workspaces_And_Code_Sandboxes_In_Frameworks.md), [W2 L3 18 Where The Sandbox Attaches Tool…](Week2_Lecture_3_MCP_MCP+Resources_Skills/18_Where_The_Sandbox_Attaches_Tool_Node_Backend_Or_Run_Config.md), [W2 L3 20 Sandbox Against Jailbreak And Prompt…](Week2_Lecture_3_MCP_MCP+Resources_Skills/20_Sandbox_Against_Jailbreak_And_Prompt_Injection_Per_Tenant.md), [Lecture 2 09 tools prompt injection](Lecture_2_Context_Agents_md_Skills_Tools/9_tools_prompt_injection.md), [W2 L2 12 Sandbox For Agent Code Pi…](Week2_Lecture_2_Building_an_Agent/12_Sandbox_For_Agent_Code_Pi_And_Search_Execute.md) |
| Threat models and fleet risks | [Lecture 5 10 Fleet Lab Threat Model](Lecture_5_Workflows_not_tool_sets/10_Fleet_Lab_Threat_Model.md), [Lecture 5 14 Four Risks Before The First…](Lecture_5_Workflows_not_tool_sets/14_Four_Risks_Before_The_First_Run.md), [Lecture 5 15 Run Gate And Remaining Fleet…](Lecture_5_Workflows_not_tool_sets/15_Run_Gate_And_Remaining_Fleet_Risks.md), [W2 L2 17 Auto Penetration Testing Of My…](Week2_Lecture_2_Building_an_Agent/17_Auto_Penetration_Testing_Of_My_Agent.md) |
| Human approval | [W2 L1 04 HITL And Execution Isolation](Week2_Lecture_1_Agent_Primitives/04_HITL_And_Execution_Isolation.md), [W2 L1 14 Tool Approval Durable Waits](Week2_Lecture_1_Agent_Primitives/14_Tool_Approval_Durable_Waits.md), [W2 L3 16 Human Confirmation Across AG UI…](Week2_Lecture_3_MCP_MCP+Resources_Skills/16_Human_Confirmation_Across_AG-UI_A2A_And_MCP_Channels.md) |
| Evals, observability, replay | [W2 L1 16 Evals For Agent Changes](Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md), [W2 L5 01 GEval Scores Rubrics Code Checks…](Week2_Lecture_5_Agent_Reliability/01_GEval_Scores_Rubrics_Code_Checks_Come_First.md), [W2 L5 07 Strategy Runs Per Case Follow…](Week2_Lecture_5_Agent_Reliability/07_Strategy_Runs_Per_Case_Follow_The_Case_Count_Pairs_Are_Built_Inside_Scenarios_And_A_Failing_Case_Is_Diagnosed_From_Its_Repeats_And_Trace.md), [W2 L5 08 A Campaign Runs In Three…](Week2_Lecture_5_Agent_Reliability/08_A_Campaign_Runs_In_Three_Stages_And_I_Validate_With_A_Threshold_To_Gate_Scenarios_To_Locate_And_Cases_To_Explain.md), [W2 L5 09 A Flaky Case Is Read…](Week2_Lecture_5_Agent_Reliability/09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md), [W2 L5 14 Replay Is Evidence Only As…](Week2_Lecture_5_Agent_Reliability/14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md), [W2 L5 15 An LLM Reads Aggregates And…](Week2_Lecture_5_Agent_Reliability/15_An_LLM_Reads_Aggregates_And_Sampled_Traces_To_Propose_Findings_But_Code_Computes_The_Numbers_And_Every_Finding_Must_Pass_A_Check_Before_It_Becomes_A_Change.md), [W2 L5 17 An Eval Is Target Dataset…](Week2_Lecture_5_Agent_Reliability/17_An_Eval_Is_Target_Dataset_Cases_Scorer_And_Result_And_A_Good_One_Measures_A_Whole_Category_So_A_Score_Predicts_Cases_I_Have_Not_Written.md), [W2 L3 12 Self Evolution Of Harness On Event](Week2_Lecture_3_MCP_MCP+Resources_Skills/12_Self_Evolution_Of_Harness_On_Event.md), [W2 L5 03 Jev As A Cheap First Stage…](Week2_Lecture_5_Agent_Reliability/03_Jev_As_A_Cheap_First_Stage_Judge_Validated_Against_My_Labels.md), [W2 L5 02 Jev TypeSafe Model Hosted Only Cheap…](Week2_Lecture_5_Agent_Reliability/02_Jev_TypeSafe_Model_Hosted_Only_Cheap_And_Fast_But_Not_A_Replacement_For_An_LLM_Judge.md), [W2 L5 04 Local Eval Stack With Only The…](Week2_Lecture_5_Agent_Reliability/04_Local_Eval_Stack_With_Only_The_Judge_Endpoint_Exposed.md) |
| Outside checks and the agent proving its work | [W2 L4 18 Resource Is Protected Only Where…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/18_Resource_Is_Protected_Only_Where_Code_Owns_The_Only_Way_In.md), [W2 L4 20 Loop Counter Stops A Run…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/20_Loop_Counter_Stops_A_Run_Only_An_Outside_Check_Says_It_Worked.md), [W3 L2 04 Done Is A Claim Until…](Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md), [W3 L2 21 Agent Verifies Browserbase AgentComputer](Week3_Lecture_2_SDLC_Development_Environment/21_Agent_Verifies_Browserbase_AgentComputer.md), [W3 L3 04 Verification Skills Generate The…](Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md), [W3 L3 05 Verification Skills Evidence When…](Week3_Lecture_3_AI_Native_Product_development/05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md), [W3 L4 01 Evidence Matches The Risk…](Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md), [W3 L4 05 Quality Gate By R Level](Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) |
| Recovery after an incident | [W3 L5 08 Agent disaster recovery](Week3_Lecture_5_Product_That_Learns_After_Release/08_Agent_Disaster_Recovery_Is_A_Runbook_Written_Before_The_Incident.md), [Lecture 5 12 The Way Back After The Merge](Lecture_5_Workflows_not_tool_sets/12_The_Way_Back_After_The_Merge.md) |
| Lint and type checks an agent skips | [W3 L5 10 Repeated misses become enforcement](Week3_Lecture_5_Product_That_Learns_After_Release/10_Repeated_Misses_Become_Enforcement_And_Only_A_Required_Check_Cannot_Be_Skipped.md), [W3 L2 05 Enforcement has levels](Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md), [W3 L4 05 Quality gate by R level](Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) |

### Taxonomy and governance

Names, levels and written decisions that keep a team and its agents aligned.

| Topic | Notes |
|---|---|
| Decisions and principles | [W3 L2 01 ADRs Keep The Why In…](Week3_Lecture_2_SDLC_Development_Environment/01_ADRs_Keep_The_Why_In_The_Repo.md), [W3 L2 09 Principles And Structure Keep Agents…](Week3_Lecture_2_SDLC_Development_Environment/09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md), [W3 L2 10 DDD Over ADRs Works When…](Week3_Lecture_2_SDLC_Development_Environment/10_DDD_Over_ADRs_Works_When_The_Domain_Is_Complex_And_Code_Can_Carry_The_Model.md) |
| The agent map and the AI work guide | [W3 L2 02 AGENTS md Is A Map…](Week3_Lecture_2_SDLC_Development_Environment/02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md), [W3 L2 03 Primitive Pages Or An AI…](Week3_Lecture_2_SDLC_Development_Environment/03_Primitive_Pages_Or_An_AI_Work_Guide.md) |
| Levels: enforcement, doors, delegation risk | [W3 L2 05 Enforcement Has Levels And Text…](Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md), [W3 L2 06 PR Template Door Decides What…](Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md), [W3 L1 03 Risks Of Delegating Work to…](Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md), [W3 L4 03 AI Working Guide Levels Say Who…](Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md) |
| Naming the patterns: subagent, worker, A2A, team, swarm | [Lecture 2 12 subagents vs workers](Lecture_2_Context_Agents_md_Skills_Tools/12_subagents_vs_workers.md), [W2 L4 01 Five Reasons A Task Earns…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/01_Five_Reasons_A_Task_Earns_A_Subagent.md), [W2 L4 02 Worker And Judge Are Two…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/02_Worker_And_Judge_Are_Two_Roles_With_Two_Models.md), [W2 L4 06 Leader Coordinator Worker](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/06_Leader_Coordinator_Worker.md), [W2 L4 07 Team Of Agents](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/07_Team_Of_Agents.md), [W2 L4 08 Swarm](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/08_Swarm.md), [W2 L4 12 A2A Client And Server Are…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/12_A2A_Client_And_Server_Are_Roles_Per_Task.md), [W2 L4 13 Agent Card Is What I…](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/13_Agent_Card_Is_What_I_Publish.md) |
| Classification and decision models | [W2 L2 02 ClassificationModel vs DecisionModel](Week2_Lecture_2_Building_an_Agent/02_ClassificationModel_vs_DecisionModel.md), [Lecture 3 08 Decision Models Search And Memory](Lecture_3_Simplify_Codebase_&_Knowledge_Base/08_Decision_Models_Search_And_Memory.md) |
| Primitives and adapters | [W3 L1 07 Grokbot Subscriptions Primitive](Week3_Lecture_1_Product_Engineering/07_Grokbot_Subscriptions_Primitive.md), [W3 L1 08 Primitive vs Adapters](Week3_Lecture_1_Product_Engineering/08_Primitive_vs_Adapters.md) |

### AI-native team and process

How people and agents work together day to day.

| Topic | Notes |
|---|---|
| Roles, delegation and judgment | [W3 L1 01 Coder Engineer Product Engineer](Week3_Lecture_1_Product_Engineering/01_Coder_Engineer_Product_Engineer.md), [W3 L1 09 Product Engineer vs Product Manager](Week3_Lecture_1_Product_Engineering/09_Product_Engineer_vs_Product_Manager.md), [W3 L1 10 Mind Map And Explain It…](Week3_Lecture_1_Product_Engineering/10_Mind_Map_And_Explain_It_Back.md), [W3 L1 11 Books For Product Engineers](Week3_Lecture_1_Product_Engineering/11_Books_For_Product_Engineers.md), [W3 L3 07 Research Phase Go As Far…](Week3_Lecture_3_AI_Native_Product_development/07_Research_Phase_Go_As_Far_As_I_Can_Verify_Not_As_Far_As_The_Agent_Reaches.md), [W3 L3 08 Product Engineer Position Within…](Week3_Lecture_3_AI_Native_Product_development/08_Product_Engineer_Position_Within_Organization.md) |
| Connecting the agent to the data | [W3 L1 02 Connecting Agent To The Data](Week3_Lecture_1_Product_Engineering/02_Connecting_Agent_To_The_Data.md) |
| Knowledge base for agents | [Lecture 3 01 Simplify First Knowledge Guardrails](Lecture_3_Simplify_Codebase_&_Knowledge_Base/01_Simplify_First_Knowledge_Guardrails.md), [Lecture 3 05 Knowledge As Files For Agents](Lecture_3_Simplify_Codebase_&_Knowledge_Base/05_Knowledge_As_Files_For_Agents.md), [Lecture 3 11 Knowledge Base Problems And Known…](Lecture_3_Simplify_Codebase_&_Knowledge_Base/11_Knowledge_Base_Problems_And_Known_Techniques.md), [Lecture 3 14 Broader Context Task Board](Lecture_3_Simplify_Codebase_&_Knowledge_Base/14_Broader_Context_Task_Board.md) |
| Asking the right questions first | [Lecture 3 02 Dumb Questions Rule](Lecture_3_Simplify_Codebase_&_Knowledge_Base/02_Dumb_Questions_Rule.md), [Lecture 3 03 Agent Asks Dumb Questions](Lecture_3_Simplify_Codebase_&_Knowledge_Base/03_Agent_Asks_Dumb_Questions.md), [Lecture 3 04 Ask Why](Lecture_3_Simplify_Codebase_&_Knowledge_Base/04_Ask_Why.md), [W3 L2 08 Grill With Docs Interviews The…](Week3_Lecture_2_SDLC_Development_Environment/08_Grill_With_Docs_Interviews_The_Plan_And_Writes_The_Docs.md) |
| Team tool stack and automation | [Lecture 4 04 Computers md Fleet Infrastructure](Lecture_4_Harness/04_Computers_md_Fleet_Infrastructure.md), [Lecture 4 09 Teamwork Knowledge Base Tool Stack](Lecture_4_Harness/09_Teamwork_Knowledge_Base_Tool_Stack.md), [Lecture 4 10 Automation Repository Agents](Lecture_4_Harness/10_Automation_Repository_Agents.md), [Lecture 4 11 Cloud Coding Agents](Lecture_4_Harness/11_Cloud_Coding_Agents.md) |
| Fleets and orchestration | [Lecture 4 07 Multi Agent Coordination](Lecture_4_Harness/07_Multi_Agent_Coordination.md), [Lecture 4 13 Herdr vs Orca Agent Orchestration](Lecture_4_Harness/13_Herdr_vs_Orca_Agent_Orchestration.md), [Lecture 4 14 What Agent Fleets Need Beyond…](Lecture_4_Harness/14_What_Agent_Fleets_Need_Beyond_Spawning.md), [Lecture 5 06 Run The Fleet On A…](Lecture_5_Workflows_not_tool_sets/06_Run_The_Fleet_On_A_Remote_Seat.md), [Lecture 5 07 Herdr Or Orca For My…](Lecture_5_Workflows_not_tool_sets/07_Herdr_Or_Orca_For_My_Fleet.md), [Lecture 5 09 Local Fleet Lab Sandboxes And…](Lecture_5_Workflows_not_tool_sets/09_Local_Fleet_Lab_Sandboxes_And_Worktrees.md) |
| Agent-first lab and the AI factory | [W4 L1 01 Software factory](Week4_Lecture_1_Software_Factory/01_Buy_The_Factory_Parts_Build_Its_Judgment.md), [W3 L2 17 AI Factory And Code Lenses](Week3_Lecture_2_SDLC_Development_Environment/17_AI_Factory_And_Code_Lenses.md), [W3 L2 18 Lab Interactive Experiments Agent First…](Week3_Lecture_2_SDLC_Development_Environment/18_Lab_Interactive_Experiments_Agent-First_Approach.md), [Lecture 5 03 The Gap Build Speed Vs…](Lecture_5_Workflows_not_tool_sets/03_The_Gap_Build_Speed_Vs_Keeping_Up.md), [Lecture 5 05 Agents Maintain The Tools I…](Lecture_5_Workflows_not_tool_sets/05_Agents_Maintain_The_Tools_I_Review.md) |
| Scaling past one machine | [W3 L3 09 Cloud Agents](Week3_Lecture_3_AI_Native_Product_development/09_Cloud_Agents.md), [Lecture 4 11 Cloud Coding Agents](Lecture_4_Harness/11_Cloud_Coding_Agents.md) |

### SDLC and pull request review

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
| Feedback and signals for agents | [W3 L3 10 Feedback Structures For Agents](Week3_Lecture_3_AI_Native_Product_development/10_Feedback_Structures_For_Agents.md), [W3 L3 05 Verification Skills Evidence](Week3_Lecture_3_AI_Native_Product_development/05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md), [W3 L5 01 Friction loop turns blockers into fixes](Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md), [W3 L5 02 Weekly night run proposes what to delete](Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md), [W3 L5 03 Signals come from real use](Week3_Lecture_5_Product_That_Learns_After_Release/03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md), [W3 L5 04 Signal to reply](Week3_Lecture_5_Product_That_Learns_After_Release/04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md), [W3 L5 05 When the agent stops](Week3_Lecture_5_Product_That_Learns_After_Release/05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md), [W3 L5 06 Agents over-build](Week3_Lecture_5_Product_That_Learns_After_Release/06_Agents_Over_Build_So_I_Give_Context_First_And_Check_Size_Against_The_Ask.md), [W3 L5 07 Returning signal](Week3_Lecture_5_Product_That_Learns_After_Release/07_Returning_Signal_Reopens_The_Fix_And_I_Link_Fixes_To_Find_The_Root_Cause.md), [W3 L5 08 Agent disaster recovery](Week3_Lecture_5_Product_That_Learns_After_Release/08_Agent_Disaster_Recovery_Is_A_Runbook_Written_Before_The_Incident.md), [W3 L5 09 Where the lesson goes](Week3_Lecture_5_Product_That_Learns_After_Release/09_Every_Activity_Ends_With_Where_Did_The_Lesson_Go.md), [W3 L5 10 Repeated misses become enforcement](Week3_Lecture_5_Product_That_Learns_After_Release/10_Repeated_Misses_Become_Enforcement_And_Only_A_Required_Check_Cannot_Be_Skipped.md) |
| Gating, guardrails, confidence and trust | [W3 L4 01 Evidence Matches The Risk…](Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md), [W3 L4 03 AI Working Guide Levels Say Who…](Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md), [W3 L2 04 Done Is A Claim Until…](Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md), [W3 L2 05 Enforcement Has Levels And Text…](Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md), [W3 L2 06 PR Template Door Decides What…](Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md), [W3 L2 07 CodeRabbit Checks The Description And…](Week3_Lecture_2_SDLC_Development_Environment/07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md), [W3 L1 03 Risks Of Delegating Work to…](Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md), [W2 L5 05 Guardrails Sit At Intervention Points…](Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md), [W3 L4 05 Quality Gate By R Level](Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) |

## Start here

I search in three steps, not by file names: a topic table above, the README of the matching folder (its notes with descriptions and keywords), then the note. Review reminders have their own index: [notes_for_later_use](notes_for_later_use/README.md).

```mermaid
flowchart LR
    N["Note: verdicts, dates and sources"]
    subgraph Find["Finding a note"]
        T["Topic tables"] --> F["Folder README"] --> N
        F --> RM["Review reminders"] --> N
    end
    subgraph Write["Writing a note"]
        L["Lecture, video or picture"] --> R["Refine: problem, words, simplest version"]
        R --> V["Check against industry standards and current sources"]
        V --> N
        N -->|"fact outdated or wrong"| X["Fix the note body and every note that repeats it"]
        X --> N
    end
```

- **Starting the course:** [how to start](how-to-start-mega-dev-challenge.md), and [sign-in issues](mega-mcp-auth-issues.md) if it fails.
- **Read first:** [Lecture 3: 1 Simplify first](Lecture_3_Simplify_Codebase_&_Knowledge_Base/01_Simplify_First_Knowledge_Guardrails.md) (fix the codebase first, knowledge is a last resort) and [Lecture 2: 4 Context window](Lecture_2_Context_Agents_md_Skills_Tools/4_context_window.md) (the context model behind everything).

## How control over an agent is split

```mermaid
flowchart LR
    subgraph Before["Before the agent acts"]
        G["AI Working Guide with risks<br/>what it may do"]
        C["Credentials control<br/>what it can reach"]
    end
    subgraph During["While it works"]
        CI["CI/CD guardrails<br/>what can ship"]
        S["Self-driven repository<br/>who answers its questions"]
    end
    subgraph After["After something went wrong"]
        D["Disaster recovery<br/>what I do next"]
    end
    G --> C --> CI --> S --> D
    D -->|"the lesson becomes a rule or a check"| G
    style D fill:#d44,stroke:#d44,color:#fff
```

Notes: [AI Working Guide](Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md) · [credentials and threats](Lecture_5_Workflows_not_tool_sets/10_Fleet_Lab_Threat_Model.md) · [quality gate by R level](Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) · [friction loop](Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [agent disaster recovery](Week3_Lecture_5_Product_That_Learns_After_Release/08_Agent_Disaster_Recovery_Is_A_Runbook_Written_Before_The_Incident.md)

## How a product learns after release

```mermaid
flowchart LR
    subgraph Signals["1. Signals"]
        S["Logs, webhooks, scans,<br/>support, sales, evals"]
    end
    subgraph Changes["2. Changes mapped to real problems and features"]
        P["Problem:<br/>an issue"] --> C["Change:<br/>a pull request"] --> F["Feature:<br/>a feature map entry"]
    end
    subgraph Memory["3. Product memory"]
        D["Decision records,<br/>knowledge base"]
        E["Eval cases"]
        X["AGENTS.md,<br/>principles, skills"]
        V["Product vision"]
    end
    S --> P
    F --> V
    C --> D
    C --> E
    C --> X
    Memory -.->|"context for the next activity"| P
    style Memory fill:#fff,stroke:#d44
```

Notes: [signals](Week3_Lecture_5_Product_That_Learns_After_Release/03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md) · [signal to reply](Week3_Lecture_5_Product_That_Learns_After_Release/04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md) · [where the lesson goes](Week3_Lecture_5_Product_That_Learns_After_Release/09_Every_Activity_Ends_With_Where_Did_The_Lesson_Go.md) · [feature map](Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [ADRs](Week3_Lecture_2_SDLC_Development_Environment/01_ADRs_Keep_The_Why_In_The_Repo.md)

## Lectures

Each row opens the folder README, which has the notes grid with descriptions and keywords.

| Lecture | What it covers | Notes |
|---|---|---|
| W1 L1 [Mechanics behind generative AI](Lecture_1_Mechanics_Behind_Generative_AI/README.md) | Tokens, next-token prediction, ChatML, the harness loop, tools, MCP, skills | 17 |
| W1 L2 [Context, AGENTS.md, skills, tools](Lecture_2_Context_Agents_md_Skills_Tools/README.md) | What the harness puts in front of the model: hooks, router skills, prompt injection, subagents | 14 |
| W1 L3 [Simplify codebase and knowledge base](Lecture_3_Simplify_Codebase_&_Knowledge_Base/README.md) | Fix the codebase first, then build knowledge agents can reach | 14 |
| W1 L4 [Harness](Lecture_4_Harness/README.md) | Lock-in, portability, fleets, Pi and Herdr, model routing, cost per task | 18 |
| W1 L5 [Workflows, not tool sets](Lecture_5_Workflows_not_tool_sets/README.md) | Skills as workflows, review before merge, fleet lab and its threat model | 15 |
| W2 L1 [Agent primitives](Week2_Lecture_1_Agent_Primitives/README.md) | Prompts, loop limits, context, memory, evals, hooks, caching, code mode | 27 |
| W2 L2 [Building an agent](Week2_Lecture_2_Building_an_Agent/README.md) | Decision models, workflows, cache and model routing, durable and always-on agents | 25 |
| W2 L3 [MCP, resources, skills](Week2_Lecture_3_MCP_MCP+Resources_Skills/README.md) | Resources, skills over MCP, server instructions, events, apps, sandboxes | 20 |
| W2 L4 [A2A and multi-agent collaboration](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/README.md) | When a task earns a subagent, teams and swarms, agents as services, long runs | 22 |
| W2 L5 [Agent reliability](Week2_Lecture_5_Agent_Reliability/README.md) | Guardrails, observability, evals, judge metrics, replay | 17 |
| W3 L1 [Product engineering](Week3_Lecture_1_Product_Engineering/README.md) | Outcome over output, ownership, delegation risk, change quality, primitives | 11 |
| W3 L2 [SDLC and development environment](Week3_Lecture_2_SDLC_Development_Environment/README.md) | AGENTS.md map, ADRs, evidence and enforcement, PR review, showing a change, verification tools | 21 |
| W3 L3 [AI-native product development](Week3_Lecture_3_AI_Native_Product_development/README.md) | Deterministic skills, several AI reviewers, verification skills, background and cloud agents | 10 |
| W3 L4 [Verifying product outcomes](Week3_Lecture_4_Verify_Outcome/README.md) | Evidence by risk, forged proof, tickets for agents, R1–R4 and trust, system diff, quality gate | 5 |
| W3 L5 [Products that learn after release](Week3_Lecture_5_Product_That_Learns_After_Release/README.md) | Signals, observation, synthesis, decisions and feedback loops: friction loop, weekly deletion run, signals, signal-to-reply workflow, when the agent stops, over-building agents, recurring problems, disaster recovery, feedback loop, enforcing checks | 10 |
| W4 L1 [Software factory](Week4_Lecture_1_Software_Factory/README.md) | Main and supporting agents, the lab, build, adopt or buy, dim factory, publishing repos as sites, testing agents, isolation, visual evidence, Herdr and the lab | 6 |
| W2–W4 [Review reminders](notes_for_later_use/README.md) | What I want to check or decide later, by episode | 100 |
| Extra [Real researchers](real_researchers/README.md) | Why a client pays for my agent: market, pricing, proposals | 2 |
| Setup | [How to start a Challenge](how-to-start-mega-dev-challenge.md), [known sign-in issues](mega-mcp-auth-issues.md) | 2 |

## Skills

The first four are pinned, verbatim copies of other people's skills, kept as examples of good structure. They sit in `.claude/skills/`, where Claude Code loads project skills, and each has a `SOURCE.md` with the repository, commit, version and license. Read the code before you run anything. The status of each copy is in [CHANGELOG.md](CHANGELOG.md). The rest I wrote.

| Folder | Kind | What it is |
|---|---|---|
| [.claude/skills/explainer/](.claude/skills/explainer/SOURCE.md) | Pinned copy | The `explainer` skill: Markdown with data blocks to an interactive HTML page |
| [.claude/skills/anatomy/](.claude/skills/anatomy/SOURCE.md) | Pinned copy | The `anatomy` skill: draws an idea as an isometric SVG figure. A pinned copy |
| [.claude/skills/knowledge/](.claude/skills/knowledge/SOURCE.md) | Pinned copy | The `knowledge` skill: designs a knowledge base and leaves it a skill of its own |
| [.claude/skills/system-diff/](.claude/skills/system-diff/SOURCE.md) | Pinned copy | The `system-diff` skill by overment: one gray HTML page per PR, five layers, a checker script. A pinned copy, scripts read and not run |
| [.claude/skills/review-loop/](.claude/skills/review-loop/README.md) | Mine | A `review-loop` skill and a read-only `review-second-eyes` agent (`model: claude-sonnet-5-5` in its header): independent review before the PR, then the PR until CI and bots are green, `MAX = 3` rounds per loop, no merge. Built from [Lecture 5: 02](Lecture_5_Workflows_not_tool_sets/02_Merge_Review_Second_Pair_Of_Eyes.md). |
| [.claude/skills/write-adr/](.claude/skills/write-adr/SKILL.md) | Mine | `write-adr`: writes an Architecture Decision Record in `docs/decisions/`, or supersedes an earlier one. Based on [W3 L2 01](Week3_Lecture_2_SDLC_Development_Environment/01_ADRs_Keep_The_Why_In_The_Repo.md) |
| [.claude/skills/feature-map/](.claude/skills/feature-map/SKILL.md) | Mine | `feature-map`: build a map of features with labelled links, list what a change touches, record what a fix taught. The map of these notes is in [docs/feature-map/](docs/feature-map/README.md) |
| [.claude/skills/create-verification-skill/](.claude/skills/create-verification-skill/SKILL.md), [.claude/skills/maintain-verification-skill/](.claude/skills/maintain-verification-skill/SKILL.md) | Mine | My versions of the pstack verification skills, adapted for Claude Code with a deliberate-break check, reuse of existing tests and a user yes before any launch. Based on [W3 L3 04](Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) and [05](Week3_Lecture_3_AI_Native_Product_development/05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) |
| [.agents/fleet-lab/](.agents/fleet-lab/README.md) | Mine | `fleet-plan`, `fleet-run` and `fleet-worker` skills for Pi and Claude Code, a Pi runner script (a worktree per item, `xargs -P` cap), a Claude worker agent with `isolation: worktree`, and an installer that puts the skills in `.agents/skills/` with `.claude/skills/` symlinks. Built from [Lecture 5: 09](Lecture_5_Workflows_not_tool_sets/09_Local_Fleet_Lab_Sandboxes_And_Worktrees.md). Windows versions (`install.ps1`, `run-pi-workers.ps1`). Shell logic tested with a stub `pi`. No model run yet. Read [Lecture 5: 10](Lecture_5_Workflows_not_tool_sets/10_Fleet_Lab_Threat_Model.md) before any run |

## The lecturer's reference setup

The tools and workflows the lecturer names across the lectures. They are the lecturer's choices, not my recommendations, and I have not checked each tool's fit. A new tool from a lecture gets a row. "Not yet covered" means no note reads it yet.

| Episode | Name | What it does | Notes |
|---|---|---|---|
| S01E04 | [PostHog](https://posthog.com/), [Axiom](https://axiom.co/docs) | Observability and product telemetry | [L4 09](Lecture_4_Harness/09_Teamwork_Knowledge_Base_Tool_Stack.md) |
| S01E04 | [Vercel](https://vercel.com/), [Minio](https://www.min.io/), [Depot](https://depot.dev/), [Cloudflare](https://www.cloudflare.com/) with [Alchemy](https://alchemy.run/), [Tailscale](https://tailscale.com/), [UploadThing](https://uploadthing.com/) | Build, storage and remote reach | [L4 09](Lecture_4_Harness/09_Teamwork_Knowledge_Base_Tool_Stack.md) |
| S01E04 | [Pi](https://pi.dev/), [Herdr](https://herdr.dev/), [Moshi](https://getmoshi.app/), [OpenRouter](https://openrouter.com/) | Agent surfaces and harnesses | [L4 09](Lecture_4_Harness/09_Teamwork_Knowledge_Base_Tool_Stack.md) |
| S01E04 | [XState](https://stately.ai/docs/xstate), [Effect](https://effect.website/), [oxlint](https://oxc.rs/), [mdsvex](https://svelte.dev/docs/cli/mdsvex) | Typed app substrate | [L4 09](Lecture_4_Harness/09_Teamwork_Knowledge_Base_Tool_Stack.md) |
| S01E04 | [Clerk](https://clerk.com/), [Convex](https://www.convex.dev/) | Auth and backend | [L4 09](Lecture_4_Harness/09_Teamwork_Knowledge_Base_Tool_Stack.md) |
| S01E04 | [Linear](https://linear.app/), [Stripe](https://stripe.com/), [Resend](https://resend.com/), [Attio](https://attio.com/) | Work the agent can write | [L4 09](Lecture_4_Harness/09_Teamwork_Knowledge_Base_Tool_Stack.md) |
| S01E04 | [Paper](https://paper.design/), [Figma](https://figma.com/) | Design | [L4 09](Lecture_4_Harness/09_Teamwork_Knowledge_Base_Tool_Stack.md) |
| S01E04 | [Claude Code](https://code.claude.com/docs/en/github-actions), [Cursor](https://cursor.com/docs/cli/github-actions), [Devin](https://devin.ai/), [CodeRabbit](https://www.coderabbit.ai/) | Agents that run in GitHub comments and pull requests. The eight uses are listed below the table | [L4 10](Lecture_4_Harness/10_Automation_Repository_Agents.md) |
| S01E04 | [overment/limen](https://github.com/overment/limen) | The repository the lecturer asks to study: coordinator, workers and supervisor from text files, worktrees, Pi extensions and Herdr. His four steps are listed below the table. My notes read commit `01fc400` | [L4 07](Lecture_4_Harness/07_Multi_Agent_Coordination.md), [L4 15](Lecture_4_Harness/15_Pi_Limen_Behind_The_Scenes.md) |
| S01E05 | sol-loop | Asks a second model family to review a change, fixes, repeats up to three loops, then files a PR | [13](Lecture_5_Workflows_not_tool_sets/13_How_The_Sol_Loop_Got_Here.md#2-how-the-sol-loop-got-here-seven-edits) |
| S01E05 | File PR | Files a concise PR with a good title and description, using bad and good examples | [08](Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md) |
| S01E05 | Babysit PR, watch pull request | Keeps watching a PR until reviewers and CI are green | [08](Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md) |
| S01E05 | File upload | Shows a video in a PR without committing it to the repo | [08](Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md) |
| S01E05 | PR comment skill | Makes an agent say that it, and which model, wrote a comment | [08](Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md) |
| S01E05 | Full Send, Full Stop | Workflow skills: to a merged PR, or to a PR ready for me | [08](Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md) |
| S01E05 | Nightly PR triage | A scheduled prompt: cheap delegates audit PRs, strong delegates verify, a list of eight or fewer | [04](Lecture_5_Workflows_not_tool_sets/04_Executable_Markdown_Skills_As_Programs.md) |
| S01E05 | [T3 Code](https://github.com/pingdotgg/t3code) | The lecturer's GUI harness for Codex, Claude and others | [13](Lecture_5_Workflows_not_tool_sets/13_How_The_Sol_Loop_Got_Here.md#2-how-the-sol-loop-got-here-seven-edits) |
| S01E05 | [Matt Pocock's skills](https://github.com/mattpocock/skills) | Includes the grilling skill used to settle a plan with the agent | [08](Lecture_5_Workflows_not_tool_sets/08_Skills_As_Building_Blocks.md) |
| S02E01 | [AI SDK](https://vercel.com/ai-sdk) | Vercel's TypeScript toolkit for multi-provider model calls, tools and agent loops. The lecturer prefers official SDKs over it | [21](Week2_Lecture_1_Agent_Primitives/21_AI_SDK_Or_Official_SDKs.md) |
| S02E01 | [Pi](https://github.com/earendil-works/pi) | Minimal terminal agent harness, loop in `packages/agent` | [19](Week2_Lecture_1_Agent_Primitives/19_Pi_LangGraph_DeepSeek_Harnesses.md), [20](Week2_Lecture_1_Agent_Primitives/20_Loop_Hooks_Declared.md) |
| S02E01 | [Goose](https://github.com/aaif-goose/goose) | Open-source agent harness named as a loop implementation | [03](Week2_Lecture_1_Agent_Primitives/03_Agent_Loop_Stop_Limits_Recovery.md) (loop source not read) |
| S02E01 | DeepSeek Harness paper ([arXiv 2608.25512](https://arxiv.org/abs/2608.25512)) | A composability paper, not an agent harness | [19](Week2_Lecture_1_Agent_Primitives/19_Pi_LangGraph_DeepSeek_Harnesses.md) |
| S02E01 | [mem0](https://mem0.ai/), [supermemory](https://supermemory.ai/), [Hindsight](https://hindsight.vectorize.io/), [lamarck](https://github.com/johnlindquist/lamarck) | Agent memory projects | [10](Week2_Lecture_1_Agent_Primitives/10_Memory.md) |
| S02E01 | [Treg](https://github.com/superdesigndev/treg) | Hosted proxy and registry for external tools | [09](Week2_Lecture_1_Agent_Primitives/09_Tool_Search_And_Proxy_Gateway.md) |
| S02E01 | [Mastra](https://mastra.ai/) | Agent framework used in the transcript demo, worked example only | [15](Week2_Lecture_1_Agent_Primitives/15_Trace_A_Run_And_Size_Its_Step_Limit.md), [16](Week2_Lecture_1_Agent_Primitives/16_Evals_For_Agent_Changes.md) |
| S02E02 | Jev ([LLM Gateway docs](https://docs.llmgateway.io/features/system-one)) | TypeSafe's hosted decision model: typed answers with per-option probabilities | [01](Week2_Lecture_2_Building_an_Agent/01_LLM_vs_Classification.md), [04](Week2_Lecture_2_Building_an_Agent/04_Jev_And_Microsoft_Decision_1.md) |
| S02E02 | [Microsoft-Decision-1](https://ai.azure.com/catalog/models/Microsoft-Decision-1) | Microsoft's decision model on Foundry, Qwen3.5-9B post-trained, preview. Not named by the lecturer, added as the Azure counterpart | [04](Week2_Lecture_2_Building_an_Agent/04_Jev_And_Microsoft_Decision_1.md) |
| S02E02 | [Mastra](https://mastra.ai/) | Framework with `createStep`, suspend and resume, named in the S02E02 article and the transcript demo | [06](Week2_Lecture_2_Building_an_Agent/06_Workflow_vs_LangGraph.md) |
| S02E02 | [OpenRouter](https://openrouter.com/), [Amazon Bedrock](https://aws.amazon.com/bedrock/model-choice/), [Azure AI Foundry](https://azure.microsoft.com/en-us/products/ai-foundry/models) | Provider gateways named in the S02E02 article | [13](Week2_Lecture_2_Building_an_Agent/13_LLM_Adapters_And_Gateway.md), [11](Week2_Lecture_2_Building_an_Agent/11_Model_Routing_In_LangGraph.md) |
| S02E02 | [pi-durable](https://github.com/earendil-works/pi/tree/main/packages/durable), [pi-until](https://github.com/joelhooks/pi-until) | Durable execution and watchers for Pi, named in the S02E02 article | [22](Week2_Lecture_2_Building_an_Agent/22_Long_Horizon_Runs_Concurrency_Durability_Watchers.md), [24](Week2_Lecture_2_Building_an_Agent/24_Pi_Durable_How_It_Recovers_Long_Running_Tasks.md) |
| S02E03 | [Streamable MCP server template](https://github.com/iceener/streamable-mcp-server-template) | The lecturer's TypeScript template for MCP servers | [01](Week2_Lecture_3_MCP_MCP+Resources_Skills/01_MCP_Resources_Static_Context_And_Sampling.md) (not read) |
| S02E03 | [Spotify MCP server](https://github.com/iceener/spotify-streamable-mcp-server) | The lecturer's personal MCP server, used as the example of shaping tools | [05](Week2_Lecture_3_MCP_MCP+Resources_Skills/05_HATEOAS_In_MCP_Tool_Results_Spotify_Example.md) |
| S02E03 | [Goose](https://github.com/aaif-goose/goose) | Client in the transcript that shows an MCP elicitation form | [15](Week2_Lecture_3_MCP_MCP+Resources_Skills/15_MCP_Apps_And_The_Lecturers_Preview_Tool.md) (elicitation compared with MCP Apps) |
| S02E03 | [Mastra](https://mastra.ai/) | Framework in the transcript for MCP resources, code mode and skills | [01](Week2_Lecture_3_MCP_MCP+Resources_Skills/01_MCP_Resources_Static_Context_And_Sampling.md) (resources), [17](Week2_Lecture_3_MCP_MCP+Resources_Skills/17_Workspaces_And_Code_Sandboxes_In_Frameworks.md) (workspace) |
| S02E04 | [agent-card-boundary](https://github.com/MEGA-DOT-DEV/examples/tree/main/examples/agent-card-boundary) | The lecturer's example: a caller session gets only the tools its agent card allows, 8 runs per setup | [W2 L4 05](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/05_Agent_Card.md), [11](Week2_Lecture_4_A2A_Multi+Agent+Collaboration/11_Caller_Gets_Only_Its_Own_Tools.md) |
| S02E05 | [step-replay](https://github.com/MEGA-DOT-DEV/examples/tree/main/examples/step-replay) | The lecturer's example: record a run, ask the agent why it took a step, replay that step five times | [W2 L5 09](Week2_Lecture_5_Agent_Reliability/09_A_Flaky_Case_Is_Read_At_Its_First_Divergent_Step_And_The_Models_Own_Explanation_Is_A_Hypothesis_I_Test_By_Replay.md), [14](Week2_Lecture_5_Agent_Reliability/14_Replay_Is_Evidence_Only_As_A_Controlled_Experiment_One_Changed_Thing_A_Placebo_Edit_Stubbed_Tools_And_Counts_And_A_Confirmed_Fix_Becomes_A_Regression_Case.md) |
| S03E01 | [unknown-unknowns skill](https://github.com/overment/skills/tree/main/skills/unknown-unknowns) | Suggests questions I did not know to ask | [10](Week3_Lecture_1_Product_Engineering/10_Mind_Map_And_Explain_It_Back.md) |
| S03E01 | Review and Recommend skill (Kent) | Gathers context, lists options with effort and one-way or two-way door, recommends one | [02](Week3_Lecture_1_Product_Engineering/02_Connecting_Agent_To_The_Data.md) |
| S03E01 | [Grok Bot](https://docs.grok.com/grok-bot/routine-triggers) | Routines woken by triggers, the example for the Subscriptions primitive | [07](Week3_Lecture_1_Product_Engineering/07_Grokbot_Subscriptions_Primitive.md) |
| S03E01 | [Agent Ready](https://www.agentready.org/) | Named for looking at what existing systems can offer agents | Not yet covered |
| S03E02 | [kentcdodds/kody](https://github.com/kentcdodds/kody) | The lecturer's slides come from this repository: the AGENTS.md map, the ADR page and the PR template as an intent contract | [W3 L2 01](Week3_Lecture_2_SDLC_Development_Environment/01_ADRs_Keep_The_Why_In_The_Repo.md), [02](Week3_Lecture_2_SDLC_Development_Environment/02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md), [06](Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) |
| S03E03 | [create-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md), [maintain-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/maintain-verification-skill/SKILL.md) | Generate a skill that drives my app, and keep its feature map honest | [W3 L3 04](Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) |
| S03E03 | CodeRabbit, Bugbot, Devin | AI reviewers that find different things | [W3 L3 03](Week3_Lecture_3_AI_Native_Product_development/03_Several_Reviewers_Find_Different_Things_Up_To_A_Point.md) |
| S03E03 | [Claude Code cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web), [Codex cloud](https://learn.chatgpt.com/docs/cloud) | Cloud agents for work beyond one machine | [W3 L3 09](Week3_Lecture_3_AI_Native_Product_development/09_Cloud_Agents.md) |
| S03E03 | [security-audit skill](https://github.com/cloudflare/security-audit-skill), [Sentry](https://sentry.io/) | Scheduled security checks, errors reported to agents | [W3 L3 10](Week3_Lecture_3_AI_Native_Product_development/10_Feedback_Structures_For_Agents.md) |
| S03E03 | The speaker's `ship` package | Walks the steps to merge and deploy | [W3 L3 01](Week3_Lecture_3_AI_Native_Product_development/01_PR_Review_Deterministic_Skills.md) (package not read) |
| S03E04 | [Kody validate workflow](https://github.com/kody-hq/kody/blob/main/.github/workflows/validate.yml) | About 30 deterministic checks as one quality gate on GitHub Actions | [W3 L4 05](Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) |
| S03E04 | [/system-diff skill](https://github.com/overment/skills/tree/main/skills/system-diff) | Builds a system diff page for one PR: answer, decisions, map, parts, files | [W3 L4 04](Week3_Lecture_4_Verify_Outcome/04_System_Diff_Skill.md) |
| S03E04 | [VMPal](https://vmpal.com/) | Virtual machines on Apple silicon for GUI tests an agent can drive | [W4 L1 04](Week4_Lecture_1_Software_Factory/04_Isolation_Options_The_Wall_And_What_I_Let_Through_It.md) |
| S03E04 | [Clerk](https://clerk.com/) | Sign-in service the lab tests with a special mode | [L4 09](Lecture_4_Harness/09_Teamwork_Knowledge_Base_Tool_Stack.md) (as part of the stack, the test mode is not covered) |
| S03E04 | [Superwhisper](https://superwhisper.com/) | Voice notes with comments on a system diff | Not yet covered |
| S03E04 | [Claude Code cloud routines](https://code.claude.com/docs/en/routines) | Scheduled or event-triggered routines that read job history | [L5 04](Lecture_5_Workflows_not_tool_sets/04_Executable_Markdown_Skills_As_Programs.md) (scheduled prompts) |
| S03E04 | Bugbot, CodeRabbit, Devin | Reviewers on the example PR | [W3 L3 03](Week3_Lecture_3_AI_Native_Product_development/03_Several_Reviewers_Find_Different_Things_Up_To_A_Point.md) |
| S03E05 | [Kody friction log and harness engineering docs](https://github.com/kody-hq/kody/blob/main/docs/contributing/friction-log.md) | How the lecturer's repo files friction and turns repeated guidance into checks. Its [disaster recovery docs](https://github.com/kody-hq/kody/blob/main/docs/contributing/disaster-recovery.md) are the model for the agent recovery runbook | [W3 L5 01](Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md), [08](Week3_Lecture_5_Product_That_Learns_After_Release/08_Agent_Disaster_Recovery_Is_A_Runbook_Written_Before_The_Incident.md) |
| S04E01 | [Herdr desktop app](https://github.com/herdrdev/herdr-app), [Pi](https://github.com/earendil-works/pi) | Workspace and harness for the software factory | [W4 L1 01](Week4_Lecture_1_Software_Factory/01_Buy_The_Factory_Parts_Build_Its_Judgment.md) |
| S04E01 | [herdr-pi-split](https://github.com/johnlindquist/herdr-pi-split), [herdr-pi-lab](https://github.com/johnlindquist/herdr-pi-lab), [herdr-pi-role](https://github.com/johnlindquist/herdr-pi-role) | Pi extensions for `/split`, `/lab` and `/agent` | [W4 L1 01](Week4_Lecture_1_Software_Factory/01_Buy_The_Factory_Parts_Build_Its_Judgment.md) |
| S04E01 | [RentAPlace](https://github.com/johnlindquist/rentaplace) | Sample vacation rental app the factory grows around | [W4 L1 01](Week4_Lecture_1_Software_Factory/01_Buy_The_Factory_Parts_Build_Its_Judgment.md) |
| S04E01 | [here.now](https://here.now/) | Static hosting for snapshot pages from a side conversation | [W4 L1 02](Week4_Lecture_1_Software_Factory/02_A_Site_From_A_Repo_Start_With_Who_May_Read_It.md) |
| S04E01 | [celld](https://github.com/denoland/celld), [Specter](https://github.com/MEGA-DOT-DEV/examples/tree/main/examples/specter) | Self-hosted runtime and the lesson text's example background agent | Not yet covered |

<details>
<summary>The lecturer's lists from S01E04: eight background uses and the limen steps</summary>

Uses of agents that run in GitHub, as the lecturer lists them:

1. Keep documentation, a knowledge base, or even the entire website up to date
2. Convert an issue into a pull request enriched with the necessary context
3. Review pull requests as soon as they are created and leave a brief comment ([pr-review-rules example](https://github.com/MEGA-DOT-DEV/examples/tree/main/examples/pr-review-rules))
4. Autonomously fix small bugs and publish the changes
5. Detect issues in code and dependencies
6. Assign pull requests to the person responsible for a given feature
7. Gather data from external systems or even from people
8. Handle routine tasks such as cleaning up dead code

His steps to apply limen (it runs on macOS and Linux). He says that if one thing is taken from S01E04, it should be this repository: play with it, chat about it with an agent, and extract ideas:

1. Run `limen init`
2. Shape `vision.md` and `styleguide.md` together with an agent
3. Install Pi and Herdr
4. Open Pi and ask it to implement something

</details>

The lecturer says not everything on the stack list will be useful for everyone. It is also a source of inspiration for refreshing a stack. My reading of why each category matters for agents is in [Lecture 4: 09 Teamwork](Lecture_4_Harness/09_Teamwork_Knowledge_Base_Tool_Stack.md).

## How claims are checked

The flow of a claim is in the diagram under [Start here](#start-here). A lecture is one author's view at one moment. It can be outdated, stale, or wrong. So nothing is copied into a note unchecked.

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

## Repository rules

The rules for working in this repo are in [AGENTS.md](AGENTS.md). [CLAUDE.md](CLAUDE.md) only imports it. The main ones:

- Check what already exists before writing. Extend or link, do not duplicate.
- Fact-check the lecturer. Fix outdated facts in the body and everywhere they repeat.
- Diagrams are Mermaid only.
- **Note shape:** one fixed shape for every note (`# N. Title`, a `>` summary, `Related:`, sections, Mermaid only). The rules are in [.claude/rules/note-format.md](.claude/rules/note-format.md).
- **Content scope:** the notes hold how I think, analyze and struggle. They never hold Aras business secrets, customer data, PII, credentials or other Restricted Data. Examples are abstracted.
- Never read or print `.env`, `github.pat` or `configuration.txt`.
- Do not commit unless asked. One branch per lecture.
- These notes are drafted with AI assistance (Claude Code). When you share one outside this repository, add: "Prepared with AI assistance; reviewed and validated by [Name]."

## References I check against

Each note lists its own sources. These are the ones I rely on most, from the Sources sections of all notes, Lectures 1 and 2 included (reviewed 2026-12-27). I prefer the first four groups. A blog or write-up is only used to find a topic, and the note that uses it marks it as lower trust.

| Group | Sources |
|---|---|
| Harness and model vendors | Claude Code docs: [memory](https://code.claude.com/docs/en/memory), [skills](https://code.claude.com/docs/en/skills), [hooks](https://code.claude.com/docs/en/hooks), [subagents](https://code.claude.com/docs/en/sub-agents), [permissions](https://code.claude.com/docs/en/permissions), [best practices](https://code.claude.com/docs/en/best-practices), [scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks), [Agent SDK loop](https://code.claude.com/docs/en/agent-sdk/agent-loop). Claude platform: [tool search](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool), [programmatic tool calling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling), [choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model). OpenAI: [Codex AGENTS.md](https://developers.openai.com/codex/guides/agents-md), [prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching), [harness engineering](https://openai.com/index/harness-engineering). [Pi docs](https://pi.dev/docs/latest) |
| Engineering write-ups by vendors | Anthropic: [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), [Multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system), [Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), [Writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents), [Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp), [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), [Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills), [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents). Cloudflare: [Code Mode](https://blog.cloudflare.com/code-mode) |
| Specifications and formats | [MCP](https://modelcontextprotocol.io/specification/2025-11-25/server/tools), [A2A](https://a2a-protocol.org/latest/topics/key-concepts/), [Agent Skills](https://agentskills.io/specification), [AGENTS.md](https://agents.md/), [Open Knowledge Format v0.2](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md), [MADR](https://adr.github.io/madr/), [MDX](https://mdxjs.com/docs/what-is-mdx/) and [mdsvex](https://mdsvex.pngwn.io/docs) |
| Frameworks, tools and platforms | [LangGraph](https://docs.langchain.com/oss/python/langgraph/graph-api), [Mastra](https://mastra.ai/docs/workflows/control-flow), [AI SDK](https://ai-sdk.dev/docs/ai-sdk-core/tools-and-tool-calling), [Docker Sandboxes](https://docs.docker.com/ai/sandboxes), [CodeRabbit](https://docs.coderabbit.ai/pr-reviews/pre-merge-checks), [GitHub protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches), [Letta](https://docs.letta.com/letta_memgpt), [Arize Phoenix](https://arize.com/docs/phoenix/self-hosting), [Husky](https://github.com/typicode/husky/blob/main/docs/how-to.md) |
| Security and delivery research | [OWASP Top 10 for LLM and GenAI](https://genai.owasp.org/initiatives/top-10-for-llm-and-genai/), [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-2026/), [Simon Willison: the lethal trifecta](https://simonwillison.net/2025/jun/16/the-lethal-trifecta/), [DORA 2025 report](https://research.google/pubs/dora-2025-state-of-ai-assisted-software-development-report/) |
| Papers | [Evaluating AGENTS.md (arXiv 2602.11988)](https://arxiv.org/abs/2602.11988), [ImpossibleBench (2510.20270)](https://arxiv.org/abs/2510.20270), [EvilGenie (2511.21654)](https://arxiv.org/abs/2511.21654), [Meta ACH mutation-guided tests (2501.12862)](https://arxiv.org/abs/2501.12862), [SkillsBench (2602.12670)](https://arxiv.org/abs/2602.12670), [TypedBench (2610.11392)](https://arxiv.org/abs/2610.11392), [Mem0 (2504.19413)](https://arxiv.org/abs/2504.19413), [Zep (2501.13956)](https://arxiv.org/abs/2501.13956), [Language models don't always say what they think (2305.04388)](https://arxiv.org/abs/2305.04388), [Towards understanding sycophancy (2310.13548)](https://arxiv.org/abs/2310.13548), [Reasoning models don't always say what they think (Anthropic)](https://www.anthropic.com/research/reasoning-models-dont-say-think), [Psychological safety (Edmondson, 1999)](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Group_Performance/Edmondson%20Psychological%20safety.pdf) |
| Course material and examples | [MEGA-DOT-DEV/examples](https://github.com/MEGA-DOT-DEV/examples) and my fork [Glareone/mega-dev-examples](https://github.com/Glareone/mega-dev-examples), [overment/skills](https://github.com/overment/skills), [overment/limen](https://github.com/overment/limen), [kentcdodds/kody](https://github.com/kentcdodds/kody), [dzhng/jevgrep](https://github.com/dzhng/jevgrep), [Karpathy's llm-wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) |
| Methods and practice (lower trust) | [Diátaxis](https://diataxis.fr/), [Evergreen notes](https://notes.andymatuschak.org/z5E5QawiXCMbtNtupvxeoEX), [KCS v6 Practices Guide](https://library.serviceinnovation.org/KCS/KCS_v6/KCS_v6_Practices_Guide), [Cognition: SWE-grep](https://cognition.com/blog/swe-grep) |
