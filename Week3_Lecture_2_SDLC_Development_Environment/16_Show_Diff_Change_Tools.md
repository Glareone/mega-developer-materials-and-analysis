# 16. Tools for showing a change: some are proven for years, some are months old

> For each way of showing a change (diff, image, state grid, screenshot, call tree) I compare the tool, what it proves, and how old it is. I adopt the proven ones now, pilot one fresh one, and review the rest on a date.

Related: [14 Five tools compared](14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) · [12 show-me](12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) · [11 anatomy](11_Anatomy_Skill_Draws_An_Idea_As_A_Working_Machine_At_A_High_Cost.md) · [04 Done is a claim](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [Review the change-visualization tools on 2027-01-13](../notes_for_later_use/2026-12-13-review-visualization-tools-on-2027-01-13-s03e02-note-16.md) · [W3 L4 04 The system-diff skill](../Week3_Lecture_4_Verify_Outcome/04_System_Diff_Skill.md)

Source: GitHub repository data read on 2026-12-13 (creation date, last push, stars, licence), the tool pages and docs read in notes 11, 12 and 14, a 2011 GitHub blog result. Age is my measure of maturity. It is not a quality score.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Proven | In use for years, with an active maintainer and documented behaviour | Mature | Best |
| Fresh | Months old, with few independent reports | Early | Bad |
| Evidence | An output I can check without trusting the agent | Proof | A claim |
| Pilot | A small, time-boxed try with a review date | Spike | Adoption |
| Layer | Logic, screen or component states, see [note 14](14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) | | A software layer |
| Visual regression test | A test that compares a new screenshot with a stored one | Snapshot test | A unit test |

## 1. The problem

Several tools claim to make a change visible. Which ones will still be there in a year, which give evidence and not decoration, and which should I only watch?

## 2. How old is each one

| Tool | Created | Last activity | Stars | Licence | Read as |
|---|---|---|---|---|---|
| [Mermaid](https://github.com/mermaid-js/mermaid) | 2014-11 | 2026-12-13 | 91k | MIT | Proven |
| [Storybook](https://github.com/storybookjs/storybook) | 2016-03 | 2026-12-13 | 92k | MIT | Proven |
| [Playwright](https://github.com/microsoft/playwright) | 2019-11 | 2026-12-12 | 102k | Apache-2.0 | Proven. Release v1.66.0 on 2026-12-10 |
| GitHub image diff (2-up, swipe, onion skin) | 2011 | current docs | | | Proven. A GitHub blog post on image view modes is dated 2011-03-21 |
| [humanlayer/skills](https://github.com/humanlayer/skills) (`show-me`, `visual-pr`) | 2026-03 | 2026-11-01 | 6k | MIT | Fresh. Blog post 2026-08-12 |
| [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | 2026-10 | 2026-10-18 | 31k | MIT | Fresh. Two months old |
| CodeRabbit Explain | not found | docs current | | commercial | Fresh or unknown. Its docs describe a layer-by-layer walkthrough. I did not find a release date |

Stars measure attention. A 31k-star skill that is two months old has had little time to fail.

## 3. What each one proves

| Layer | Tool | What it proves | What it does not |
|---|---|---|---|
| Logic | Call tree or pseudocode (`show-me`) | The agent and I agree on the intended shape | That the code does it |
| Diff | CodeRabbit Explain, GitHub | What changed, by code entity or by line | Whether it is correct |
| Screen | Playwright `toHaveScreenshot` | The pixels equal the stored baseline within a tolerance | That the baseline is right |
| Screen | GitHub image diff | A person sees a shift between two images | Anything, without a person |
| Component states | Storybook stories | Each state renders, and a `play` function can act on it | That every state is listed |
| One idea | anatomy | A concept is drawn as a machine | Anything about my code |

Only Playwright and Storybook can fail a build. The others are views for a person.

## 4. Recommendations

| Decision | What | Why |
|---|---|---|
| Adopt now | Mermaid, GitHub image diff, my `explainer` skill. CodeRabbit Explain, which I already use, if my plan has it | Proven or already in my setup, with no install |
| Adopt at work | Playwright screenshot baselines on key screens | Proven, and Playwright already runs there. It gives evidence |
| Pilot | `show-me`, or my own three-line version that outputs Mermaid, on one design talk and one PR outline | Cheap at 3.3 KB, and fresh |
| Watch | `visual-pr`, anatomy | Fresh, one source each, or a heavy toolchain |
| Only if needed | Storybook | Needs a component library |

Nothing here is installed. Each step needs my yes, with the exact command, what it changes and how to undo it.

## 5. What I review when I come back

| Review on | Question | Where to look |
|---|---|---|
| 2027-01-13 | Did `show-me` improve one design talk and one PR outline, against a plain call tree? | the pilot output |
| 2027-01-13 | Does my PR description pass the CodeRabbit checks with the outline? | [note 07](07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md) |
| 2027-01-13 | Is there a release date for CodeRabbit Explain, and is it on my plan? | the CodeRabbit changelog |
| 2027-03-13 | Is `show-me` still maintained, and is `visual-pr` used by others? | repository activity |
| At work | Which screens have stable baselines, and who accepts a changed baseline? | Playwright config |

## Cautions

- Age is a weak signal. A young tool from a maintainer I trust can beat an old, abandoned one, and I measured only age and activity.
- Stars on a fresh skill may reflect a launch. I did not verify the numbers in secondary reports.
- A screenshot test fails for fonts and animation. It needs masks, tolerances and a stable environment.
- A view is a claim until I check it ([note 04](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md)).

## Open questions

- Is CodeRabbit Explain on my plan, and since when has it existed?
- When does a fresh tool move to proven for me: a date, a number of uses or an outside report?
- Who at work accepts a changed baseline?

## Summary

The proven set is Mermaid, GitHub image diff, Playwright and Storybook. The fresh set is `show-me`, `visual-pr`, anatomy and, as far as I know, CodeRabbit Explain. I adopt the first set where it gives evidence, pilot one fresh tool, and review the rest on dates.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Creation dates, activity, stars and licences in section 2 | **Agrees** | GitHub API, read 2026-12-13 | 2026-12-13 |
| 2 | GitHub image modes date from 2011 | **Agrees** with the blog title and date in search results. The post itself I did not open | [GitHub blog](https://github.blog/2011-03-21-behold-image-view-modes/) | 2026-12-13 |
| 3 | Playwright and Storybook features in section 3 | **Agrees** | Context7, see [note 14](14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) | 2026-12-13 |
| 4 | CodeRabbit Explain is new | **Unverified**. No release date found | [CodeRabbit docs](https://docs.coderabbit.ai/change-stack/reading-diffs) | 2026-12-13 |
| 5 | "Proven" and "fresh" labels | **My own judgement** from age and activity | none | 2026-12-13 |

## Sources

- GitHub repository data for the five repositories above, the notes linked at the top
- Sections 3 to 5 are my own reasoning.
