# 14. CodeRabbit Explain vs GitHub image diff vs Playwright screenshots vs Mermaid vs show-me: which tool shows which part of a change

> I compare five ways to show a change to a person or an agent: CodeRabbit Explain, GitHub's image diff, Playwright's `toHaveScreenshot`, a pair of Mermaid diagrams, and the `show-me` skill. Each answers a different question. Only Playwright can fail a build.

Related: [16 Show diff change tools](16_Show_Diff_Change_Tools.md) · [12 show-me](12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) · [15 One map with zoom levels](15_One_Map_With_Zoom_Levels_Counts_And_A_Lens_Lets_Me_Move_Between_Levels.md) · [06 PR template and doors](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [07 CodeRabbit checks](07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md) · [04 Done is a claim](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [An interactive review page lets me judge a change befor](13_An_Interactive_Review_Page_Lets_The_Human_Judge_A_Change_Before_It_Is_Built.md) · [AI Factory & Code Lenses](17_AI_Factory_And_Code_Lenses.md) · [A lab gives me and the agent a seconds-long loop with s](18_Lab_Interactive_Experiments_Agent-First_Approach.md) · [The agent verifies the job](21_Agent_Verifies_Browserbase_AgentComputer.md) · [Review the change-visualization tools on 2027-01-13](../notes_for_later_use/2026-12-13-review-visualization-tools-on-2027-01-13-s03e02-note-16.md) · [Write a state grid and try the three-layer comparison](../notes_for_later_use/2026-12-13-write-a-state-grid-and-try-three-layer-comparison-s03e02-note-14.md)

Source: the documents in the table "Materials I checked". Checked 2026-12-13. I installed and ran none of the tools.

## What this note is about

I want to show a change before it is built and again when it is reviewed: what I have, what I want, and whether the two agree. This note answers one question: **for each part of a change, which of five tools shows it, and what does that tool prove?** It compares function. Age, adoption and the install order are in [note 16](16_Show_Diff_Change_Tools.md).

## What I compare

| Criterion | Why it matters |
|---|---|
| Layer it covers | Logic, screen or code diff |
| Question it answers | The question in the figures below |
| Input and output | What I give it, what I get |
| Who judges | A person, or a machine |
| Can fail a build | Whether it gives evidence or only a view |
| Setup | What I must add |

## Materials I checked

| Material | Used for | How I read it |
|---|---|---|
| Two figures I saved (below) | The questions and the three layers | Viewed |
| [CodeRabbit, Read changes](https://docs.coderabbit.ai/change-stack/reading-diffs) | Explain: semantic diff, image modes | Page text |
| [GitHub, non-code files](https://docs.github.com/en/repositories/working-with-files/using-files/working-with-non-code-files) | Image diff modes, rendered and source view | Page text |
| [GitHub, creating diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) | Where Mermaid renders | Page text |
| Playwright docs through Context7 (`/microsoft/playwright`) | `toHaveScreenshot`, `threshold`, `maxDiffPixels`, `-u` | Context7 |
| Mermaid docs through Context7 (`/mermaid-js/mermaid`) | `classDef` styling of nodes | Context7 |
| [`show-me` skill and blog post](12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) | The views and their questions | Skill file, blog text |

## The two figures

![Wall of text on the left, six views on the right, each with the question it answers](img/changes-visualization-views-by-question.png)

Six small views replace a wall of text. Each answers one question: where does it live (file tree), what should it do (pseudocode), what exactly changes (diff), what runs in what order (call tree), how will it look (UI sketch), how do the parts connect (flow). The rule: pick the smallest view that makes the point clear.

![Now on the left and proposed on the right for back-end logic, a screenshot and design-system components](img/changes-visualization-now-and-proposed.png)

The same change is shown at three layers, with red for what is new: the logic (does the flow handle the case), the screen (does it fit) and the component states (is every state covered). In the figure the "now" grid has an empty dashed slot, and the proposal fills it. A missing state shows up as an empty slot.

## Head to head

| | CodeRabbit Explain | GitHub image diff | Playwright `toHaveScreenshot` | Mermaid, now and proposed | `show-me` skill |
|---|---|---|---|---|---|
| Layer | Code diff | Screen | Screen | Logic, flow | Logic, structure |
| Question | What exactly changes? | Did the picture move? | Does the screen equal the baseline? | How do the parts connect? | Where, what, in what order? |
| Input | A pull request | Two image files in a PR | A page and a stored baseline | Two diagrams I or the agent write | A conversation |
| Output | Diff by code entity or line, split or unified | 2-up, swipe or onion skin | Pass, or fail with a diff image | Two rendered diagrams | Pseudocode, trees, Mermaid, diff, an HTML page |
| Who judges | A person | A person | A machine, then a person | A person | A person |
| Fails a build | No | No | Yes | No | No |
| Setup | Already in my setup, if my plan has it | None | A test, a baseline, a stable environment | None | A skill |

## Using Mermaid as a diff

Mermaid has no diff feature. I draw the diagram twice and style what is new with `classDef`, which Mermaid documents as the way to style nodes. GitHub renders Mermaid in Markdown files, issues, pull requests and wikis.

```mermaid
flowchart LR
    S["saveKey"] --> C["check the key with the provider"]
    C -->|refused| P["show the problem, keep the field open"]
    C -->|accepted| T["store the key, show it masked"]
    classDef new fill:#d44,stroke:#d44,color:#fff
    class C,P new
```

The red nodes are the proposal. The "now" diagram would hold only `saveKey` and the store step.

## Which one for which part

| I need to show | Use | Then |
|---|---|---|
| Intended logic before code exists | `show-me`, or Mermaid | Agree on the shape |
| What changed in the code | CodeRabbit Explain | Read by entity, then by line |
| A screen changed | GitHub image diff in the PR | A person looks |
| A screen must not change | Playwright baseline | A failed run blocks the merge only when the test runs in CI and the repository requires that status check |
| A state is missing | A state grid, written by hand | Look for the empty slot |

## Cautions

- Pixel diffs flag noise, such as fonts and animation. I need masks, tolerances and a stable environment.
- `-u` accepts whatever the page shows. A person reviews a changed baseline.
- A drawn view is a claim until I check it against code ([note 04](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md)).
- Storybook holds component states as stories. I left it out of this comparison and put it in [note 16](16_Show_Diff_Change_Tools.md).

## Open questions

- Does CodeRabbit's semantic diff cover the languages I use at work?
- Is Mermaid drawn inside a GitHub diff view? The docs I read do not say.
- Which one screen at work gets a baseline first?

## Summary

Use `show-me` or Mermaid before the code, CodeRabbit Explain for the code diff, GitHub's image diff for a screen a person checks, and Playwright when the screen must not change. Only Playwright gives evidence that can fail a build.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Explain offers semantic and line diffs, split and unified, and side-by-side, onion-skin and swipe image comparison | **Agrees** | CodeRabbit docs above | 2026-12-13 |
| 2 | GitHub compares images in 2-up (default), swipe and onion skin, and shows rendered and source views of prose | **Agrees** | GitHub docs above | 2026-12-13 |
| 3 | GitHub renders Mermaid in Markdown files, issues, pull requests and wikis | **Agrees** | GitHub docs, creating diagrams | 2026-12-13 |
| 4 | `toHaveScreenshot` has `threshold` (default 0.2), `maxDiffPixels` and `-u`. A new snapshot makes the first run fail | **Agrees** | Context7, Playwright | 2026-12-13 |
| 5 | Mermaid styles nodes with `classDef` | **Agrees** | Context7, Mermaid | 2026-12-13 |
| 6 | Mermaid is drawn inside a GitHub diff view | **Unverified** | GitHub docs | 2026-12-13 |
| 7 | The `show-me` views and the install command | **Agrees** on the views. The command is **unverified** | [note 12](12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) | 2026-12-13 |

## Sources

- The documents in "Materials I checked"
- The table "Which one for which part" is my own reasoning.
