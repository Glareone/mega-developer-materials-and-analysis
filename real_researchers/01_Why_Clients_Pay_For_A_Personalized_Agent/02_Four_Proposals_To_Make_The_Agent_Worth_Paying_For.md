# 02. Four proposals to make the agent worth paying for: sell governed tools to any harness, own outcomes, live inside the client's product, and turn each client's failures into checks

> Each proposal answers a client objection with something a free connector or a general harness does not give: governance, proof of results, a place in the client's own product, and checks that grow from the client's own failures. They fit the stack I have: AG-UI in front, one agent, A2A specialists, MCP tools. D is not sold alone: it supports B.

Related: [Summary](README.md) · [01 Market evidence](01_Market_Evidence_Build_Or_Buy_And_General_Harnesses.md) · [W3L3 04 Verification skills](../../Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [W3L3 08 Product engineer position](../../Week3_Lecture_3_AI_Native_Product_development/08_Product_Engineer_Position_Within_Organization.md) · [W2 L3 16 Human confirmation](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/16_Human_Confirmation_Across_AG-UI_A2A_And_MCP_Channels.md) · [W2 L5 17 What an eval is](../../Week2_Lecture_5_Agent_Reliability/17_An_Eval_Is_Target_Dataset_Cases_Scorer_And_Result_And_A_Good_One_Measures_A_Whole_Category_So_A_Score_Predicts_Cases_I_Have_Not_Written.md) · [W3L3 10 Feedback structures](../../Week3_Lecture_3_AI_Native_Product_development/10_Feedback_Structures_For_Agents.md) · [Cost per task — price per token is the wrong number](../../Lecture_4_Harness/17_Cost_Per_Task.md)

Source: the evidence in [note 01](01_Market_Evidence_Build_Or_Buy_And_General_Harnesses.md), the AG-UI README, the S03E03 lesson (feedback section and its figure), and my notes linked above, read 2026-12-19. The proposals are my design. I built and ran nothing.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Governed tool layer | MCP tools with per-user authorization, audit, approval and limits | MCP gateway | A plain connector |
| Outcome | A result the client defines and I can prove, such as a case closed | Resolution | An answer |
| Golden set | Real client cases with known good results, used for evaluation | Eval dataset | Training data |
| Embedded agent | The agent shown inside the client's own application | In-product copilot | A separate chat window |
| Failure loop | Runs produce evidence, failures become tools, skills, documents or tests | Harness improvement | Memory of one chat or a glossary |

![Four proposals mapped onto my stack](img/02-improved-position.svg)

**Important:** each proposal answers one objection. **Not important:** the box layout. How I confirm them:

![One measured comparison on three workflows, with a decision rule](img/03-how-to-confirm.svg)

## 1. Which objection each proposal answers

| Client objection | Proposal |
|---|---|
| "I can build the MCP myself" | A: governed tools, upkeep and evaluation |
| "Claude Code is a better harness" | A: plug my tools into it. B: own the outcome it will not own |
| "A general agent is generic" | Knowledge alone does not answer this: a general harness can load terms and past decisions too (D is a supporting loop, see section 5) |
| "My users do not use a terminal" | C: inside my product |

## 2. A. Sell the governed tool layer to any harness

```mermaid
flowchart LR
    H1["Client's Claude Code, Codex or Cowork"] -->|"MCP, exposed"| G["Governed tool layer"]
    H2["My agent"] --> G
    G --> P["Per-user authorization, audit, approval, limits"]
    G --> Q["Business-level tools and shaped results"]
    Q --> API["Client's systems and APIs"]
    G --> E["Evals and upkeep when APIs change"]
    style G fill:#2a7,stroke:#2a7,color:#fff
```

- **What is sold:** tools named for business actions, not API routes, with results that guide the next call ([W2 L3 05](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/05_HATEOAS_In_MCP_Tool_Results_Spotify_Example.md)), code checks at the boundary ([W2 L5 10](../../Week2_Lecture_5_Agent_Reliability/10_Every_Tool_Call_Passes_Four_Code_Checks_Shape_Value_State_And_Approval_Because_A_Model_Schema_Does_Not_Enforce_Ranges.md)), and a test suite that runs when an API changes.
- **Test:** the same client workflow through a raw API connector and through my layer. Count wrong calls, blocked unsafe calls and cost per solved task ([Lecture 4: 17](../../Lecture_4_Harness/17_Cost_Per_Task.md)).
- **Risk:** I give the tool layer to a free harness. Skills and knowledge stay inside my agent because I expose tools only. Knowledge is not what I sell, see D.

## 3. B. Own an outcome, with proof

```mermaid
sequenceDiagram
    participant U as Client user
    participant A as General agent
    participant S as Specialist via A2A
    participant T as MCP tools
    participant V as Outcome check
    U->>A: request
    A->>S: delegate the job
    S->>T: act with approval where needed
    S->>V: evidence of the result
    V-->>A: outcome met or not
    A-->>U: result with evidence
```

- **What is sold:** a result per agreed workflow, with a golden set of the client's cases and evidence for each run ([W3L3 05](../../Week3_Lecture_3_AI_Native_Product_development/05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md): an agent's own report is not proof). Pricing can follow the outcome, or a mix of subscription and outcome.
- **Test:** 20 real cases, my agent against a general harness, scored by code checks first.
- **Risk:** the client and I may disagree on what counts as an outcome, or on the baseline. I write the definition into the contract and the check.

## 4. C. Live inside the client's product, and react to its events

![My agent receives read-only signals from the client's application and acts through governed calls](img/04-product-events-and-signals.svg)

- **What is sold:** an agent that works in the client's own UI for the client's users, with approval cards and role-aware actions. AG-UI streams typed events and lets a run pause for a human, and the same agent can serve a web, mobile or terminal client (README of the protocol). I found no general harness that appears inside someone else's application. Verify before presenting.
- **Deeper integration:** the lecture's figure on signals ([W3L3 images](../../Week3_Lecture_3_AI_Native_Product_development/img/signals-and-events.png)) shows an agent that drives the app in a sandbox and reads production signals read-only: logs and errors, session replays, user feedback. I can offer the same inside the client's product: hooks on its events (errors, feedback, domain events such as a limit reached), so the agent starts from a real signal and not from a user typing. Signals stay read-only. Writes go through the governed tools of A, with approval.
- **Test:** one approval flow in a demo app, measured by time to approve and by errors caught, and one event (an error spike) that starts a run on its own.
- **Risk:** the client may build the frontend on the same protocol and keep my agent out. The lesson also suggests wiring an error tracker straight to agents, so a client can feed signals to a general harness too. My edge is only events specific to their product and per-user authorization. The agent and the governance must carry the value.

## 5. D. Turn each client's failures into checks

```mermaid
flowchart LR
    R["Run"] --> E["Evidence"]
    E --> F["Failure or edge case"]
    F --> N["New tool, skill, document or test"]
    N --> K["Regression suite for this client"]
    K --> R
    style K fill:#2a7,stroke:#2a7,color:#fff
```

- **What is not an edge:** knowing the client's terms, past decisions and glossary. A general harness can load the same text from project instruction files and plugins, which [bundle tools, knowledge and workflows](https://claude.com/product/cowork), and it may use it as well as my agent or better. I do not sell this.
- **What is sold:** a regression suite built from this client's own failures, run on every change to my tools, so that a fixed mistake stays fixed. It is the lecture's loop ([W3L3 08](../../Week3_Lecture_3_AI_Native_Product_development/08_Product_Engineer_Position_Within_Organization.md)) applied to a client, and it supports proposals A and B. It has no value without the proof in B, so I treat D as part of B and not as a separate offer.
- **Test:** the same 20 cases before and after four weeks of feedback, with the score on new cases, not only on the old ones, and the same cases given to a general harness with the client's terms loaded. If it scores the same, D is worth nothing alone.
- **Risk:** the client can copy the cases into their own harness. What stays with me is running them against my tools on every change. Stored cases need tenant isolation.

## 6. Making the one general agent valuable

I keep the agent general in the interface and specific in depth. It triages, plans and hands the job to a specialist, and it can always show what it did and what proves it. The value is not breadth of tools. It is a short path from a vague request to an evidenced result.

## 7. What I would do first

| Step | Why |
|---|---|
| Pick three real client workflows with a clear outcome | The test needs cases, not opinions |
| Run each through a raw connector with a general harness, and through my agent | The comparison answers the second objection with data |
| Record success rate, cost per solved task, time, unsafe calls blocked | The numbers I would sell on |
| Build the approval flow in an embedded demo | Tests proposal C cheaply |

## Cautions

- All four proposals are my design. I found no source that shows clients pay for them.
- Running comparisons against other products needs my yes and uses accounts I am allowed to use. I use no unapproved provider.
- Outcome prices and the Menlo figures are not a forecast for my market.

## Summary

I do not sell a connector or a harness. I sell governed tools that work inside any harness, results I can prove, an agent inside the client's product, and a regression suite from each client's own failures. Knowledge of the client's business is not a reason to pay, because a general harness can load it too. The first step is a measured comparison on three real workflows.

## Open questions

- Which of the four does the first real client value most?
- Should some tools be exposed free as marketing, and the governed layer paid?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | AG-UI is an open, event-based protocol that connects agents to user-facing apps, supports pausing for a human, and sits with MCP and A2A | **Agrees** | [AG-UI README](https://github.com/ag-ui-protocol/ag-ui) | 2026-12-19 |
| 2 | A general harness cannot appear inside someone else's application, or receive its events | **Unverified.** My inference from the product pages, and the lesson shows error trackers feeding agents. Verify before presenting | none | 2026-12-19 |
| 3 | Clients pay for governed tools, outcomes, embedded agents or failure-driven checks | **Unverified.** Proposals to test | none | 2026-12-19 |
| 4 | A general harness can load the client's terms and decisions through plugins that bundle knowledge | **Agrees** for plugins. Whether it matches my agent in quality is untested | [Claude Cowork](https://claude.com/product/cowork) | 2026-12-19 |

## Sources

- My own reasoning, not a sourced claim: Proposals A to D, the test plans and section 7.

- [AG-UI](https://github.com/ag-ui-protocol/ag-ui), [note 01](01_Market_Evidence_Build_Or_Buy_And_General_Harnesses.md), and the notes in the Related line.
