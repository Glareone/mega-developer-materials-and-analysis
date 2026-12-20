# Use the system-diff skill on my repos

Date: 2026-12-20
Topic: the lecturer's `system-diff` skill, and how it could improve this repo and my work repository
Lecture: S03E04 Verifying product outcomes, the system diff figures

Related: [S03E04 04 The system-diff skill](../Week3_Lecture_4_Verify_Outcome/04_System_Diff_Skill.md) · [S03E04 01 PR changes and R1-R4 level of trust](../Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md#6-reading-a-pr-from-broad-to-narrow) · [The skill copy](../.claude/skills/system-diff/SOURCE.md) · [W3 L2 13 Interactive review page](../Week3_Lecture_2_SDLC_Development_Environment/13_An_Interactive_Review_Page_Lets_The_Human_Judge_A_Change_Before_It_Is_Built.md) · [Reminders index](README.md)

I want to get back to this after reading note 04, because the skill is copied but not run. Before I try it, check upstream for a newer version than 0.3.0 and read what changed.

## How it could help

| Repo | What the page gives me | What I would watch |
|---|---|---|
| This one (Markdown notes) | For a lecture branch given as a commit range: which notes changed, which README rows and links moved, and whether every new note has its row. The checker's rule "every changed file is named" matches my rule that a note change updates its folder README | Whether the map layer says something a file list does not |
| My work repository | For R2 and R3 PRs by agents: the answer, the decisions as "2b" replies, and a map that shows whether the PR stayed inside its level | Whether I decide faster than from the raw diff, and whether the decisions are the ones that matter |

Two additions I would test in my own version, not in the pinned copy: the level and door on the Answer line ([note 03](../Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md)), and a link from the before-and-after layer to the acceptance table of the PR.

## Small test

1. Pick three PRs of different level, one each at R1, R2 and R3, on the work repository.
2. Time the raw-diff decision and the page decision independently: a second reader for the page, or the order swapped on one of the three PRs (page first). I note how well I knew each PR beforehand. Three PRs suggest, they do not prove.
3. Count what the page missed, what its cold read found unclear, and any claim on the page that the code does not show.
4. On this repo, also check that every new note in the range has a row in its folder README. The checker does not look at READMEs.
5. Pass: the decision is the same on all three, the page took less time, and no claim was false. What it missed goes into my own version of the skill.

Running the skill needs my yes. It runs `git`, `gh` and a headless browser, and it writes the report outside the repository. The first run goes on this repo's lecture branch as a commit range, where nothing is private.
