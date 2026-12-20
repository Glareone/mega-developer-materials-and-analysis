# Adjust my real project's process to evidence by risk

Date: 2026-12-20
Topic: how much evidence a change needs, by risk and kind of change, and how a ticket carries it
Lecture: S03E04 Verifying product outcomes, the "how much evidence" and "agreement, work, acceptance" figures

Related: [S03E04 01 Evidence matches the risk](../Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md) · [S03E04 02 A ticket written for an agent](../Week3_Lecture_4_Verify_Outcome/02_JIRA_Ticket_What_To_Add_And_Why.md) · [S03E04 03 AI Working Guide levels and the confidence curve](../Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md) · [W3 L2 03 Primitive pages or an AI Work Guide](../Week3_Lecture_2_SDLC_Development_Environment/03_Primitive_Pages_Or_An_AI_Work_Guide.md) · [W3 L2 04 Done is a claim](../Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [W3 L2 05 Enforcement has levels](../Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) · [W3 L2 06 The PR template asks for the door](../Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [W3 L1 04 PR quality starts in the ticket](../Week3_Lecture_1_Product_Engineering/04_PR_Quality_Starts_In_The_Ticket.md) · [AI Working Guide template](../docs/ai_working_guide/template.md) · [Reminders index](README.md)

I want to adjust the process in my real project to match the S03E04 notes. Before I change anything, check these in order:

1. **Map my risk levels to the lecture's three levels.** Take R1 to R4 from my project's AI Working Guide (by size and scope, R4 is PROD) and confirm which sit at Composes, Extends and One-way door. Add a door label to the ticket, because a small data or money change is a one-way door whatever its size, and the higher of the two wins. Add what R4 advice must contain.
2. **Give each level an evidence set and a stop rule.** One line per level in the guide: which evidence types are required, who produces them, and who accepts. Say what the agent may accept alone and what a person must read.
3. **Add the door and the criteria to the Jira ticket.** Add the door type, acceptance criteria written as Given, When, Then scenarios, and a Definition of Done split into what a machine checks and what a person checks. Test it on one real ticket first.
4. **Add the acceptance table to the PR.** One row per criterion: planned evidence, captured evidence, result. Scope the agent added or dropped during the work is reported in its own rows. A criterion with no tool to capture its evidence is marked as a missing tool, not as passed.
5. **Make forged evidence harder.** CI produces the evidence from the PR's commit, and existing tests are locked for the implementation agent. A new assertion for a criterion is added by a person or a reviewed test-writing step and listed in the PR. This does not stop special-casing of tests that stay unchanged, so I also use a separate reviewer or a mutation check ([note 01](../Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md)). Try a deliberate-break check on one R3 change before I rely on it.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [W3 L2 04](../Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) | One evidence row per kind of change, and the gate |
| [W3 L2 06](../Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) | The door in the PR template |
| [W3 L1 04](../Week3_Lecture_1_Product_Engineering/04_PR_Quality_Starts_In_The_Ticket.md) | Testable acceptance criteria in the ticket |
| [AI Working Guide template](../docs/ai_working_guide/template.md) | R1 to R4, who acts, who approves |

## Small test of what the lecturer proposes

The lecturer's method: ask an agent to scan the latest PRs and the history of working with agents, and prepare a first version of the artifact. For quality gates he adds: ask the agent to review the project and suggest the most important gates. I try that on two artifacts, on my real project.

| | Test A: the AI Working Guide | Test B: the steps to manage a change |
|---|---|---|
| The agent prepares | The evidence chapter of the guide: per level, the evidence types, who produces them, who accepts | The step list from ticket to merge: gaps in the ticket, work, acceptance table, review, gate, and where I read myself |
| Input | The last 10 merged PRs and their tickets, read only | The same PRs, plus the guide from test A |
| How I judge it | I label the same 10 PRs by level and door myself, then compare. I count where the agent's label differs from mine and which PRs carried no evidence | I run the steps on one real R2 ticket and check the acceptance table, one missing tool and one added scope row included |
| Pass | The labels match on at least 8 of 10, and the evidence gaps it lists are real | Every criterion ends with captured evidence or a marked missing tool, and nothing passes without evidence |
| Stop | One round, then I edit by hand. No second agent pass | One ticket, at most three review rounds |

Also check in both tests: what the run cost (agent time and my minutes), whether the agent invented a level or a rule my guide does not have, and whether it read test files it was told not to edit.

Running anything on the real project needs my yes. Test A reads PRs only. Test B changes a branch, so it needs its own yes.
