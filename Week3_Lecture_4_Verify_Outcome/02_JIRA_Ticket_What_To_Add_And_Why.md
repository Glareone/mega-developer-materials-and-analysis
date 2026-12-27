# 2. A ticket written for an agent holds Gherkin criteria, a split Definition of Done and the door

> The agent reads the ticket as its agreement, so I write it as a small spec: why, the level and the door, acceptance criteria as declarative Given, When, Then scenarios, the evidence each one needs, a Definition of Done split into what a machine checks and what a person checks, and what is out of scope.

Related: [01 Evidence matches the risk](01_PR_Changes_And_R1-R4_Level_Of_Trust.md) · [03 AI Working Guide levels and the confidence curve](03_AI_Working_Guide_And_Trust.md) · [W3 L1 04 PR quality starts in the ticket](../Week3_Lecture_1_Product_Engineering/04_PR_Quality_Starts_In_The_Ticket.md) · [W3 L1 06 Done means the user can](../Week3_Lecture_1_Product_Engineering/06_Done_Means_The_User_Can.md) · [W3 L2 06 The PR template asks for the door](../Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [W3 L2 07 CodeRabbit checks the description](../Week3_Lecture_2_SDLC_Development_Environment/07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md) · [Reminder: adjust my project's process](../notes_for_later_use/2026-12-20-adjust-my-project-process-to-evidence-by-risk-s03e04-note-01.md) · [W3 L5 04 Signal to reply](../Week3_Lecture_5_Product_That_Learns_After_Release/04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md)

Source: the S03E04 lesson (the agreement and the acceptance figure), Atlassian's blog post on tickets for agents, the Cucumber Gherkin reference and "better Gherkin" pages. Checked 2026-12-20.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Ticket | The Jira issue that states what the change is for and how I will accept it | Issue, story | The PR description |
| Gherkin | A plain-text format for examples: Feature, Scenario, Given, When, Then | BDD scenario, executable specification | A test framework |
| Declarative scenario | Says what the user gets, not which buttons they press | Behavior-focused scenario | An imperative script of clicks |
| Definition of Done (DoD) | The checks that must hold before the ticket is closed | Exit criteria | Acceptance criteria, which are specific to one ticket |
| Door | Two-way (cheap to undo) or one-way (hard to undo) | Type 2 and Type 1 decision | The risk level R1 to R4 (note 03) |
| Out of scope | What the agent must not touch | Non-goals | A TODO |

## 1. The problem

[W3 L1 04](../Week3_Lecture_1_Product_Engineering/04_PR_Quality_Starts_In_The_Ticket.md) says to write testable criteria. It does not say the shape. A human reads a vague ticket and asks. An agent runs on it. So the ticket has to hold what the acceptance step in note 01 needs: criteria it can check, the evidence for each, and the limits.

## 2. The flow around the ticket

```mermaid
flowchart LR
    T["Ticket: scenarios, evidence,<br/>DoD, out of scope, door"] --> Q["Agent lists what is missing,<br/>untestable or has no tool"]
    Q -->|"I fix the ticket"| T
    Q --> W["Work. Scope changes<br/>are reported"]
    W --> A["Acceptance table in the PR:<br/>one row per scenario"]
    A --> R["Reviewer reads the ticket<br/>and the table"]
    style T fill:#d44,stroke:#d44,color:#fff
```

The agent's first job is to find gaps in the ticket, not to code. The lecture says missing tools surface either when the agent tells me or in a scheduled check.

## 3. The template

```markdown
Why: <the user outcome, one or two sentences>
Level and door: R2 (one service) · two-way. Higher of the two wins.

Acceptance criteria
  Scenario: Menu opens on a phone              Evidence: recording
    Given a visitor on a phone-width screen
    When the visitor opens the menu
    Then every link is visible in its current order
  Scenario: Menu works with a keyboard         Evidence: recording (tool missing)
    Given the menu is closed
    When the visitor uses only the keyboard to open and close it
    Then focus enters the menu and returns to the button

Definition of Done
  Machine: CI green on the PR commit · acceptance table has captured
           evidence for every scenario · no existing assertion removed or weakened, test changes listed and approved by a person
  Person:  I confirm the ticket was the right thing · R3 approver, if R3

Out of scope: animated opening, desktop layout
Way back: revert the PR
```

Gherkin rules from Cucumber's own pages:

| Rule | Why it matters for an agent |
|---|---|
| Given sets the scene, not user interaction | The agent can build the state instead of replaying clicks |
| Keep scenarios declarative, "what, not how" | The scenario survives a rewrite of the UI |
| Then is an observable output, not a database change | I can capture it as evidence |
| 3 to 5 steps per example, few scenarios | Short enough to review in a glance |
| A Background over 4 lines moves into higher-level steps | Keeps each scenario readable |

## 4. Bad and good side by side

| | Ticket |
|---|---|
| Bad | "Redesign the mobile menu so it feels better." |
| Good | The template above: two scenarios with evidence, out of scope, a door, and a split DoD |

The bad ticket lets the agent decide what "better" means and when it is done. In the good one, the keyboard scenario has no recording tool yet, so the table in note 01 marks it as a missing tool, not as passed.

## 5. What others say

- **Atlassian's own tickets** "read like executable specs": explicit acceptance criteria, areas in scope, out-of-scope notes and dependency links ([Atlassian blog](https://www.atlassian.com/blog/jira/writing-tickets-for-ai-agents), 2026-08-09). The post names no format, no Gherkin and no Definition of Done.
- **Their numbers** are mean ticket quality 4.47 against 2.72 and 83% against 6% "agent-ready". An LLM judge that the author built scored 300 tickets from two Atlassian products. I treat this as a vendor's own result, not as independent evidence.
- **Gherkin for agents** appears in vendor and practitioner posts. I found no independent study. So I take Gherkin as a clear format, not as a proven one.

## Cautions

- Not every ticket has behavior. A refactor or an infrastructure change gets plain checkable criteria. I do not force a scenario out of it.
- An agent that writes the scenarios may only cover happy paths (a practitioner's view, unverified). I add the edge cases myself or ask background agents for them ([W3 L3 06](../Week3_Lecture_3_AI_Native_Product_development/06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md)).
- Jira has no Gherkin field that I verified. I put scenarios in the description, in a code block.

## Summary

The ticket is the agreement. I give it scenarios the agent can check, the evidence for each, the door and level, a Definition of Done split between machine and person, and the limits. The agent lists gaps before it starts.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Agent-ready tickets hold explicit acceptance criteria, in-scope areas, out-of-scope notes, dependency links | **Agrees** | [Atlassian blog](https://www.atlassian.com/blog/jira/writing-tickets-for-ai-agents), article read | 2026-12-20 |
| 2 | Atlassian recommends Gherkin for tickets | **Differs**. The blog names no format. The separate spec-driven guide page returned only navigation, so it is **unverified** | same, and [spec-driven guide](https://www.atlassian.com/software/jira/guides/agentic-engineering/spec-driven-development-jira) | 2026-12-20 |
| 3 | 83% of agent-era tickets rated agent-ready against 6% | **Unverified** as evidence: the author's own LLM judge, 300 tickets, two products, no calibration described | Atlassian blog | 2026-12-20 |
| 4 | Given, When, Then definitions. Given is the scene, not interaction. Then is an observable output | **Agrees** | [Gherkin reference](https://cucumber.io/docs/gherkin/reference/) | 2026-12-20 |
| 5 | Prefer declarative scenarios, avoid "click a button" wording | **Agrees** | [Better Gherkin](https://cucumber.io/docs/bdd/better-gherkin/) | 2026-12-20 |
| 6 | 3 to 5 steps per example. Background over 4 lines moves to higher-level steps | **Agrees** | Gherkin reference | 2026-12-20 |
| 7 | AI-written Gherkin favors happy paths | **Unverified**. One blog seen in a search summary | none | 2026-12-20 |
| 8 | The split Definition of Done and the template fields | **Lecture-specific** in spirit, my own design in form | S03E04 acceptance figure | 2026-12-20 |

## Sources

- [Atlassian: writing tickets for AI agents](https://www.atlassian.com/blog/jira/writing-tickets-for-ai-agents)
- [Cucumber: Gherkin reference](https://cucumber.io/docs/gherkin/reference/) and [Better Gherkin](https://cucumber.io/docs/bdd/better-gherkin/)
- The template, the split Definition of Done and the cautions are my own reasoning.
