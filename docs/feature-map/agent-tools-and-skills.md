# Agent tools and skills

What the agent can call (tools, MCP tools, code mode) and which written procedures it follows (skills), and how to improve both.

## Sub-features

- `tool-loading`: a few tools always loaded, the rest found by search.
- `skill-design`: short descriptions, a router file, scripts for fixed steps.
- `skill-improvement`: focus, code, invocation, paired runs.

## How to get to it

- Root README, Improvement map, group "Agent tools and skills".
- [Tool search](../../Week2_Lecture_1_Agent_Primitives/08_Tool_Search_Instead_Of_Many_Tools.md), [Rethinking the skills](../../Week2_Lecture_1_Agent_Primitives/02_Rethinking_The_Skills.md), [PR review skill blueprint](../../Week3_Lecture_3_AI_Native_Product_development/02_PR_Review_Skill_Blueprint.md).

## Links

- feeds → [sdlc-pr-review](sdlc-pr-review.md): the review skills run the review flow ([W3L3 01](../../Week3_Lecture_3_AI_Native_Product_development/01_PR_Review_Deterministic_Skills.md)).
- costs context → [performance](performance.md): a catalog of dozens of tools costs context and hurts selection ([W2L1 08](../../Week2_Lecture_1_Agent_Primitives/08_Tool_Search_Instead_Of_Many_Tools.md)).
- served by ← [mcp](mcp.md): a server can serve skills next to tools ([W2L3 03](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/03_MCP_Skills_And_Tools.md)).
- held in check by ← [guardrails](guardrails.md): a rule in a skill only guides ([W3L2 05](../../Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md)).

## Keep in mind

- A skill the model never loads does nothing. In one vendor eval it was never invoked in 56% of cases ([W3L3 02](../../Week3_Lecture_3_AI_Native_Product_development/02_PR_Review_Skill_Blueprint.md)).
- The MCP spec has no field that ties a skill to a tool, so the link is text on both sides ([W2L3 03](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/03_MCP_Skills_And_Tools.md)).
- Enabled-only tool lists stop scaling at around 30 to 50 tools ([W2L3 09](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/09_MCP_Tools_Loading_And_Code_Mode_With_Many_Servers.md)).

## How to verify

- Run `grep -H '^name:' .claude/skills/*/SKILL.md` and compare each name with its folder. Expected: they match.
- After changing a note linked above, open each linked note and confirm the claim above still matches its meaning (the wording may differ). Expected: every claim is supported by the note.
- Then run the link check described in the [README](README.md#how-to-run-the-link-check). Expected: `broken 0`.
