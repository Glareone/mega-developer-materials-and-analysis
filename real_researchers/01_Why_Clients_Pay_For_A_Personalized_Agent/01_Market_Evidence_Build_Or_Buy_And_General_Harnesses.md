# 01. Market evidence: buyers buy more than they build, a connector is cheap, and general harnesses are becoming a channel

> Enterprises now buy most AI solutions. An MCP server is easy to start and hard to run safely. General harnesses bundle connectors, skills and sub-agents, so they compete on the agent and open a channel for tools. Outcome pricing is spreading but is still measured badly.

Related: [Summary](README.md) · [02 Four proposals](02_Four_Proposals_To_Make_The_Agent_Worth_Paying_For.md) · [W2 L3 09 MCP tools loading and code mode](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/09_MCP_Tools_Loading_And_Code_Mode_With_Many_Servers.md) · [Lecture 4: 17 Cost per task](../../Lecture_4_Harness/17_Cost_Per_Task.md)

Source: the pages linked in the fact-check, read 2026-12-19. Gartner's page and the MIT NANDA report were behind bot checks and I did not read them. I ran nothing.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Connector | An MCP server that wraps one API | Integration | A designed tool set |
| Harness | The program around the model: loop, tools, permissions | Agent runtime | The model |
| Outcome pricing | The client pays per agreed result, such as a resolved case | Pay per resolution | A per-seat price |
| Governance | Per-user authorization, audit, approval and limits on tools | Control plane | Prompt rules |

## 1. The problem

My agent stack is a frontend over AG-UI, one agent, MCP tools and A2A specialists. A client asks why not a free connector plus a general harness. I need evidence for where that argument holds and where it breaks.

Where I stand today, as the client sees it. **Important:** the red paths reach the same systems for less. **Not important:** the exact boxes of my stack.

![Today the client reaches the same systems through a free connector or a general harness, and my stack looks like a detour](img/01-current-situation.svg)

## 2. Build or buy

| Evidence | What it says |
|---|---|
| [Menlo Ventures 2025](https://menlovc.com/perspective/2025-the-state-of-generative-ai-in-the-enterprise/) | 76% of AI use cases are purchased, up from 53% in 2024. Ready-made solutions reach production faster. AI deals reach production at 47% against 25% for traditional software |
| Gartner, June 2025 | Over 40% of agentic AI projects will be canceled by the end of 2027, for cost, unclear value or inadequate risk controls. Only about 130 vendors are real, the rest are "agent washing" (page not read, from search results) |

Menlo is a venture firm surveying about 500 US decision makers, and it sells nothing here, but it is not neutral. Reading for me: buyers pay for speed to production and for risk controls, and they distrust thin products.

## 3. A connector is cheap, a production tool set is not

| Evidence | What it says |
|---|---|
| [MCP security best practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) | Lists attacks a server author must handle: confused deputy, token passthrough, SSRF, session hijacking, local server compromise |
| [MCP authorization spec, draft](https://modelcontextprotocol.io/specification/draft/basic/authorization) | A server using HTTP builds on OAuth 2.1 and several RFCs, so authorization is real work |
| [Anthropic, writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) | Choose which tools to build, namespace them, return meaningful context, save tokens, and measure with evaluations |
| [W2 L3 09](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/09_MCP_Tools_Loading_And_Code_Mode_With_Many_Servers.md) | An enabled-only tool list stops scaling at around 30 to 50 tools |

Reading: for one simple read-only API a client can build the connector. The cost shows up in authorization, tool design, evaluation and upkeep.

## 4. General harnesses are competitors and a channel

| Evidence | What it says |
|---|---|
| [Claude Cowork](https://claude.com/product/cowork) | A general agent for knowledge work. Plugins bundle skills, tools and sub-agents. Connectors reach the tools a team already uses. Enterprise admins manage it in organization settings |
| [Claude Code best practices](https://code.claude.com/docs/en/best-practices) | A harness gives pass-or-fail checks to the agent, and works without your attention once they exist |

Reading: a client can assemble a specialist inside a general harness from plugins and MCP servers. My exposed MCP is then a product inside their harness, not a rival to it. Whether Claude Code or Codex is faster or cheaper for a given business task is unmeasured here. I would measure cost per solved task ([Lecture 4: 17](../../Lecture_4_Harness/17_Cost_Per_Task.md)).

## 5. Pricing

| Evidence | What it says |
|---|---|
| [Intercom pricing](https://www.intercom.com/pricing) | Its AI agent costs 0.99 dollars per outcome, next to per-seat helpdesk prices |
| Trade press (Futurum, TechTarget) | Salesforce prices a help agent at 2 dollars per resolution. Outcome pricing is a minority and counting outcomes is disputed. Verify before presenting |

Only the Intercom price is verified.

## 6. Where my reading changes

- If the client's value is one API call, they will build it. I should not target that case.
- If the cost of a mistake is high, the work spans many systems, or non-technical users need it, the case for buying holds.
- A harness comparison is a measurement I can run, not an argument.

## Cautions

- Menlo's survey is US enterprises. The two market sources (Menlo, Gartner) are early-stage and from firms with a stake in AI.
- I found no study that compares custom MCP servers with a governed layer in cost or incidents.
- Vendor blogs on gateways sell gateways.

## Summary

Buyers buy, a thin connector is not worth money, and general harnesses are both a rival for the agent and a channel for my tools. I should sell what a wrapper and a harness lack, and measure it.

## Open questions

- What is my cost per solved task against Claude Code on the same client workflow?
- Which governance feature do clients ask for first?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | 76% of AI use cases are purchased, 47% of AI deals reach production against 25% for SaaS | **Agrees** (survey of about 500 US decision makers) | [Menlo](https://menlovc.com/perspective/2025-the-state-of-generative-ai-in-the-enterprise/) | 2026-12-19 |
| 2 | Over 40% of agentic projects are canceled by end of 2027, and only about 130 vendors are real | **Unverified.** Search results only, the page is behind a bot check. Verify before presenting | [Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) | 2026-12-19 |
| 3 | Vendor-bought AI succeeds about 67% against 33% for internal builds | **Unverified.** Not found in any source I could read. Do not use | MIT NANDA report, not read | 2026-12-19 |
| 4 | MCP servers must handle confused deputy, token passthrough, SSRF and session hijacking | **Agrees** | MCP security best practices | 2026-12-19 |
| 5 | Good tools need selection, namespacing, meaningful context, token efficiency and evaluation | **Agrees** | Anthropic | 2026-12-19 |
| 6 | Cowork plugins bundle skills, tools and sub-agents | **Agrees** | Claude Cowork page | 2026-12-19 |
| 7 | Fin costs 0.99 dollars per outcome | **Agrees** | Intercom pricing | 2026-12-19 |
| 8 | Salesforce 2 dollars per resolution, and outcome pricing is a minority | **Unverified.** Trade press. Verify before presenting | Futurum, TechTarget | 2026-12-19 |
| 9 | Claude Code or Codex beat a custom agent on cost or productivity | **Unverified.** A test I would run, not a source | none | 2026-12-19 |
| 10 | An enabled-only tool list stops scaling at around 30 to 50 tools | **Lecture-specific (opinion)**, as recorded in my note | [W2 L3 09](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/09_MCP_Tools_Loading_And_Code_Mode_With_Many_Servers.md) | 2026-12-19 |

## Sources

- My own reasoning, not a sourced claim: Section 6.

- [Menlo](https://menlovc.com/perspective/2025-the-state-of-generative-ai-in-the-enterprise/), [Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027), [MCP security](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices), [MCP authorization](https://modelcontextprotocol.io/specification/draft/basic/authorization), [Anthropic tools](https://www.anthropic.com/engineering/writing-tools-for-agents), [Cowork](https://claude.com/product/cowork), [Intercom](https://www.intercom.com/pricing)
