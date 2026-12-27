# 4. The system-diff skill turns one PR into a page I can decide from, and a script checks what a script can

> The skill builds one light, gray HTML page per PR in five layers, from the answer down to each changed line. It writes for a reader who has never seen the system, and a small Node checker catches the mechanical holes. The wording it cannot judge is left to a cold read by a fresh agent.

Related: [01 PR changes and R1-R4 level of trust](01_PR_Changes_And_R1-R4_Level_Of_Trust.md#6-reading-a-pr-from-broad-to-narrow) · [02 JIRA ticket](02_JIRA_Ticket_What_To_Add_And_Why.md) · [W3 L2 12 Show-me skill](../Week3_Lecture_2_SDLC_Development_Environment/12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) · [W3 L2 13 Interactive review page](../Week3_Lecture_2_SDLC_Development_Environment/13_An_Interactive_Review_Page_Lets_The_Human_Judge_A_Change_Before_It_Is_Built.md) · [W3 L2 15 One map with zoom levels](../Week3_Lecture_2_SDLC_Development_Environment/15_One_Map_With_Zoom_Levels_Counts_And_A_Lens_Lets_Me_Move_Between_Levels.md) · [W3 L2 16 Show diff tools](../Week3_Lecture_2_SDLC_Development_Environment/16_Show_Diff_Change_Tools.md) · [W3 L3 02 Skill blueprint](../Week3_Lecture_3_AI_Native_Product_development/02_PR_Review_Skill_Blueprint.md) · [W3 L3 04 Feature map](../Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [The skill copy](../.claude/skills/system-diff/SOURCE.md) · [Reminder: use system diff on my repos](../notes_for_later_use/2026-12-20-use-system-diff-on-my-repos-s03e04-note-04.md) · [W3 L5 04 Signal to reply](../Week3_Lecture_5_Product_That_Learns_After_Release/04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md)

Source: the S03E04 lesson (figures 5 and 6), `SKILL.md` and `scripts/check.mjs` of overment's `system-diff` 0.3.0 at commit `8c6ea24`, the `git diff` manual and the repository's license page. I did not run the skill. Checked 2026-12-20.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| System diff | One page that shows what a PR changes in the system, from decision to line | PR walkthrough, review page | A raw code diff |
| Layer | One level of the page: answer, decisions, map, parts, files | Zoom level | A code layer |
| File layer | The part with `id="files"`: every changed path, counts and most hunks | Appendix | The page's first screen |
| Checker | `check.mjs`: a script that checks the page against the changed file list | Linter | A judge of clarity |
| Cold read | A fresh sub-agent gets only the page's text and names the words it cannot explain | Naive reader test | The author re-reading |
| Curse of knowledge | The author cannot see which words are private to the system | Expert blind spot | Laziness |

## 1. The problem

One agent writes more code than I can follow, and a team of agents more. The system diff is the lecture's answer: a page tailored to my taste that keeps the signal and opens detail only when I ask. The lecturer's own skill is the concrete version.

## 2. How the skill works

```mermaid
flowchart LR
    G["Gather: both ends as SHAs,<br/>three-dot diff, my checkout untouched"] --> R["Write five layers,<br/>words a stranger can follow"]
    R --> K["check.mjs against<br/>the changed file list"]
    K -->|"errors"| R
    K --> C["Cold read: a fresh agent gets<br/>only the page text"]
    C -->|"words it cannot explain"| R
    C --> H["Save to one file,<br/>reply: answer, then path"]
    style K fill:#2a7,stroke:#2a7,color:#fff
    style C fill:#d44,stroke:#d44,color:#fff
```

| Layer | Holds | For |
|---|---|---|
| Answer | One sentence on what the system is and whether to merge, then what changes for its users | Anyone |
| Decisions | Numbered, with lettered options and a ★ on the recommended one, so I can reply "2b". Fits the first screen with the answer | Anyone |
| System map | Changed parts and direct neighbours. Solid for changed code, dashed for changed behavior, faint for context | Anyone |
| Parts | One section per changed part: what a user notices, then before, after, why and risk | Anyone |
| Files | Every changed path with counts, and hunks for most files. Lockfiles and generated files are named without hunks, so the layer does not show every changed line | Someone who reads code |

## 3. Design choices worth keeping

| Choice | What it does | Why I keep it |
|---|---|---|
| Three dots: `git diff base...head` | Diffs from the merge base. With two dots, commits that reached the base later look like the PR reverts them | Matches the `git diff` manual: `A...B` equals a diff from `git merge-base A B` to B |
| Decisions with ★ and lettered options | Lets me answer in a few characters, as in the lecture's voice-note flow | The decision, not the reading, is my job |
| One name per part, a gloss at first use | Removes the author's private words | A reader who cannot name a part cannot judge a risk |
| Gray only, state by fill or dash | Keeps the page calm and checkable | The checker can enforce it |
| A checker for mechanical holes | Fails on a color with a hue, an outside asset, a changed file whose path the text never contains (a substring match, so `src/a.js.map` also satisfies `src/a.js`), a path above the file layer | It covers what code can cover. Clarity stays with the cold read |
| One file per PR, overwritten | No drifting copies | One place to look |

This is the same lever as [W3 L3 02](../Week3_Lecture_3_AI_Native_Product_development/02_PR_Review_Skill_Blueprint.md): fixed steps go into code, judgment stays with the model.

## 4. Where it connects to my other notes

| Note | What it says | How the system diff relates |
|---|---|---|
| [01 §6](01_PR_Changes_And_R1-R4_Level_Of_Trust.md#6-reading-a-pr-from-broad-to-narrow) | How deep I read by level | The five layers are the depth ladder. The map layer shows whether the PR stayed inside its level |
| [W3 L2 12](../Week3_Lecture_2_SDLC_Development_Environment/12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) | The smallest visual that explains | A light, ad hoc cousin. The system diff has a fixed shape and a checker |
| [W3 L2 13](../Week3_Lecture_2_SDLC_Development_Environment/13_An_Interactive_Review_Page_Lets_The_Human_Judge_A_Change_Before_It_Is_Built.md) | A page for a design-only round, with decisions and a recommendation | Same decision format, used after the build |
| [W3 L2 15](../Week3_Lecture_2_SDLC_Development_Environment/15_One_Map_With_Zoom_Levels_Counts_And_A_Lens_Lets_Me_Move_Between_Levels.md) | One map, zoom levels, counts | Layers are zoom levels. The skill has no counts or lenses |
| [W3 L2 14](../Week3_Lecture_2_SDLC_Development_Environment/14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md), [16](../Week3_Lecture_2_SDLC_Development_Environment/16_Show_Diff_Change_Tools.md) | Ways to show a change. Only a Playwright check can fail a build | The system diff informs me. Its checker fails the page, not the PR |
| [W3 L3 04](../Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) | The feature map | The skill draws its map from the code. Feeding it my feature map is my idea, untested |
| [W3 L2 04](../Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) | Evidence and the gate | Before and after is evidence only if the build produced it, and the skill states "claim only what the code or a run shows" |

## Cautions

- The skill is version 0.3.0, with three commits on one day. It moves fast.
- It has no `disable-model-invocation` line, so a matching request can start it by itself. It writes its report outside the repository, and it runs `git`, `gh` and a headless browser. I run it only with my yes.
- It targets a reader who decides on the PR and may not read code. For a PR I must review line by line, I use the raw diff, because the file layer leaves out lockfile and generated-file hunks.
- Whether the page makes my decisions better or faster is untested.

## Summary

The skill is a worked example of a page built for a stranger, with a script for the checks code can do and a cold read for the rest. I copied it unchanged so I can read it, try it on my repos and borrow its design choices.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The page has five layers: answer, decisions, map, parts, files | **Agrees** | [`SKILL.md`](https://github.com/overment/skills/blob/8c6ea24/skills/system-diff/SKILL.md), read in full | 2026-12-20 |
| 2 | The checker fails on hues, outside assets, changed files whose path the text does not contain (a substring match), paths above the file layer | **Agrees**, read in code. Not run | [`check.mjs`](https://github.com/overment/skills/blob/8c6ea24/skills/system-diff/scripts/check.mjs) | 2026-12-20 |
| 3 | `A...B` diffs from the merge base | **Agrees** | `git diff` manual | 2026-12-20 |
| 4 | The skill is MIT licensed | **Agrees** | [repository](https://github.com/overment/skills), license file | 2026-12-20 |
| 5 | The lecturer opens pages in his browser and replies by voice note | **Lecture-specific** | S03E04 figure 6 | 2026-12-20 |
| 6 | The lecturer's demo page | **Unverified**. Not opened. Verify before presenting | link in the lesson | 2026-12-20 |
| 7 | A cold read finds private words | **Unverified**. The skill gives no measurement | `SKILL.md` | 2026-12-20 |

## Sources

- [overment/skills, `system-diff` at commit 8c6ea24](https://github.com/overment/skills/tree/8c6ea24/skills/system-diff)
- The `git diff` manual, form `<commit>...<commit>`
- Sections 3 (the "why I keep it" column) and 4 are my own reasoning.
