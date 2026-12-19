# 01. Why would a client pay for my agent, and how do I make it worth paying for?

> A client is unlikely to pay for a connector or a harness alone, because both are cheap or free. Four offers to test: governed tools, proof of results, a place inside their own product, and checks that grow from their own failures. The general agent stays general in its interface and specific in what it can prove.

Related: [Real researchers](../README.md) · [W3L3 08 Product engineer position within the organization](../../Week3_Lecture_3_AI_Native_Product_development/08_Product_Engineer_Position_Within_Organization.md) · [W2 L3 16 Human confirmation across AG-UI, A2A and MCP](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/16_Human_Confirmation_Across_AG-UI_A2A_And_MCP_Channels.md) · [Research 01 Market evidence](01_Market_Evidence_Build_Or_Buy_And_General_Harnesses.md) · [Research 02 Four proposals to make the agent worth paying for](02_Four_Proposals_To_Make_The_Agent_Worth_Paying_For.md)

## The product I assume

```mermaid
flowchart LR
    FE["Frontend"] -->|"AG-UI, exposed"| A["One general-purpose agent"]
    A -->|"A2A, internal"| S["Specialist agents"]
    A -->|"MCP tools only, exposed"| T["Tools and API integrations"]
    S --> T
    X["Client's own harness:<br/>Claude Code, Codex, Cowork"] -->|"MCP"| T
    style A fill:#2a7,stroke:#2a7,color:#fff
    style X fill:#d44,stroke:#d44,color:#fff
```

## The picture

![Today the client reaches the same systems through a free connector or a general harness, and my stack looks like a detour](img/01-current-situation.svg)

![Four proposals mapped onto my stack: governed tools, outcome with proof, embedded in the product, failures turned into checks](img/02-improved-position.svg)

![My agent receives read-only signals from the client's application and acts through governed calls](img/04-product-events-and-signals.svg)

![One measured comparison on three workflows, with a decision rule](img/03-how-to-confirm.svg)

## The two questions

| Question | Short answer |
|---|---|
| Why pay when they can build their own MCP for simple cases? | They will not, and for a thin API wrapper they should not. The value is in what a wrapper lacks: tool design, per-user authorization, audit, evaluation and upkeep |
| Why pay when Claude Code, Codex and Cowork are possibly better and cheaper harnesses? | Not for the harness. They are also a distribution channel: my exposed MCP can plug into them. The agent earns money where a harness has no accountability: results, the client's own product, and checks that grow from the client's own failures |

## Files

| File | What it holds |
|---|---|
| [01 Market evidence](01_Market_Evidence_Build_Or_Buy_And_General_Harnesses.md) | What the sources show on build against buy, MCP in production, general harnesses and pricing, with verdicts |
| [02 Four proposals](02_Four_Proposals_To_Make_The_Agent_Worth_Paying_For.md) | Four ways to make the agent valuable, each with a diagram, a test and the risk |
