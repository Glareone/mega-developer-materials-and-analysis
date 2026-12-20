# 13. An interactive review page lets me judge a change before it is built

> The page is one HTML file in which an agent shows a design-only round: the rules first, live before-and-after components, my own comments mapped to changes, and the open decisions with a recommendation. It is the middle size between a call tree and a crafted figure.

Related: [14 Five tools compared](14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) · [12 show-me](12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) · [11 anatomy](11_Anatomy_Skill_Draws_An_Idea_As_A_Working_Machine_At_A_High_Cost.md) · [06 PR template and doors](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [04 Done is a claim](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [01 ADRs keep the why](01_ADRs_Keep_The_Why_In_The_Repo.md) · [A lab gives me and the agent a seconds-long loop with s](18_Lab_Interactive_Experiments_Agent-First_Approach.md) · [Try an interactive review page for a change](../notes_for_later_use/2026-12-13-try-an-interactive-review-page-for-a-change-s03e02-note-13.md) · [W3 L4 04 The system-diff skill](../Week3_Lecture_4_Verify_Outcome/04_System_Diff_Skill.md)

Source: one public review page of a settings-screen redesign (round 4, "design only"), hosted on `cloud.overment.com`, last modified 2026-10-22 per its HTTP header. I read its text and its script, not the screenshots. The page is addressed to its product owner, so I keep product details out of this note. Checked 2026-12-13.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Review page | One self-contained HTML file that an agent builds so a person can judge a change | Design review doc, clickable prototype | A deployed feature |
| Design-only round | A round that changes the design and builds nothing | Spec review | A PR |
| Token | A named design value, such as a spacing step or a text role | Design token | An API token |
| Round | One cycle of the person commenting and the agent revising | Iteration | A team |
| Before and after | The earlier state beside the new one, same component and state | Visual diff | A git diff |
| Decision (a/b) | An open choice shown as two live options, with a recommendation | Option comparison | An ADR |

## 1. The problem

A change to something I can see is hard to judge from prose or from code. I need to see the old and the new together, check that my comments were applied, and choose between options without reading a diff. The same need appears when I present changes to others.

## 2. What the page contains

```mermaid
flowchart TD
    R["1 Rules first: spacing and type tables,<br/>written before anything was drawn"] --> L["2 to 8 The components, live,<br/>every state, dark and light"]
    L --> P["Measured proof: the dot alignment"]
    P --> B["9 Before and after:<br/>my screenshots beside live drawings"]
    B --> W["10 What changed:<br/>each of my comments, quoted, then the change"]
    W --> D["11 Decisions: option a or b,<br/>live, with a recommendation"]
    D --> K["12 Kept from the last round"]
    style W fill:#2a7,stroke:#2a7,color:#fff
    style D fill:#d44,stroke:#d44,color:#fff
```

| Feature | What it gives me |
|---|---|
| My comments quoted in "What changed", each with its fix | I check that nothing I said was dropped |
| Rules written before drawing | A change can be tested against a table, not a taste |
| Before is my own screenshot, after is drawn live | The two sides are the same component and state |
| A system, dark and light switch | One page covers both themes |
| A small demo script (a destructive button that arms, then disarms after a timeout) | I feel the interaction, not only see it |
| "Design only; nothing here is built" | I know what I am approving |
| Two independent drafts that critiqued each other, merged | The page names which team gave what and where one disagreed |

## 3. Size and risk

| Item | Value |
|---|---|
| Size | About 900 KB in one file |
| Scripts | One inline script of about 6 KB. The only external script is the host's email-decode helper |
| Interactivity | About 190 buttons and 190 inputs across the demos |
| Dependencies | None to install |

## 4. Where it sits among the visuals

| | Call tree, diff ([note 12](12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md)) | Review page | Crafted figure ([note 11](11_Anatomy_Skill_Draws_An_Idea_As_A_Working_Machine_At_A_High_Cost.md)) |
|---|---|---|---|
| Shows | The shape of code | A visible change, with its decisions | One idea as a machine |
| Effort | Seconds | Hours of agent time per round | Hours |
| Best for | Design talk, logic, PR outline | UI or product changes, presenting changes | A signature figure |
| Interaction | None | Light | Rich |

## 5. My proposals

- **For a one-way UI PR,** the description links a review page with before and after for the main states ([note 06](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md)).
- **For presenting changes,** use the "what changed" mapping: my request quoted, then the change. It answers "did you do what I asked".
- **Treat the page as a claim** ([note 04](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md)). A measured figure on it is the agent's statement until I check it in the real app.
- **Keep the decisions section** and link its final choice into an ADR when the choice is hard to reverse ([note 01](01_ADRs_Keep_The_Why_In_The_Repo.md)).

## Cautions

- **Hosting.** The page is public. For my work, I would publish a review page only on approved storage, and never with business or customer detail.
- A live drawing is the agent's rebuild of the component, which may differ from the real product.
- The page is one example from one person. I have not tested the approach.

## Open questions

- Is the page produced by a skill, a prompt or by hand? The page does not say.
- What is the smallest version that still has "what changed" and a decision list?
- Where would I host a review page at work?

## Summary

An interactive review page shows a change before it is built, maps my comments to changes, and puts open decisions beside live options. It is the middle tier between a call tree and a crafted figure, and it fits UI changes and presentations.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | One file, about 900 KB, one inline script of about 6 KB, no library | **Agrees** | the page, measured | 2026-12-13 |
| 2 | The page is design only and was merged from two drafts | **Agrees** | the page, "Decisions" section | 2026-12-13 |
| 3 | Its figures (spacing, type sizes, dot alignment) are correct | **Unverified**. Agent-made, I did not measure the real product | the page | 2026-12-13 |
| 4 | How the page was made | **Unverified**. Not stated | the page | 2026-12-13 |

## Sources

- The review page named above, and the HTTP headers it was served with.
- Sections 4 and 5 are my own reasoning.
