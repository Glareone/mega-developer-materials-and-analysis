# 12. The show-me skill replaces prose with the smallest visual that makes the point

> `/show-me` tells the agent to explain with pseudocode, call trees, component trees, file trees, Mermaid, diffs or one small HTML page, and to skip the preamble. It is light, it works before code exists, and the same views fit a PR description.

Related: [13 Interactive review page](13_An_Interactive_Review_Page_Lets_The_Human_Judge_A_Change_Before_It_Is_Built.md) · [11 anatomy](11_Anatomy_Skill_Draws_An_Idea_As_A_Working_Machine_At_A_High_Cost.md) · [06 PR template and doors](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [07 CodeRabbit checks](07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md) · [04 Done is a claim](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [01 ADRs keep the why](01_ADRs_Keep_The_Why_In_The_Repo.md) · [CodeRabbit Explain vs GitHub image diff vs Playwright s](14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) · [One map with zoom levels, counts and a lens lets agent ](15_One_Map_With_Zoom_Levels_Counts_And_A_Lens_Lets_Me_Move_Between_Levels.md) · [Tools for showing a change](16_Show_Diff_Change_Tools.md) · [Try an interactive review page for a change](../notes_for_later_use/2026-12-13-try-an-interactive-review-page-for-a-change-s03e02-note-13.md) · [Try show-me for design talks and PR outlines](../notes_for_later_use/2026-12-13-try-show-me-for-design-and-pr-outlines-s03e02-note-12.md) · [Write a state grid and try the three-layer comparison](../notes_for_later_use/2026-12-13-write-a-state-grid-and-try-three-layer-comparison-s03e02-note-14.md) · [W3 L4 04 The system-diff skill](../Week3_Lecture_4_Verify_Outcome/04_System_Diff_Skill.md)

Source: the [show-me blog post](https://www.humanlayer.com/blog/show-me-skill) (Dex, 2026-08-12) and the skill in [humanlayer/skills](https://github.com/humanlayer/skills) (MIT, commit `4d69d20f`, 2026-11-01), read 2026-12-13. The tweet text I did not read. Its title in search results matches the blog post.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| show-me | A skill, run as `/show-me`, that makes the agent explain visually | Visual explanation | A screenshot |
| Code shape | Types, signatures and call stacks, before the code is written | Design sketch | The code |
| Call tree | Runtime calls, indented by depth | Call stack | A stack trace |
| Component tree | UI structure with the state and module boundaries that matter | Component hierarchy | A DOM tree |
| Mermaid | Diagrams written as text and drawn by the viewer | | A chart tool |
| Diff block | A `diff` code block showing what changes in a shape that already exists | | A Git diff |
| visual-pr | A sibling skill that puts these views in a PR description | PR outline | A review bot |

## 1. The problem

Agents answer with long prose: restate, bullets, summary. It is hard to check. I want to see how the application works, and what I am trying to control, without reading a wall of text.

## 2. What the skill says

The whole skill is 3.3 KB. It sets two rules, "skip the preamble and keep prose brief" and "pick the smallest view that makes the key point clear".

| Topic | View |
|---|---|
| Logic or an algorithm | Pseudocode |
| Runtime control flow | Call tree |
| UI structure | Component tree with state and boundaries |
| File responsibility, a broad refactor | Shallow file tree |
| Interaction, data flow | Mermaid, mostly sequence and state diagrams |
| A change to an existing shape | `diff` block |
| A new shape | The whole block |
| A dense visual or layout | One focused HTML file, opened for me |

```mermaid
flowchart LR
    Q["My question"] --> C{"What is the point?"}
    C -->|"logic"| A["Pseudocode"]
    C -->|"flow"| B["Call tree or Mermaid"]
    C -->|"structure"| D["Component or file tree"]
    C -->|"a change"| E["Diff block"]
    C -->|"too dense"| H["One HTML page"]
```

## 3. Where it helps me

| Use | Why | Related |
|---|---|---|
| Design before code | The post says to discuss "types, signatures, call stacks" before agents write | [note 09](09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) |
| Reviewing a large diff | The same views show where to dig | [note 06](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) |
| The PR description | The `visual-pr` skill makes a "change outline" from these views: one-sentence why, one to three special notes, then the outline | [note 07](07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md) |
| What I control | A call tree names the places a rule must hold | [note 05](05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) |

## 4. My adaptation

| Skill says | Repo rule | What I do |
|---|---|---|
| File and call trees drawn with text characters | Diagrams in notes are Mermaid only, with no folder-tree drawings | In notes, I use Mermaid. In chat, trees are fine |
| Opens an HTML file with a shell command | No execution without my yes | I approve `open` once, per file |
| `disable-model-invocation: true` | | I type `/show-me`. The agent does not start it |

## Cautions

- **A picture can mislead.** A call tree the agent drew from memory may be wrong. A commenter on the tweet is said to have asked for a diff humans can reject. I did not read the tweet, so verify before presenting. I verify the tree against code.
- **Adoption numbers** (11k installs, 2.5k stars) come from a secondary report, so I do not use them.
- It guides output format. It does not make the agent right.

## Open questions

- Would my agents' PR descriptions pass the CodeRabbit checks of [note 07](07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md) with this outline?
- Is the outline a default in my PR template, or only for one-way PRs?
- Should I install it, or copy its 3.3 KB into my own skill?

## Summary

`/show-me` is a short, cheap skill that turns the agent's answer into the smallest useful view. I plan to try it for design talks and PR outlines, with Mermaid in notes.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Views: pseudocode, call tree, component tree, file tree, Mermaid, diff, HTML | **Agrees** | [SKILL.md](https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md) | 2026-12-13 |
| 2 | Author and licence | **Agrees**: HumanLayer, MIT, version 1.0.1 | [plugin.json](https://github.com/humanlayer/skills/blob/main/plugins/show-me/.claude-plugin/plugin.json) | 2026-12-13 |
| 3 | It is meant for program design and diff exploration | **Agrees** | [blog post](https://www.humanlayer.com/blog/show-me-skill) | 2026-12-13 |
| 4 | `visual-pr` builds PR descriptions with these views | **Agrees** | [visual-pr SKILL.md](https://github.com/humanlayer/skills/blob/main/plugins/visual-pr/skills/visual-pr/SKILL.md) | 2026-12-13 |
| 5 | 11k installs, 2.5k stars | **Unverified** | search summary | 2026-12-13 |
| 6 | The tweet's content | **Unverified**. Not read | [the tweet](https://x.com/dexhorthy/status/2087569590268391897) | 2026-12-13 |

## Sources

- [humanlayer/skills](https://github.com/humanlayer/skills), [show-me blog post](https://www.humanlayer.com/blog/show-me-skill)
- Sections 3 and 4 are my own reasoning. Not installed, not run.
