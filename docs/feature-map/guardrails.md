# Guardrails

Code that keeps the agent inside limits, and evidence that the limits held: validation, isolation, approval, evals.

## Sub-features

- `tool-call-checks`: shape, value, state and approval checked in code.
- `enforcement-levels`: text, permissions, hooks, sandbox, token, repository rules.
- `evidence`: proof the agent shows, and a gate outside the agent.

## How to get to it

- Root README, Improvement map, group "Guardrails".
- [Guardrail placement](../../Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md), [Enforcement levels](../../Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md).

## Links

- constrains → [agent-tools-and-skills](agent-tools-and-skills.md): a rule in a skill only guides ([W3L2 05](../../Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md)).
- gates → [sdlc-pr-review](sdlc-pr-review.md): only a gate outside the agent is a guarantee ([W3L2 04](../../Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md)).

## Keep in mind

- A limit in the prompt or in the model's schema only lowers the odds. The guarantee is code at the tool boundary ([W2L5 10](../../Week2_Lecture_5_Agent_Reliability/10_Every_Tool_Call_Passes_Four_Code_Checks_Shape_Value_State_And_Approval_Because_A_Model_Schema_Does_Not_Enforce_Ranges.md)).
- A model-side scan only changes the odds ([W2L5 05](../../Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md)).
- Evidence the agent writes about itself is not enough. Keep a record it cannot edit ([W3L3 05](../../Week3_Lecture_3_AI_Native_Product_development/05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md)).

## How to verify

- After changing a note linked above, open each linked note and confirm the claim above still matches its meaning (the wording may differ). Expected: every claim is supported by the note.
- Then run the link check described in the [README](README.md#how-to-run-the-link-check). Expected: `broken 0`.
