# Review reminders

> Short notes that say what I want to come back to, check or decide later. They do not fix the lecture notes. I open one on its review date, decide, then update the lecture note or delete the reminder.

File names follow `date-topic-sNNeNN-note-NN.md`: the date I wrote it, a findable topic, the episode, and the lecture note it belongs to. A reminder links to its lecture note, and each lecture README lists its reminders. Related: [root README](../README.md)

## How the reminders connect to the lectures

```mermaid
flowchart LR
    E1["S02E01 reminders (18)"] --> L1["Week 2, Lecture 1: Agent primitives"]
    E2["S02E02 reminders (18)"] --> L2["Week 2, Lecture 2: Building an agent"]
    E3["S02E03 reminders (14)"] --> L3["Week 2, Lecture 3: MCP, resources and skills"]
    E4["S02E04 reminders (11)"] --> L4["Week 2, Lecture 4: A2A and multi-agent collaboration"]
    E5["S02E05 reminders (5)"] --> L5["Week 2, Lecture 5: Agent reliability"]
    E6["S03E01 reminders (2)"] --> L6["Week 3, Lecture 1: Product engineering"]
    E7["S03E02 reminders (16)"] --> L7["Week 3, Lecture 2: SDLC development environment"]
    E8["S03E03 reminders (1)"] --> L8["Week 3, Lecture 3: AI-native product development"]
    E9["S03E04 reminders (4)"] --> L9["Week 3, Lecture 4: Verify product outcomes"]
    E10["S03E05 reminders (8)"] --> L10["Week 3, Lecture 5: Products that learn after release"]
    E11["S04E01 reminders (3)"] --> L11["Week 4, Lecture 1: Software factory"]
    style E5 fill:#d44,stroke:#d44,color:#fff
```

## S02E01: agent primitives

Lecture README: [Week 2, Lecture 1](../Week2_Lecture_1_Agent_Primitives/README.md)

| File | Name | What to review | Keywords | Note |
|---|---|---|---|---|
| [2026-11-15-recall-first-prompt-step-s02e01-note-01.md](2026-11-15-recall-first-prompt-step-s02e01-note-01.md) | Recall-first step before answering | Ask the model to recall what it knows, which methods apply and what the answer must satisfy before it acts | recall, latent space activation, prompt step | 01 |
| [2026-11-15-agent-code-sandboxing-s02e01-note-04.md](2026-11-15-agent-code-sandboxing-s02e01-note-04.md) | Sandboxing for agent-run code | Let the agent write and run Python or CLI code in a sandbox without getting out of control | sandbox, agent code, python, cli | 04 |
| [2026-11-15-agent-boundaries-s02e01-note-05.md](2026-11-15-agent-boundaries-s02e01-note-05.md) | Review the boundary structure | Review how boundaries, meaning what the agent must not do, are structured in my agents | boundaries, system prompt, must not do | 05 |
| [2026-11-15-review-compression-tools-and-prompt-s02e01-note-07.md](2026-11-15-review-compression-tools-and-prompt-s02e01-note-07.md) | Review my compression mechanism | Make sure compression never compresses tool definitions and other critical prompt pieces | compression, tool definitions, stable front, compaction | 07 |
| [2026-11-15-tool-search-instead-of-many-tools-s02e01-note-08.md](2026-11-15-tool-search-instead-of-many-tools-s02e01-note-08.md) | Tool search instead of many tools | Let the agent know its capabilities without loading every schema and decide which tools stay always available | tool search, schemas, awareness | 08 |
| [2026-11-15-manage-many-tools-gateway-s02e01-note-09.md](2026-11-15-manage-many-tools-gateway-s02e01-note-09.md) | Proxy gateway for many tools | A gateway with a disabled-by-default registry, discovery, authorization and description-change approval | gateway, registry, authorization, approval | 09 |
| [2026-11-15-memory-projects-mem0-supermemory-hindsight-s02e01-note-10.md](2026-11-15-memory-projects-mem0-supermemory-hindsight-s02e01-note-10.md) | Review Mem0, supermemory, Hindsight | Re-review the three memory projects I compared before choosing my approach | mem0, supermemory, hindsight, memory | 10 |
| [2026-11-15-memory-redisearch-bm25-review-s02e01-note-10.md](2026-11-15-memory-redisearch-bm25-review-s02e01-note-10.md) | Revisit my memory design | Compare my flat RediSearch BM25 memory with relations, placement and append-only pieces | redisearch, bm25, relations, append-only | 10 |
| [2026-11-15-audit-ledger-review-s02e01-note-12.md](2026-11-15-audit-ledger-review-s02e01-note-12.md) | Review my audit ledger | Review keeping the audit log in graph state instead of memory, and its implementation | ledger, audit log, graph state | 12 |
| [2026-11-15-memory-operations-reflect-s02e01-note-13.md](2026-11-15-memory-operations-reflect-s02e01-note-13.md) | Memory operations: reflect and maintenance | My memory has search, update and insert but no reflect; consider reflect, consolidation and maintenance loops | reflect, consolidation, maintenance, hindsight | 13 |
| [2026-11-15-review-pi-langgraph-deepseek-harnesses-s02e01-note-19.md](2026-11-15-review-pi-langgraph-deepseek-harnesses-s02e01-note-19.md) | Review Pi, LangGraph, DeepSeek harnesses | How the three harnesses differ and what each teaches about who owns the loop | pi, langgraph, deepseek, loop ownership | 19 |
| [2026-11-15-loop-hooks-next-goal-s02e01-note-20.md](2026-11-15-loop-hooks-next-goal-s02e01-note-20.md) | Hooks as my next goal | Which hook points to expose in my harness, what each may do, and fail-open or fail-closed | hooks, loop, fail-open, fail-closed | 20 |
| [2026-11-15-ai-sdk-replace-adapters-s02e01-note-21.md](2026-11-15-ai-sdk-replace-adapters-s02e01-note-21.md) | Replace my adapters with the AI SDK | Consolidate two adapters and two official SDKs into one layer, after a parity check | ai sdk, adapters, official sdks, parity check | 21 |
| [2026-11-15-a2a-peer-context-and-cancel-s02e01-note-22.md](2026-11-15-a2a-peer-context-and-cancel-s02e01-note-22.md) | What an orchestrator passes to an A2A peer | Decide between a decision summary and the full trace for a disposable peer, and handle task cancel | a2a, peer, decision summary, task cancel | 22 |
| [2026-11-15-self-configuration-s02e01-note-23.md](2026-11-15-self-configuration-s02e01-note-23.md) | Self-configuration of my harness | An agent that changes its own settings, tools and UI at runtime, and the guard around it | self-configuration, settings, runtime, guard | 23 |
| [2026-11-15-self-evolving-software-everything-is-a-plugin-s02e01-note-23.md](2026-11-15-self-evolving-software-everything-is-a-plugin-s02e01-note-23.md) | Self-evolving software, everything a plugin | Software that changes its own components at runtime and the everything-is-a-plugin architecture | self-evolving, plugin, opencode | 23 |
| [2026-11-15-pass-results-by-reference-s02e01-note-25.md](2026-11-15-pass-results-by-reference-s02e01-note-25.md) | Pass results by reference | Use a reference to a stored result instead of copying content into context | reference, memory segment, big results | 25 |
| [2026-11-15-tool-execution-instead-of-tool-calls-s02e01-note-25.md](2026-11-15-tool-execution-instead-of-tool-calls-s02e01-note-25.md) | Run tools from a script | Replace one call per tool with running the tool chain as code | code mode, tool chain, script | 25 |

## S02E02: building an agent

Lecture README: [Week 2, Lecture 2](../Week2_Lecture_2_Building_an_Agent/README.md)

| File | Name | What to review | Keywords | Note |
|---|---|---|---|---|
| [2026-11-22-cache-hit-target-95-99-s02e02-note-09.md](2026-11-22-cache-hit-target-95-99-s02e02-note-09.md) | Raise cache hit rate to 95-99% | My agent has a 75-89% hit rate; review whether 95-99% improves P90 and cost | cache hit rate, p90, cost | 09 |
| [2026-11-22-measure-latency-before-optimizing-s02e02-note-09.md](2026-11-22-measure-latency-before-optimizing-s02e02-note-09.md) | Measure latency before optimizing | Measure TTFT, token speed and the step waterfall first | ttft, token speed, step waterfall | 09 |
| [2026-11-22-cache-and-context-window-s02e02-note-10.md](2026-11-22-cache-and-context-window-s02e02-note-10.md) | Cache and context window stack | How the system prompt, tools, developer messages and a mid-turn message are laid out so the cache survives | context stack, cache, developer messages | 10 |
| [2026-11-22-model-routing-several-models-s02e02-note-11.md](2026-11-22-model-routing-several-models-s02e02-note-11.md) | Several models in one execution | Check my suspicions about model routing and several models in one LangGraph run | model routing, several models, langgraph | 11 |
| [2026-11-22-agent-freedom-needs-proof-of-control-s02e02-note-12.md](2026-11-22-agent-freedom-needs-proof-of-control-s02e02-note-12.md) | Agent freedom needs proof of control | Smarter models allow more freedom, so I need more proof that control stays mine | freedom, proof of control, filters | 12 |
| [2026-11-22-llm-adapters-and-gateway-review-s02e02-note-13.md](2026-11-22-llm-adapters-and-gateway-review-s02e02-note-13.md) | Provider approach: adapters and gateway | Review whether Azure AI Foundry and Anthropic support should become pure adapters with a gateway in front | adapters, gateway, azure foundry | 13 |
| [2026-11-22-execution-flows-skill-growth-s02e02-note-14.md](2026-11-22-execution-flows-skill-growth-s02e02-note-14.md) | Execution flows and skill growth | Load the skill that explains how to act, then do the job; review what happens as the skill grows | execution flow, skill, one skill per conversation | 14 |
| [2026-11-22-tool-navigation-odata-pydantic-s02e02-note-15.md](2026-11-22-tool-navigation-odata-pydantic-s02e02-note-15.md) | Tool errors and my setup | Compare my OData contract, MCP-side validation and Pydantic annotations with how others keep tool error rates low | tool errors, odata, pydantic, validation | 15 |
| [2026-11-22-memory-centric-events-ledger-journal-s02e02-note-16.md](2026-11-22-memory-centric-events-ledger-journal-s02e02-note-16.md) | Memory-centric agent: Ledger or Journal | Memory changes arrive through channels and an event; I register messages, a journal and a schedule | events, ledger, journal, schedule | 16 |
| [2026-11-22-automated-pentest-of-my-agent-s02e02-note-17.md](2026-11-22-automated-pentest-of-my-agent-s02e02-note-17.md) | Penetration test my agent automatically | Find issues such as the agent reading data from sources that do not belong to it | pentest, content safety, guardrails | 17 |
| [2026-11-22-framework-review-beyond-langgraph-s02e02-note-18.md](2026-11-22-framework-review-beyond-langgraph-s02e02-note-18.md) | Is there a better framework than LangGraph | Check modern frameworks for the needed primitives and flexibility | langgraph, frameworks, primitives | 18 |
| [2026-11-22-evict-tool-results-to-memory-references-s02e02-note-19.md](2026-11-22-evict-tool-results-to-memory-references-s02e02-note-19.md) | Evict tool results, keep references | Instead of summarizing at 75%, evict old results to my own Runtime and Redis store and keep references | eviction, references, redis | 19 |
| [2026-11-22-engagement-signals-proactive-agent-s02e02-note-21.md](2026-11-22-engagement-signals-proactive-agent-s02e02-note-21.md) | Steering the agent with activity events | The agent reads events about my activity and adjusts or stops actions | activity events, engagement, proactive agent | 21 |
| [2026-11-22-long-horizon-concurrency-durability-s02e02-note-22.md](2026-11-22-long-horizon-concurrency-durability-s02e02-note-22.md) | Long-horizon runs: concurrency and durability | Parallel updates that may lose data, queues or versioning, pi-durable and pi-until against the industry | parallel updates, versioning, pi-durable | 22 |
| [2026-11-22-wake-and-reflect-on-the-market-s02e02-note-23.md](2026-11-22-wake-and-reflect-on-the-market-s02e02-note-23.md) | Wake and reflection against the market | An agent wakes on its own schedule, logs a journal, writes insights and reflects before the next wake-up | wake, reflection, journal, insights | 23 |
| [2026-11-22-pi-durable-review-s02e02-note-24.md](2026-11-22-pi-durable-review-s02e02-note-24.md) | pi-durable review | Review how pi-durable supports long-running tasks that recover after failures and can pause | pi-durable, recovery, pause | 24 |
| [2026-11-22-always-on-agents-leerob-s02e02-note-25.md](2026-11-22-always-on-agents-leerob-s02e02-note-25.md) | Always-on agents talk to reread | Read again the talk on agents that sleep, wake on an event, load state, work and sleep | always-on, sleep, wake, state | 25 |
| [2026-12-04-extract-maker-million-step-insights-for-my-harness-s02e02-note-26.md](2026-12-04-extract-maker-million-step-insights-for-my-harness-s02e02-note-26.md) | Million-step mechanics for my harness | Measure per-step error on one real task and compare single sample, voting and discard against repair | maker, voting, error rate, harness | 26 |

## S02E03: MCP, resources and skills

Lecture README: [Week 2, Lecture 3](../Week2_Lecture_3_MCP_MCP+Resources_Skills/README.md)

| File | Name | What to review | Keywords | Note |
|---|---|---|---|---|
| [2026-11-23-where-my-tool-guidance-lives-s02e03-note-01.md](2026-11-23-where-my-tool-guidance-lives-s02e03-note-01.md) | Where my tools' guidance lives | Long tool guidance can sit in a description, server instructions, a resource or a tool result; hosts read resources unevenly | tool description, server instructions, resource | 01 |
| [2026-11-25-revisit-mcp-sampling-s02e03-note-01.md](2026-11-25-revisit-mcp-sampling-s02e03-note-01.md) | Revisit MCP sampling | Sampling lets a server get a completion from the host's model; the 2026-07-28 spec deprecates it | sampling, host model, deprecated | 01 |
| [2026-11-23-mcp-resources-plugins-policy-checklist-s02e03-notes-01-02-07.md](2026-11-23-mcp-resources-plugins-policy-checklist-s02e03-notes-01-02-07.md) | Resources, plugins, policy: what is open | Review what is checked and what is still open in notes 01, 02 and 07 | resources, plugins, policy text, open points | 01, 02, 07 |
| [2026-11-23-which-plugin-format-to-target-s02e03-note-02.md](2026-11-23-which-plugin-format-to-target-s02e03-note-02.md) | Which plugin format to target | Each host names the manifest and server file differently; decide which format to ship | plugin format, manifest, skills, hosts | 02 |
| [2026-11-23-lecturer-examples-tool-skill-links-rule-with-reason-s02e03-notes-02-07.md](2026-11-23-lecturer-examples-tool-skill-links-rule-with-reason-s02e03-notes-02-07.md) | Lecturer's tool-skill-links examples | Review two example repos: tool and skill links, and a rule with its reason | tool-skill-links, rule with reason | 02, 07 |
| [2026-11-25-mcp-skills-and-tools-s02e03-note-03.md](2026-11-25-mcp-skills-and-tools-s02e03-note-03.md) | Review MCP skills and tools mapping | Decide how to map skills and tools and whether to pilot the Skills extension | skills extension, mapping, pilot | 03 |
| [2026-11-25-hateoas-in-mcp-tool-results-s02e03-note-05.md](2026-11-25-hateoas-in-mcp-tool-results-s02e03-note-05.md) | HATEOAS in tool results | The Spotify MCP example returns an answer plus how to continue, read as HATEOAS | hateoas, next moves, cursor, spotify | 05 |
| [2026-11-23-policy-text-from-my-own-rules-s02e03-note-07.md](2026-11-23-policy-text-from-my-own-rules-s02e03-note-07.md) | Policy text from my own rules | See whether my agent has rules that could give both the check and the explanation from one source | policy resource, single source, drift | 07 |
| [2026-11-25-mcp-server-instructions-s02e03-note-08.md](2026-11-25-mcp-server-instructions-s02e03-note-08.md) | MCP server instructions | Set the instructions field and check where it arrives, since most harnesses ignore or trim it | instructions, system prompt, harness support | 08 |
| [2026-11-25-review-prompts-and-skills-after-gpt-6-luna-s02e03-note-11.md](2026-11-25-review-prompts-and-skills-after-gpt-6-luna-s02e03-note-11.md) | Review prompts and skills after GPT-6-luna | After the model move, review verbose skills against the three prompt pieces | prompts, skills, gpt-6-luna | 11 |
| [2026-11-25-mcp-events-and-hooks-s02e03-note-13.md](2026-11-25-mcp-events-and-hooks-s02e03-note-13.md) | MCP as an event source, with hooks | The MCP Events extension (draft, SEP-3415) as a source of pushed events and hooks organized around it | mcp events, sep-3415, hooks | 13 |
| [2026-11-23-my-cards-as-mcp-app-for-third-party-clients-s02e03-note-15.md](2026-11-23-my-cards-as-mcp-app-for-third-party-clients-s02e03-note-15.md) | My cards as an MCP App | Consider shipping my UI cards as an MCP App (ui:// resource) for third-party clients | mcp app, ui resource, cards | 15 |
| [2026-11-24-human-confirmation-across-channels-s02e03-note-16.md](2026-11-24-human-confirmation-across-channels-s02e03-note-16.md) | One pending record for confirmations | A server-held pending record that any channel (AG-UI, A2A, MCP hosts) can resolve | pending record, hitl, channels | 16 |
| [2026-11-23-review-sandbox-against-jailbreak-per-tenant-s02e03-note-20.md](2026-11-23-review-sandbox-against-jailbreak-per-tenant-s02e03-note-20.md) | Review sandbox against jailbreak | Review the ten rules and the wall choice so no tenant's data reaches another in code mode | sandbox, jailbreak, per-tenant | 20 |

## S02E04: A2A and multi-agent collaboration

Lecture README: [Week 2, Lecture 4](../Week2_Lecture_4_A2A_Multi+Agent+Collaboration/README.md)

| File | Name | What to review | Keywords | Note |
|---|---|---|---|---|
| [2026-12-01-test-a-cheap-judge-on-seeded-bugs-s02e04-note-02.md](2026-12-01-test-a-cheap-judge-on-seeded-bugs-s02e04-note-02.md) | Test a cheap judge on seeded bugs | Measure catch rate and cost of a cheap other-family judge over a strong writer before I trust it | judge, seeded bugs, catch rate, cost per task | 02 |
| [2026-12-02-json-rpc-or-a2a-for-my-agent-links-s02e04-note-04.md](2026-12-02-json-rpc-or-a2a-for-my-agent-links-s02e04-note-04.md) | Which agent links need A2A | List my agent links and mark each A2A, plain call or MCP, and re-check the spec inconsistencies | json-rpc, a2a, binding, agent card | 04 |
| [2026-12-03-experiment-with-parallel-execution-on-open-problems-s02e04-note-09.md](2026-12-03-experiment-with-parallel-execution-on-open-problems-s02e04-note-09.md) | Experiment with parallel execution | Try swarm, parallel search and recovery on one scorable problem and compare cost, pass rate and gaming | parallel execution, swarm, verifier, recovery, loop | 09 |
| [2026-12-03-when-should-my-a2a-links-work-both-ways-s02e04-note-12.md](2026-12-03-when-should-my-a2a-links-work-both-ways-s02e04-note-12.md) | When a link should work both ways | Find a case where a sub-agent starts its own task, and what it needs | two-way, client, server, peer | 12 |
| [2026-12-03-read-what-my-agent-cards-expose-s02e04-note-13.md](2026-12-03-read-what-my-agent-cards-expose-s02e04-note-13.md) | Read what my cards expose | Fetch my own cards, find who builds them and what the caller uses | agent card, exposure, why and how | 13 |
| [2026-12-03-expose-my-a2a-agent-behind-front-door-s02e04-note-15.md](2026-12-03-expose-my-a2a-agent-behind-front-door-s02e04-note-15.md) | Expose my agent behind Front Door | Revisit the lecture record and check timeouts, push, polling and WebSocket in my setup | front door, polling, push, SSE, websocket | 15 |
| [2026-12-04-name-every-route-to-my-resources-s02e04-note-18.md](2026-12-04-name-every-route-to-my-resources-s02e04-note-18.md) | Name every route to my resources | List every route to one resource, find any that skips the gate and check rights, identity fields and log | access, gate, routes, permissions | 18 |
| [2026-12-04-recheck-evidence-for-an-agent-manager-s02e04-note-19.md](2026-12-04-recheck-evidence-for-an-agent-manager-s02e04-note-19.md) | Recheck the agent manager evidence | Search for tested evidence and for conflicts that rules cannot rank before I change my verdict | manager agent, evidence, arbitration | 19 |
| [2026-12-04-try-a-long-run-with-an-outside-check-s02e04-note-20.md](2026-12-04-try-a-long-run-with-an-outside-check-s02e04-note-20.md) | Try a long run with an outside check | Run one real task with a provable goal and a check the agent cannot edit, and compare with a counter alone | self-healing, long run, verifier, goal | 20 |
| [2026-12-04-map-lanes-and-plan-changes-on-a-real-task-s02e04-note-21.md](2026-12-04-map-lanes-and-plan-changes-on-a-real-task-s02e04-note-21.md) | Map lanes and plan changes | Mark the lanes of one real task, log every plan change and check that rights, approvals and limits stayed fixed | lanes, replanning, approval, quorum | 21 |
| [2026-12-04-hitl-as-dag-on-one-of-my-flows-s02e04-note-22.md](2026-12-04-hitl-as-dag-on-one-of-my-flows-s02e04-note-22.md) | HITL as a DAG on my flow | Redraw one approval flow as a graph, check version binding and the credential, and test branches beside a waiting interrupt | hitl, dag, approval node, interrupt | 22 |

## S02E05: agent reliability

Lecture README: [Week 2, Lecture 5](../Week2_Lecture_5_Agent_Reliability/README.md)

| File | Name | What to review | Keywords | Note |
|---|---|---|---|---|
| [2026-12-06-test-a-topic-gate-on-my-own-messages-s02e05-note-06.md](2026-12-06-test-a-topic-gate-on-my-own-messages-s02e05-note-06.md) | Test a topic gate on my own messages | Label my real messages, run a local classifier, a decision model and my judge, and compare false positives and negatives | topic gate, off-topic, decision model, classifier | 06 |
| [2026-12-06-get-back-to-run-strategy-and-campaigns-s02e05-note-07-08.md](2026-12-06-get-back-to-run-strategy-and-campaigns-s02e05-note-07-08.md) | Get back to run strategy and campaigns | Apply the preflight canary, the k table and the three validation views to one real campaign | campaign, preflight canary, k per case, paired comparison, scenarios | 07, 08 |
| [2026-12-06-get-back-to-flaky-cases-and-step-replay-s02e05-note-09.md](2026-12-06-get-back-to-flaky-cases-and-step-replay-s02e05-note-09.md) | Get back to flaky cases and step replay | Align a failing and a passing trace, test the context at the divergent step, replay with one edit | flaky case, divergent step, replay, seed, fingerprint | 09 |
| [2026-12-07-get-back-to-the-code-mode-sandbox-s02e05-note-12-13.md](2026-12-07-get-back-to-the-code-mode-sandbox-s02e05-note-12-13.md) | Get back to the Code Mode sandbox | Run the canary list from inside the sandbox I will use, decide the placement and whether shell is allowed | code mode, sandbox, egress proxy, canary, ssrf, metadata endpoint | 12, 13 |
| [2026-12-07-get-back-to-replay-as-evidence-s02e05-note-14.md](2026-12-07-get-back-to-replay-as-evidence-s02e05-note-14.md) | Get back to replay as evidence | Run the whole replay experiment on one failing step with a placebo edit and stubbed tools | replay, placebo edit, counterfactual, regression case | 14 |

## S03E01: mechanics behind product engineering

Lecture README: [Week 3, Lecture 1](../Week3_Lecture_1_Product_Engineering/README.md)

| File | Name | What to review | Keywords | Note |
|---|---|---|---|---|
| [2026-12-09-put-the-user-can-question-on-every-ticket-s03e01-note-06.md](2026-12-09-put-the-user-can-question-on-every-ticket-s03e01-note-06.md) | Put the user-can question on every ticket | Add the two outcome lines to five real tickets, set check dates, and see what they showed | outcome, ticket, definition of done, check date | 06 |
| [2026-12-09-read-the-product-engineer-books-s03e01-note-11.md](2026-12-09-read-the-product-engineer-books-s03e01-note-11.md) | Read the product engineer books | Start with Getting Real and make one change after each book | books, Getting Real, Mom Test, Shape Up, Empowered | 11 |

## S03E02: translating intent into agent work

Lecture README: [Week 3, Lecture 2](../Week3_Lecture_2_SDLC_Development_Environment/README.md)

| File | Name | What to review | Keywords | Note |
|---|---|---|---|---|
| [2026-12-13-add-product-context-beyond-the-code-s03e02-note-02.md](2026-12-13-add-product-context-beyond-the-code-s03e02-note-02.md) | Add product context that the code cannot show | Decide where vision, progress and current work live, who keeps them current, and what the agent reads on demand | product context, vision, progress, AGENTS.md, knowledge base | 02 |
| [2026-12-13-review-coderabbit-checks-for-description-evidence-risk-s03e02-note-07.md](2026-12-13-review-coderabbit-checks-for-description-evidence-risk-s03e02-note-07.md) | Review the CodeRabbit checks | Try the warning-mode checks for description, evidence and door label on past PRs, then raise the trusted ones | CodeRabbit, custom check, merge risk, door, evidence | 07 |
| [2026-12-13-try-grill-with-docs-on-a-real-plan-s03e02-note-08.md](2026-12-13-try-grill-with-docs-on-a-real-plan-s03e02-note-08.md) | Try grill-with-docs on a real plan | Read the tweet, install with my yes, run it on one fuzzy plan and decide: adopt, adapt or drop | grill-with-docs, interview, glossary, ADR | 08 |
| [2026-12-13-organize-my-principles-of-work-s03e02-note-09.md](2026-12-13-organize-my-principles-of-work-s03e02-note-09.md) | Organize my principles of work | Pick a short list of names, decide where they live, give each a when-to-open line and an enforcer | principles, pstack, AI Working Guide, steering | 09 |
| [2026-12-13-review-anatomy-skill-copy-s03e02-note-11.md](2026-12-13-review-anatomy-skill-copy-s03e02-note-11.md) | Review the anatomy skill copy | Read the omitted scripts and decide on install | anatomy, skill review, SVG | 11 |
| [2026-12-13-try-show-me-for-design-and-pr-outlines-s03e02-note-12.md](2026-12-13-try-show-me-for-design-and-pr-outlines-s03e02-note-12.md) | Try show-me for design and PR outlines | Read the tweet, try it on a design talk and a PR outline | show-me, visual-pr, Mermaid | 12 |
| [2026-12-13-try-an-interactive-review-page-for-a-change-s03e02-note-13.md](2026-12-13-try-an-interactive-review-page-for-a-change-s03e02-note-13.md) | Try an interactive review page for a change | Test on one small change: cost, PR use, hosting | review page, visual diff, presenting | 13 |
| [2026-12-13-write-a-state-grid-and-try-three-layer-comparison-s03e02-note-14.md](2026-12-13-write-a-state-grid-and-try-three-layer-comparison-s03e02-note-14.md) | Write a state grid and try the three-layer comparison | Try on one real screen, then decide on screenshot baselines and a PR rule | visual comparison, state grid, Playwright | 14 |
| [2026-12-13-add-a-coverage-check-to-my-readmes-s03e02-note-15.md](2026-12-13-add-a-coverage-check-to-my-readmes-s03e02-note-15.md) | Add a coverage check to my READMEs | Compare folder files with README rows, and try three levels on a work codebase | zoom levels, coverage, C4 | 15 |
| [2026-12-13-review-visualization-tools-on-2027-01-13-s03e02-note-16.md](2026-12-13-review-visualization-tools-on-2027-01-13-s03e02-note-16.md) | Review the change-visualization tools on 2027-01-13 | Check the show-me pilot, CodeRabbit Explain availability and repository activity | maturity, pilot, show-me, Playwright | 16 |
| [2026-12-13-choose-my-lenses-and-read-code-graph-tools-s03e02-note-17.md](2026-12-13-choose-my-lenses-and-read-code-graph-tools-s03e02-note-17.md) | Choose my lenses and read the code-graph tools | Decide the graph, the lenses and the coverage script; read tools before any install | knowledge graph, lens, code graph | 17 |
| [2026-12-13-build-my-first-lab-s03e02-note-18.md](2026-12-13-build-my-first-lab-s03e02-note-18.md) | Build my first lab | Pick one hand-judged behaviour, build a small lab, decide what moves into an eval | lab, scenarios, checks, artifacts | 18 |
| [2026-12-13-try-split-and-merge-context-exploration-s03e02-note-19.md](2026-12-13-try-split-and-merge-context-exploration-s03e02-note-19.md) | Try split-and-merge context exploration | Run the six-step exploration on one question and compare with one prompt | tree of thoughts, subagents, merge | 19 |
| [2026-12-13-prototype-a-tree-controller-in-langgraph-s03e02-note-20.md](2026-12-13-prototype-a-tree-controller-in-langgraph-s03e02-note-20.md) | Prototype a tree controller in LangGraph, and test arena and swarm | Compare one attempt, arena, swarm partition, swarm race and my controller on one design choice and one coverage question | LangGraph, tree of thoughts, controller | 20 |
| [2026-12-13-trial-cloud-browser-and-cloud-computer-against-playwright-s03e02-note-21.md](2026-12-13-trial-cloud-browser-and-cloud-computer-against-playwright-s03e02-note-21.md) | Trial a cloud browser and a cloud computer against Playwright | Run one trusted spec locally, on Browserbase and on Agent Computer, and compare | Playwright, Browserbase, Agent Computer | 21 |
| [2026-12-13-shared-method-for-experiments-on-notes-19-21-s03e02.md](2026-12-13-shared-method-for-experiments-on-notes-19-21-s03e02.md) | Shared method for experiments on reasoning patterns and verification | The method the three experiments share: scoring, cost, controls and a stop rule | experiments, tree of thoughts, verification | 19, 20, 21 |

## S03E03: AI-native product development

Lecture README: [Week 3, Lecture 3](../Week3_Lecture_3_AI_Native_Product_development/README.md)

| File | Name | What to review | Keywords | Note |
|---|---|---|---|---|
| [2026-12-19-try-the-verification-skills-on-a-real-app-s03e03-note-04.md](2026-12-19-try-the-verification-skills-on-a-real-app-s03e03-note-04.md) | Try the verification skills on a real app, with a deliberate-break check | Re-check issues 1271 and 1245, run create-verification-skill on one app with a deliberate-break check, compare with a hand-written Playwright spec | verification skill, feature map, doctor, Playwright | 04 |

## S03E04: verify product outcomes

Lecture README: [Week 3, Lecture 4](../Week3_Lecture_4_Verify_Outcome/README.md)

| File | Name | What to review | Keywords | Note |
|---|---|---|---|---|
| [2026-12-20-adjust-my-project-process-to-evidence-by-risk-s03e04-note-01.md](2026-12-20-adjust-my-project-process-to-evidence-by-risk-s03e04-note-01.md) | Adjust my real project's process to evidence by risk | Map R1 to R4 to the three levels, add evidence per level and the door to the ticket, add the acceptance table to the PR, keep evidence out of the agent's hands, and a small test where an agent drafts the guide's evidence chapter and the change steps from my last PRs | evidence, risk level, door, Gherkin, acceptance table | 01 |
| [2026-12-20-use-system-diff-on-my-repos-s03e04-note-04.md](2026-12-20-use-system-diff-on-my-repos-s03e04-note-04.md) | Use the system-diff skill on my repos | Check upstream for a newer version, run it on this repo's lecture branch, then on three work PRs of different levels and compare with the raw diff | system diff, skill, PR review, level | 04 |
| [2026-12-20-adjust-my-r1-r4-matrix-s03e04-note-03.md](2026-12-20-adjust-my-r1-r4-matrix-s03e04-note-03.md) | Adjust my R1 to R4 matrix | R3 for multi-service changes confirmed by an engineer, R4 for one-way changes (migration, onboarding, offboarding) that a feature flag cannot cover, and the five questions to settle first | R1 to R4, one-way door, contract, feature flag | 03 |
| [2026-12-20-write-a-polyglot-quality-gate-script-s03e04-note-05.md](2026-12-20-write-a-polyglot-quality-gate-script-s03e04-note-05.md) | Write a quality gate script for Python, C# and TypeScript | Pin the packages per language, write one script that runs the base gate side by side with one verdict, add the R-level extras, and prove each check fails on a deliberately broken example | quality gate, ruff, mypy, dotnet format, pip-audit, final check | 05 |

## S03E05: products that learn after release

Lecture README: [Week 3, Lecture 5](../Week3_Lecture_5_Product_That_Learns_After_Release/README.md)

| File | Name | What to review | Keywords | Note |
|---|---|---|---|---|
| [2026-12-27-compact-my-memory-file-in-the-work-repo-s03e05-note-02.md](2026-12-27-compact-my-memory-file-in-the-work-repo-s03e05-note-02.md) | Compact the memory and changelog file in my work repository | Move history to an archive, keep state and open gaps, add a compaction rule and test it on one real task | memory file, changelog, compaction, archive, context size | [02 Weekly night run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md) |
| [2026-12-27-make-my-repos-self-driven-resolve-friction-s03e05-note-01.md](2026-12-27-make-my-repos-self-driven-resolve-friction-s03e05-note-01.md) | Make my repositories self-driven by resolving friction | The parts a repo must hold, three loops, first steps per repository, a test on three real blockers | self-driven repo, friction, loops, AGENTS.md map, owner | [01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) |
| [2026-12-27-weekly-compaction-and-review-run-s03e05-note-02.md](2026-12-27-weekly-compaction-and-review-run-s03e05-note-02.md) | Run a weekly compaction and review pass | One scheduled run over problems, knowledge, tests and the codebase, its rules and a report-only first test | weekly run, compaction, dead code, mutation check, report | [02 Weekly night run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md) |
| [2026-12-27-triage-signals-with-an-agent-and-resist-injection-s03e05-note-03.md](2026-12-27-triage-signals-with-an-agent-and-resist-injection-s03e05-note-03.md) | Triage bugs and feedback with an agent and resist injection | A read-only triage run, a digest with confirmed, unconfirmed and suspicious buckets, corroboration against false signals, a test with two planted signals | triage, prompt injection, lethal trifecta, corroboration, digest | [03 Signals](../Week3_Lecture_5_Product_That_Learns_After_Release/03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md) |
| [2026-12-27-langgraph-hooks-reuse-one-memory-node-safely-s03e05-note-04.md](2026-12-27-langgraph-hooks-reuse-one-memory-node-safely-s03e05-note-04.md) | Reuse one memory node from several places in a LangGraph agent | Three meanings of hook, one writer with a deterministic key, replay safety, hook order, store versus checkpointer, a retry test | LangGraph, middleware, hooks, idempotency, Redis, memory | [W2 L5 05 Guardrails](../Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) |
| [2026-12-27-audit-my-signals-evals-cost-logs-and-feedback-s03e05-note-03.md](2026-12-27-audit-my-signals-evals-cost-logs-and-feedback-s03e05-note-03.md) | Audit my signals: CI evals, cost reports, logs, transcripts and feedback | A table of what I have and check, a first-steps list, a test on ten known failures | signals, evals, traces, transcripts, cost report | [03 Signals](../Week3_Lecture_5_Product_That_Learns_After_Release/03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md) |
| [2026-12-27-review-the-signals-notes-and-plan-implementation-s03e05-note-04.md](2026-12-27-review-the-signals-notes-and-plan-implementation-s03e05-note-04.md) | Review the signals notes and plan how to implement them | One list of the signals notes and reminders with a check for each, a seven-stage build order with pass conditions, the decisions to make first | signals, review, implementation plan, build order | [03 Signals](../Week3_Lecture_5_Product_That_Learns_After_Release/03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md), [04 Signal to reply](../Week3_Lecture_5_Product_That_Learns_After_Release/04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md) |
| [2026-12-27-add-a-simplicity-check-to-my-agent-workflow-s03e05-note-06.md](2026-12-27-add-a-simplicity-check-to-my-agent-workflow-s03e05-note-06.md) | Add a simplicity check to my agent workflow | Measure the bloat in my last ten agent changes, try the minimal-change line, a scope challenge, a tripwire and decision records | over-engineering, simplicity, tripwire, scope | [06 Agents over-build](../Week3_Lecture_5_Product_That_Learns_After_Release/06_Agents_Over_Build_So_I_Give_Context_First_And_Check_Size_Against_The_Ask.md) |

## S04E01: software factory

Lecture README: [Week 4, Lecture 1](../Week4_Lecture_1_Software_Factory/README.md)

| File | Name | What to review | Keywords | Note |
|---|---|---|---|---|
| [2027-01-02-try-my-isolation-options-and-try-to-beat-them-s04e01-note-04.md](2027-01-02-try-my-isolation-options-and-try-to-beat-them-s04e01-note-04.md) | Try to beat my own isolation | Test what my walls stop and pick a rung per kind of work | isolation, sandbox, orchestrator, worktree | [04](../Week4_Lecture_1_Software_Factory/04_Isolation_Options_The_Wall_And_What_I_Let_Through_It.md) |
| [2027-01-02-build-an-evidence-skill-for-pr-and-jira-s04e01-note-05.md](2027-01-02-build-an-evidence-skill-for-pr-and-jira-s04e01-note-05.md) | Build an evidence skill for PR and Jira | Run the capture commands on one flow and attach the result | evidence, video, Playwright, Jira, gh | [05](../Week4_Lecture_1_Software_Factory/05_Proof_On_The_PR_And_Ticket_Screenshots_Video_Trace.md) |
| [2027-01-02-run-my-first-herdr-lab-session-s04e01-note-06.md](2027-01-02-run-my-first-herdr-lab-session-s04e01-note-06.md) | Run my first Herdr lab session | Follow the first session, count passes and cost | Herdr, lab, Critic, first run | [06](../Week4_Lecture_1_Software_Factory/06_Herdr_Arranges_Agents_And_The_Lab_Proves_Them.md) |
