# SDLC and pull request review

The path from ticket to merge: quality before the pull request, evidence, review by agents and people, and showing what changed.

## Sub-features

- `ticket-quality`: the ticket carries what the PR must show.
- `evidence`: a command with output or a screenshot, and a gate.
- `review`: deterministic review flow and several reviewers.
- `show-change`: the smallest visual that explains a change.

## How to get to it

- Root README, Improvement map, group "SDLC and pull request review".
- [Done is a claim](../../Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md), [Deterministic review skills](../../Week3_Lecture_3_AI_Native_Product_development/01_PR_Review_Deterministic_Skills.md), [Several reviewers](../../Week3_Lecture_3_AI_Native_Product_development/03_Several_Reviewers_Find_Different_Things_Up_To_A_Point.md).

## Links

- uses ← [agent-tools-and-skills](agent-tools-and-skills.md): the review skills ([W3L3 01](../../Week3_Lecture_3_AI_Native_Product_development/01_PR_Review_Deterministic_Skills.md)).
- needs ← [guardrails](guardrails.md): the merge gate ([W3L2 04](../../Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md)).

## Keep in mind

- Reviewers overlap. A third model added about 1.3 points in one study ([W3L3 03](../../Week3_Lecture_3_AI_Native_Product_development/03_Several_Reviewers_Find_Different_Things_Up_To_A_Point.md)).
- An AI reviewer does not replace a human on a one-way door ([W3L2 07](../../Week3_Lecture_2_SDLC_Development_Environment/07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md)).
- A plan found by background agents needs a source and a check for every edge case, and the numbers stay my decision ([W3L3 06](../../Week3_Lecture_3_AI_Native_Product_development/06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md)).

## How to verify

- After changing a note linked above, open each linked note and confirm the claim above still matches its meaning (the wording may differ). Expected: every claim is supported by the note.
- Then run the link check described in the [README](README.md#how-to-run-the-link-check). Expected: `broken 0`.
