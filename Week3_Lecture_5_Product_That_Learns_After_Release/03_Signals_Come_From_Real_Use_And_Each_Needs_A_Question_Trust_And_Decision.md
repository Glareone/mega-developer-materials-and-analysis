# 3. CI evals show what I predicted, so I add signals from real use, and each signal needs a question, a trust level and a decision

> A released feature leaves traces in logs, webhooks, scheduled scans, sales transcripts and support channels. Evals in CI and cost reports cover what I expected. Real-use signals show what I did not, and I only keep a source when I can say which decision it changes.

Related: [01 Friction loop](01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [02 Weekly night run](02_Weekly_Night_Run_Proposes_What_To_Delete.md) · [04 Signal to reply](04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md) · [W2 L5 01 G-Eval and metrics](../Week2_Lecture_5_Agent_Reliability/01_GEval_Scores_Rubrics_Code_Checks_Come_First.md) · [W2 L5 04 Local eval stack](../Week2_Lecture_5_Agent_Reliability/04_Local_Eval_Stack_With_Only_The_Judge_Endpoint_Exposed.md) · [Reminder: audit my signals](../notes_for_later_use/2026-12-27-audit-my-signals-evals-cost-logs-and-feedback-s03e05-note-03.md) · [Reminder: triage and injection](../notes_for_later_use/2026-12-27-triage-signals-with-an-agent-and-resist-injection-s03e05-note-03.md) · [09 Where the lesson goes](09_Every_Activity_Ends_With_Where_Did_The_Lesson_Go.md)

Source: the S03E05 lesson, section "Signals", and its figure (the slide below). Anthropic's evals post, its multi-agent research post and the OpenTelemetry GenAI conventions read in full 2026-12-27. Vendor observability pages and the deep research benchmarks from search summaries.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Signal | Any observation of a released feature that can change a product decision | Feedback, telemetry | A metric alone |
| Trace | The recorded steps of one agent run: model calls, tool calls, results | Span tree (OpenTelemetry) | A log line |
| Offline eval | A scored test run on fixed cases, in development or CI | Automated eval | Scoring live traffic |
| Online eval | A score applied to live traffic, usually with no ground truth | Production eval | A user rating |
| Trust level | How far I believe the sender of a signal and the words inside it | Source reliability | Access rights |

## 1. The problem

I run evals in CI and I keep two reports, how well the agent works and what its calls cost. That covers what I thought to test. I want to know what else tells me how the product behaves after release, and how to pick sources that help instead of piling up.

## 2. The lesson's two pictures

![The released feature leaves traces. They flow into signal sources: system logs, webhooks (events from other services), heartbeats (scheduled scans), transcripts (sales meetings) and support channels (user feedback). Signals go to the teams: engineering, product, marketing and sales. A red line returns feature requests from the teams to the released feature.](img/signals.png)

**Important**
- Signals reach more than engineering. Every team can turn them into feature requests.
- The loop closes in red: the signal ends as a request on the feature, not as a dashboard.
- Logs are one of five boxes, and user feedback is another.

The second slide shows who holds which signal.

![Teams: management gives vision and priorities and needs results and trends. The product manager gives direction and user feedback and needs detailed user activity. Marketing gives social media feedback and needs upcoming features. Sales gives requests and reasons not to buy and needs product facts and numbers. Arrows between them carry vision and priorities, results and trends, what is coming and why, and customer words and lost deals. A red arrow, evidence, context and needs, goes to engineering plus agents. They produce product improvements for customers and internal tools for teams. A dashed line, back into use, returns both to the teams.](img/signals-2.png)

**Important**
- Every team gives something and needs something, so a signal I do not collect may sit with product, marketing, sales or management.
- Management gives vision and priorities and needs results and trends. That is the filter for which signal I act on.
- Evidence, context and needs flow in red to engineering and agents. They produce improvements for customers and internal tools for teams.
- The dashed line closes the loop: what ships goes back to the teams as a new signal.

**Not important**
- The order of the sources and teams, and which team sits on which side.

## 3. My sources and what each answers

| Source | Question it answers | Trust | Decision it changes | In my setup |
|---|---|---|---|---|
| CI evals | Did the behavior I specified break? | High, my own cases | Merge or not | Have it |
| Cost report | What does a run cost, and where does it jump? | High, measured | Model choice, caching, limits | Have it |
| Logs and traces of real runs | What did the agent do, where did it fail or loop? | High for what happened, none for why | Which failure becomes an eval or a fix | To check |
| Webhooks | Did an outside service change or fail? | Medium, depends on the sender | Retry, alert, an issue | To check |
| Heartbeats | Is the feature still doing what its agreement says? | High, my own scan | Fix, change the agreement, switch off | To check |
| Support and user feedback | What hurts, in the user's words? | Low to medium, text from outside | A friction entry, see [01](01_Friction_Loop_Turns_Blockers_Into_Fixes.md) | To check |
| Sales transcripts | What stops people from buying? | Medium, second-hand | A feature request | To check |
| Management context | What must the product achieve, and are results moving? | High, internal | Which signal I act on first | To check |

## 4. Why one source is not enough

Anthropic lists six methods and says the most effective teams combine them. The table keeps the four I rely on. The other two are manual transcript review and systematic human studies.

| Method | Strength | Weakness (its words) | When |
|---|---|---|---|
| Automated evals | Fast, repeatable, no user impact | Can "create false confidence" if they do not match real usage | Pre-launch and CI |
| Production monitoring | Shows real behavior | Reactive | After launch |
| A/B testing | Measures real outcomes | Slow, "only tests changes you deploy" | With enough traffic |
| User feedback | Direct | "Sparse and self-selected" | Ongoing |

Two more points from the same post. "An eval at 100% tracks regressions but provides no signal for improvement." And a grader cannot be trusted until I read the transcripts and grades from many trials. Manual transcript review builds intuition for failure modes, but it takes time and does not scale. So logs and user feedback are peers, and neither is enough alone.

## 5. Traces need a convention, and content is opt-in

```mermaid
flowchart LR
    R["Real run"] --> T["Trace:<br/>agent, model call, tool call"]
    T --> M["Metrics: tokens,<br/>duration"]
    T --> C{"Capture content?"}
    C -->|"default: no"| X["Structure only"]
    C -->|"explicit opt-in"| Y["Prompts and answers,<br/>ideally in external storage"]
    M --> D["Reports and alerts"]
    X --> D
    Y --> D
    style C fill:#d44,stroke:#d44,color:#fff
```

The OpenTelemetry GenAI conventions define spans for an agent invocation (`gen_ai.invoke_agent.internal`), a model call (`gen_ai.client.inference`) and a tool call (`gen_ai.execute_tool`). They define token counters such as `gen_ai.client.inference.usage.input_tokens` and durations such as `gen_ai.invoke_agent.duration`. All of it has the status Development, so names can change. Prompts, completions, tool definitions and memory records are captured only with an explicit opt-in, and the default is no content, because they are "considered sensitive and are often large". That matters for the cost report and for the trace reading I plan: I decide what I store before I need it.

## 6. Research finds the sources, and a subagent or a separate agent can run it

Sources differ per product, so I identify them with two inputs. The team tells me which tools it uses, what is missing and what it wants to be told about. Agents match the team's workflows to what the tools offer, suggest other services and the way to connect them. The lesson names the Deep Research modes of ChatGPT, Gemini and Grok, or a coding agent that manages the research with subagents.

My version is a signal scout, a separate agent or a skill. Its input is the team's notes, the tool list and the feature agreements. Its output is one table of candidate sources: the question, the trust level, the decision, how to connect it and a link to the evidence. It changes nothing. It runs when I set up a feature and when the product or the team changes, not every week.

| What Anthropic recommends for research agents | Use in the scout |
|---|---|
| A lead agent plans and parallel subagents search, then the lead synthesizes | One subagent per source family: logs and traces, support, sales, scans |
| Each subagent gets an objective, an output format, the tools and sources to use, and clear task boundaries. Vague tasks make them duplicate work | The table columns are the output format |
| Scale effort to the task: simple fact-finding needs one agent with 3 to 10 tool calls | I do not start a swarm to list five tools |
| Multi-agent runs use about 15 times the tokens of a chat, and suit high-value, breadth-first work | The set-up run is worth it, a weekly one is not |
| Human testing caught what the judge missed: early agents chose SEO content farms over authoritative sources | I give the scout a list of trusted sources first |

Researchers warn about the output. ReportBench found statement hallucination (a claim that departs from its source) and citation hallucination (a reference that is invented). DeepTRACE reports citation accuracy of about 40% to 79% in deep research modes on one benchmark. So I open every link, and I check any claim about a vendor integration in the vendor's docs. I also abstract business detail before a prompt goes to an outside tool.

## 7. How I choose a signal

1. It answers one question I can write down.
2. I know its trust level, and untrusted text never goes to an agent with write or send rights (see the triage reminder).
3. A person or agent owns reading it, and I know the decision it changes. A source that fails this point is noise, and I drop it, as in the [weekly compaction reminder](../notes_for_later_use/2026-12-27-weekly-compaction-and-review-run-s03e05-note-02.md).
4. It is compared with the agreement for the feature, so that "18% came back" means something (the lesson's feature track).
5. I know what it stores and for how long.

## Cautions

- **Each source is partial.** Logs are reactive and do not say why, feedback is a thin sample, and a passing eval measures only my cases.
- **Capturing content is a privacy decision.** I set it before I turn tracing on.
- **Vendor guides sell their tools, and a research agent can invent a source.** I open every link behind a claim.

## Summary

CI evals and the two reports are the base. A scout agent proposes more sources and I check them. Each source gets a question, a trust level and a decision.

## Open questions

- Do I keep full traces with content, or structure only plus a sample?
- Which implicit signal is cheap and useful: retries, abandoned runs, edited answers?
- Who reads the sales and support sources, a person or an agent?
- Is the scout a skill I call, or a standing agent with its own schedule?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Signals come from logs, webhooks, heartbeats, transcripts and support channels, and reach all teams | **Agrees** with the lesson's two figures | S03E05 lesson | 2026-12-27 |
| 2 | Six methods (automated evals, production monitoring, A/B tests, user feedback, manual transcript review, human studies) complement each other | **Agrees**, published 2026-01-09 | [Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | 2026-12-27 |
| 3 | An eval at 100% gives no signal for improvement | **Agrees** | same | 2026-12-27 |
| 4 | Logs and user feedback are equally important | **Agrees in part**: both are listed as partial, neither is enough alone | same | 2026-12-27 |
| 5 | GenAI conventions are in Development status and moved to their own repository | **Agrees** | [semantic-conventions-genai](https://github.com/open-telemetry/semantic-conventions-genai) | 2026-12-27 |
| 6 | Content capture is opt-in, default no content | **Agrees** | same | 2026-12-27 |
| 7 | Online evals score live traffic without ground truth, and failing traces feed offline datasets | **Unverified**: vendor pages from a search summary. Verify before presenting | [LangChain](https://www.langchain.com/resources/llm-monitoring-observability) | 2026-12-27 |
| 8 | Implicit signals such as retries or abandonment are useful | **Unverified**: I found little on them | | 2026-12-27 |
| 9 | A lead agent with parallel subagents suits breadth-first research, at about 15 times the tokens of a chat. Human testing caught early agents choosing SEO content farms, and simple fact-finding needs one agent with 3 to 10 tool calls | **Agrees** with Anthropic's own account, published 2025-06-13. Its 90.2% gain is from its internal eval | [Anthropic multi-agent research](https://www.anthropic.com/engineering/multi-agent-research-system) | 2026-12-27 |
| 10 | Deep research outputs contain invented statements and citations, and citation accuracy is about 40% to 79% | **Unverified**: search summaries of two benchmarks. Verify before presenting | [ReportBench](https://arxiv.org/pdf/2508.15804), [DeepTRACE](https://arxiv.org/pdf/2509.04499) | 2026-12-27 |
| 11 | ChatGPT, Gemini and Grok Deep Research modes suit finding signal sources | **Lecture-specific**: I did not check these products | S03E05 lesson | 2026-12-27 |

## Sources

- S03E05 lesson, "Signals". [Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents).
- [OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai), [LangChain observability guide](https://www.langchain.com/resources/llm-monitoring-observability).
- [Anthropic: How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system).
- Sections 3, 6 and 7 are my own reasoning.
