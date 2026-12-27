# 3. The AI Working Guide levels say who acts, the confidence curve says how much proof, and the higher one wins

> My R1 to R4 set the agent's authority by the size and scope of the change. The lecture's curve sets the proof by reversibility and novelty. A change gets both answers, and the stricter one decides. R4 sits outside the curve, because the agent only advises.

Related: [01 Evidence matches the risk](01_PR_Changes_And_R1-R4_Level_Of_Trust.md) · [02 A ticket written for an agent](02_JIRA_Ticket_What_To_Add_And_Why.md) · [W3 L2 03 Primitive pages or an AI Work Guide](../Week3_Lecture_2_SDLC_Development_Environment/03_Primitive_Pages_Or_An_AI_Work_Guide.md) · [W3 L2 05 Enforcement has levels](../Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) · [W3 L2 06 The PR template asks for the door](../Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [W3 L1 03 Act, ask or advise](../Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md) · [AI Working Guide template](../docs/ai_working_guide/template.md) · [Reminder: adjust my project's process](../notes_for_later_use/2026-12-20-adjust-my-project-process-to-evidence-by-risk-s03e04-note-01.md) · [05 Quality gate by R level](05_Quality_Gate_By_R_Level.md) · [W3 L5 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [W3 L5 08 Agent disaster recovery](../Week3_Lecture_5_Product_That_Learns_After_Release/08_Agent_Disaster_Recovery_Is_A_Runbook_Written_Before_The_Incident.md) · [W3 L5 02 Weekly night run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md) · [W3 L5 05 When the agent stops](../Week3_Lecture_5_Product_That_Learns_After_Release/05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md)

Source: my description of the guide used on my real project, the repo's guide template, and notes 01 and 02. I have not re-read the project guide for this note. Checked 2026-12-20.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| AI Working Guide | My book of procedures: risk levels, guardrails, shared responsibility, whom to ask | Playbook | AGENTS.md, which is the map |
| R1 to R4 | The four levels in my project's guide, by size and scope of the change | Risk tier | The lecture's three levels |
| Authority | What the agent may do alone: act, assist, or only advise | Autonomy level | Permission, which a tool enforces |
| Confidence curve | The lecture's picture: more evidence raises the chance the work is right, with diminishing returns | Risk-based verification | A measured probability |
| Door | Two-way (cheap to undo) or one-way (hard to undo) | Type 2 and Type 1 decision | The R level |
| Higher wins | When the two scales disagree, I apply the stricter | Strictest-rule-wins | Averaging |

## 1. The problem

My guide tells the agent how far it may go. The lecture tells me how much proof to ask for. Both claim to measure "risk", and they measure different things. I need one rule for when they disagree, and I need the guide to say what proof each level owes.

## 2. Two scales for one change

| | AI Working Guide (my project) | Confidence curve (lecture) |
|---|---|---|
| Question | Who acts, and who decides? | How much proof before I accept? |
| Measured by | Size and scope of the change | Reversibility and novelty |
| Result | The agent acts, assists or advises | A set of evidence types and a stop point |

My project's levels:

| Level | Change | Agent may |
|---|---|---|
| R1 | Small fix | Act, shows evidence |
| R2 | Large change inside one service | Act, shows evidence |
| R3 | Change across several components | Assist. An engineer confirms and reviews |
| R4 | PROD changes | Advise only. It changes nothing and runs no scripts |

The repo's template defines the levels differently: by reversibility and domain (read-only, reversible on a branch, shared state, AUTH or PROD). I keep both readings in mind. The size reading is what my project uses, and the template is the reversibility reading.

## 3. How they line up

```mermaid
flowchart LR
    R1["R1 small fix"] --> C1["Composes"]
    R2["R2 one service"] --> C2["Extends"]
    R3["R3 several components"] --> C3["Extends or One-way door"]
    R4["R4 PROD"] --> X["Outside the curve:<br/>the agent advises"]
    D{"Is the door one-way?"} -->|yes| C3
    style C3 fill:#d44,stroke:#d44,color:#fff
    style X fill:#888,stroke:#888,color:#fff
```

| My level | Curve level | Evidence | Accepts |
|---|---|---|---|
| R1 | Composes | Checks, before and after | The gate |
| R2 | Extends | Plus tests and a separate reviewer, evidence by kind of change | Reviewer, and I read the acceptance table |
| R3 | Extends or One-way door | Plus data records or real requests when state is touched | An engineer, as my guide requires |
| R4 | None | Evidence of the advice (section 5) | A human acts |

## 4. Where they disagree

- **Size against reversibility.** A small data migration in one service is R1 or R2 by size. By the door it is one-way. The ticket carries both labels ([note 02](02_JIRA_Ticket_What_To_Add_And_Why.md)) and the higher one wins. Today my levels never ask whether a change can be undone.
- **R4 breaks the curve.** The curve's top rung is "a person approves the agent's work". At R4 the agent does no work to approve.
- **Money and data.** The lecture's one-way door names "new primitive, data, money". My guide has no level for them. I do not add a fifth level. The door label covers them, and cost concerns go in the next section.

## 5. Cost, and the evidence for R4

The curve's bracket "more effort, little gain" is a cost statement. Each rung costs agent runs, CI time and my minutes, and I stop at the level's rung. I measure those costs on my project and record them in the guide. I found no source with numbers I could use.

R4 evidence is about the advice, not about finished work:

| The advice must show | Why |
|---|---|
| Sources for each claim, with what is unverified marked | I cannot check an invented fact |
| The exact steps a human would run, with expected output | The human acts, so the steps must be checkable |
| That no command ran and nothing changed | The level forbids both. Permissions enforce it ([W3 L2 05](../Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md)) |

## 6. What I add to the guide

| Addition | Where |
|---|---|
| A "door" line per ticket, with the rule "the higher of R level and door wins" | The levels section |
| One row per level: required evidence, who produces it, who accepts | New table next to the levels |
| The acceptance table and the "missing tool is not a pass" rule | The R2 and R3 chapters |
| What R4 advice must contain (section 5) | The R4 chapter |
| Evidence captured by CI, existing tests locked for the implementation agent | Guardrails |

## Cautions

- I describe my project's levels from memory of how I defined them. I have not re-read the guide, so the table in section 2 can be off.
- My mapping of R levels to the curve is my reasoning. The lecture does not use R1 to R4.
- A written level guides, a check enforces. R4 holds only because permissions block writes and scripts.

## Summary

The guide says who acts, the curve says how much proof. I label each ticket with both, and the stricter one wins. R4 stays outside the curve with its own evidence of advice. Money and data go through the door label.

## Open questions

- Which of my past R2 changes were one-way doors?
- What does one rung cost in CI time and my minutes on my project?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The repo template defines R1 to R4 by reversibility and domain, with act, act, assist, advise | **Agrees**, read in the file | [template](../docs/ai_working_guide/template.md) | 2026-12-20 |
| 2 | My project's levels are by size and scope | **Unverified**. My own description. Verify before presenting | none | 2026-12-20 |
| 3 | Reversible choices are made fast, near-irreversible ones slowly | **Agrees**, via a search summary of the letter. Verify before presenting | [Amazon 2015 letter](https://ir.aboutamazon.com/files/doc_financials/annual/2015-Letter-to-Shareholders.PDF) | 2026-12-20 |
| 4 | A written rule guides, a check enforces | **Agrees**, carried from earlier notes | [W3 L2 05](../Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) | 2026-12-13 |
| 5 | The curve and its three levels | **Lecture-specific** | S03E04 figure 1 | 2026-12-20 |
| 6 | Higher of the two wins | **Lecture-specific** in spirit, my rule in form | none | 2026-12-20 |

## Sources

- The repo's [AI Working Guide template](../docs/ai_working_guide/template.md), read
- [Amazon 2015 letter](https://ir.aboutamazon.com/files/doc_financials/annual/2015-Letter-to-Shareholders.PDF), via a search summary
- Sections 3 to 6 are my own reasoning.
