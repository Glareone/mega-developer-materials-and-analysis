# Try the verification skills on a real app, with a deliberate-break check

Date: 2026-12-19
Topic: Cursor's `create-verification-skill` and `maintain-verification-skill`
Lecture: S03E03 AI-native product development, the skills the lecture names

Related: [S03E03 04 Verification skills](../Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [S03E03 05 Evidence](../Week3_Lecture_3_AI_Native_Product_development/05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) · [Reminders index](README.md)

I want to get back to this after re-reading note 05, because the evidence changes how I would try them. Check first whether the break-check step from issue 1271 was added, whether the cost issue 1245 was resolved, and whether the author has said anything new about failures. Then pick one project with a real app, run my `create-verification-skill` from `.claude/skills/` once, read the generated skill before its first run, break one feature on purpose and require its journey to fail, and keep the proof where the agent cannot edit it. Compare setup time and proof quality with a Playwright spec I write by hand. Also try the `feature-map` skill in impact mode on a real change to this repo, using `docs/feature-map/`, and judge whether the impact list was right. Plan one real change with three background agents (explore, research, visualize), require a source and a check for every edge case, and cap the rounds at three. Running anything needs my yes.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [04 Verification skills](../Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) | The two skills, the feature map, the fit for this repo |
| [05 Evidence](../Week3_Lecture_3_AI_Native_Product_development/05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) | Public issues, papers and where the skills fail |
| [06 Background agents](../Week3_Lecture_3_AI_Native_Product_development/06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md) | Three agents, a round cap and the plan |

Order of the trial: run the generator only until the skill is written, then stop and review it. The generator's proof step runs the generated skill and needs its own yes, so I give that yes only after I have read the skill.

Skills to review and try, in this repo:

- [feature-map](../.claude/skills/feature-map/SKILL.md)
- [create-verification-skill](../.claude/skills/create-verification-skill/SKILL.md)
- [maintain-verification-skill](../.claude/skills/maintain-verification-skill/SKILL.md)
- [review-loop](../.claude/skills/review-loop/README.md)
- [write-adr](../.claude/skills/write-adr/SKILL.md)
