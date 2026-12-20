# Adjust my R1 to R4 matrix: R3 for multi-service changes, R4 for one-way changes

Date: 2026-12-20
Topic: the risk levels in my project's AI Working Guide
Lecture: S03E04 Verifying product outcomes, the confidence curve and the one-way door

Related: [S03E04 03 AI Working Guide and trust](../Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md) · [S03E04 01 PR changes and R1-R4 level of trust](../Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md) · [W3 L1 03 Act, ask or advise](../Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md) · [AI Working Guide template](../docs/ai_working_guide/template.md) · [Reminders index](README.md)

I want to get back to this and change the matrix in my project's guide. Two levels change.

| Level | Now | To be |
|---|---|---|
| R3 | Changes across several components. An engineer confirms and reviews | Multi-service changes. The agent manages the change and the engineer confirms it, above all when the change touches a contract between services |
| R4 | PROD changes. The agent advises, changes nothing and runs no scripts | One-way changes: a database migration, onboarding, offboarding. Not only PROD: any change that is hard to undo and that a feature flag cannot cover. The agent still advises only |

What this does to notes 01 and 03, to re-read after the change:

- R4 becomes the door, not the place. A one-way change is a one-way door whatever its size, so the gap "size against reversibility" in note 03 closes for R4. The rule "the higher of the two wins" stays for R1 to R3.
- R4 is no longer outside the curve in the sense of note 03 section 4. It is the curve's top rung with one difference: the agent advises and a person acts.
- Money and data changes land in R4 when they cannot be undone, and in R3 or lower when a flag or a revert covers them.

Questions to settle before I edit the guide:

1. What counts as a contract in R3: a public API, an event schema, a shared database schema, or all three? I write the list into the guide.
2. What does "a feature flag can cover it" mean in practice: the flag switches the behavior off without touching data? A migration that changes stored data is never covered.
3. Where does a PROD change that is reversible go, for example a flagged release? It was R4. If it is not R4 now, I say which level and which confirmation it needs.
4. How do I word onboarding and offboarding in the guide, so that an agent can tell which of its tasks they cover?
5. Should the repo's template get the same two wordings, or stay as the by-reversibility version?

Edits to make once the questions are answered: the levels table, the approver roles (who confirms R3, who acts at R4), the evidence row per level from note 03 section 6, and notes 01 and 03 where they describe R3 and R4.
