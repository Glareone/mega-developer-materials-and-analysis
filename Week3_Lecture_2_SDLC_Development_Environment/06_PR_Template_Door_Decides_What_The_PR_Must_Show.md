# 6. The PR template asks for the door, and a one-way door must show more

> Every PR states its intent, its door (two-way or one-way) and its cleanup. A two-way PR ships and changes if wrong. A one-way PR must show why, the way back or why none, and a second look. CodeRabbit can check the description against that rule, and GitHub decides whether the check blocks the merge.

Related: [07 CodeRabbit configuration](07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md) · [05 Enforcement has levels](05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) · [04 "Done" is a claim](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [01 ADRs keep the why](01_ADRs_Keep_The_Why_In_The_Repo.md) · [02 AGENTS.md is a map](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) · [Week 3, L1: 04 PR quality starts in the ticket](../Week3_Lecture_1_Product_Engineering/04_PR_Quality_Starts_In_The_Ticket.md) · [grill-with-docs interviews the plan and writes the glos](08_Grill_With_Docs_Interviews_The_Plan_And_Writes_The_Docs.md) · [Principles and structure keep agents on course, and ADR](09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) · [The show-me skill replaces prose with the smallest visu](12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) · [An interactive review page lets me judge a change befor](13_An_Interactive_Review_Page_Lets_The_Human_Judge_A_Change_Before_It_Is_Built.md) · [CodeRabbit Explain vs GitHub image diff vs Playwright s](14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) · [Review the CodeRabbit checks for description, evidence ](../notes_for_later_use/2026-12-13-review-coderabbit-checks-for-description-evidence-risk-s03e02-note-07.md) · [W3 L4 01 Evidence matches the risk](../Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md) · [W3 L4 03 AI Working Guide levels and the confidence curve](../Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md) · [W3 L5 02 Weekly deletion run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md) · [W3 L5 09 Where the lesson goes](../Week3_Lecture_5_Product_That_Learns_After_Release/09_Every_Activity_Ends_With_Where_Did_The_Lesson_Go.md)

Source: the lecturer's slide "The PR template is the intent contract" (11/12, his repo `kentcdodds/kody`), the CodeRabbit pre-merge-check docs, and the pages in Sources. Checked 2026-12-13.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| PR template | A Markdown file that pre-fills every new pull request's body, here in `.github/` | Pull request template | A review checklist |
| Two-way door | A change that is cheap to reverse: ship it and change it if wrong | Type 2 decision | A small change. A small change can still be one-way |
| One-way door | A change that is expensive to undo: stored shapes, public contracts, deleted user data | Type 1 decision | A big change |
| Cleanup | Whether an old lane is left behind: `none`, `needed`, `done` | Leftover removal | Refactoring |
| Pre-merge check | A rule CodeRabbit evaluates on the PR before merge | Merge gate | A CI test |
| Check Run | A named result a tool reports on a commit in GitHub | Status check | A review comment |
| Description sufficiency | Whether the PR description holds what the rule asks for | Description check | Whether the code is right |

## 1. The problem

A reviewer's time is limited. A PR that cannot be undone needs more of it than one that can. How does the PR say which it is, and what must it then contain?

## 2. The lecturer's template

![The lecturer's PR template](img/pr-template-intent-contract-slide.png)

```mermaid
flowchart TD
    I["Intent<br/>what it is for, not how it works"] --> D{"Door"}
    D -->|"two-way"| T["Cheap to reverse:<br/>ship and change if wrong"]
    D -->|"one-way"| O["Expensive to undo:<br/>stored shapes, public contracts,<br/>deleted user data.<br/>Spend the review here"]
    T --> C{"Cleanup"}
    O --> C
    C -->|none| N["No leftover old lane"]
    C -->|needed| W["Fill in: What to delete"]
    C -->|done| X["Leftovers removed in this PR"]
    N --> Y["Why, then Summary"]
    W --> Y
    X --> Y
    style O fill:#d44,stroke:#d44,color:#fff
    style T fill:#2a7,stroke:#2a7,color:#fff
```

- **Important:** Intent, Door and Cleanup are on every PR, and Door and Cleanup are two of his principles (`two-way-doors.md`, `cleanup.md`, see [note 02](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md)). The example PR #3018 is filled in with Door: two-way and Cleanup: none.
- **Not important:** the webcam. Lines 26 to 45 of the 45-line file are not visible, so I do not describe them.

## 3. What each door adds to the PR

My proposal, built on the slide and on notes 01 and 04.

| | Two-way door | One-way door |
|---|---|---|
| Intent | Required | Required |
| Why and summary | A few lines | Required, with the options I rejected |
| Evidence | Pass-or-fail check output ([note 04](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md)) | The same, plus the check of the migration or the contract |
| The way back | Revert the PR | The rollback steps, or the reason there is none |
| Data and users | Not affected | What is stored, changed or deleted, and for whom |
| Decision record | None | Link to an ADR ([note 01](01_ADRs_Keep_The_Why_In_The_Repo.md)) |
| Review | One reviewer | A second reviewer, and a human confirms. AUTH, authorization or PROD is always one-way here |
| Merge | Normal gate | Normal gate, plus the confirmation |

**Who sets the door:** the agent proposes, a human confirms. A wrong "two-way" label is the failure to watch for.

## 4. Where the idea comes from

- **Type 1 and Type 2 decisions:** the one-way and two-way door idea is Jeff Bezos's, from his 2015 letter to Amazon shareholders (search summary, verify the quote against the letter on Amazon's investor site).
- **AWS Builders Library:** Amazon tries to avoid one-way doors, and its rollback-safety article describes two-phase deployments, where every server is verified to read the new format before the second phase (search summary, verify before presenting).
- **Google's CL description guide:** the first line says what the change does, the body says why (search summary, verify before presenting).

## 5. Letting CodeRabbit check the description

| Job | How |
|---|---|
| Show the rule | The PR template pre-fills the body. A path instruction can point to the principle pages |
| Check sufficiency | A custom pre-merge check reads the PR title, description and linked issues |
| Decide strength | `mode: warning` reports, `mode: error` can block when paired with automatic approvals. The docs advise starting in warning mode |
| Make GitHub enforce it | A directory check with `report: platform` publishes a GitHub Check Run. GitHub repository rules decide whether it is required before merge |

- **Where it lives:** a Markdown file in `.coderabbit/pre-merge-checks/`, settings in front matter, instructions in the body (up to 10,000 characters).
- **Configuration version matters:** the built-in description check, which verifies the description against the template, exists in version 2. Version 3 disables the built-in checks, so I write the rule as a custom check.
- **Plan:** custom checks are on Team and above, and public non-trial repositories on Essentials get up to 10. Verify the current limits.

A first draft of the check body, as plain text to paste:

```text
Pass when the description has Intent, Door (two-way or one-way) and Cleanup.
If Door is one-way, it must also have: why this shape and the options rejected,
the rollback steps or the reason there is none, what data or users are affected,
and a link to an ADR. Fail otherwise and name what is missing.
```

## 6. How strong this is

- On the ladder of [note 05](05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md), a warning is a guide. It reaches L5 only when the Check Run is a required check in the GitHub rules.
- A natural-language check can be wrong. Note 04's study found model judges weak at spotting false success, a different task, so I do not assume this one is exact. For one-way doors a human review stays.

## Cautions

- The check judges the description, not the code.
- The agent can write a convincing description for a change that is not what it says. Evidence per [note 04](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) is the counterweight.

## Open questions

- Is my CodeRabbit configuration version 2 or 3, and which plan?
- Should a one-way label also add a required reviewer? I could not verify that GitHub rules can key on a label.

## Summary

The door names how expensive a PR is to undo. A one-way door adds why, the way back, affected data and an ADR, and a human confirms. CodeRabbit checks the description, and GitHub rules decide whether it blocks.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The template asks for Intent, Door, Cleanup, Why, Summary | **Lecture-specific**, read from the slide. Lines 26 to 45 unseen | `img/pr-template-intent-contract-slide.png` | 2026-12-13 |
| 2 | One-way and two-way doors come from Bezos's 2015 letter | **Agrees**, search summary. Verify the quote | Amazon 2015 shareholder letter, not linked because I have not read it | 2026-12-13 |
| 3 | AWS avoids one-way doors and uses two-phase deployments | **Unverified**. Search summary. Verify before presenting | [AWS Builders Library](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments) | 2026-12-13 |
| 4 | Google: first line says what, body says why | **Unverified**. Search summary | [Google eng-practices](https://google.github.io/eng-practices/review/developer/cl-descriptions.html) | 2026-12-13 |
| 5 | The built-in description check verifies against the Git platform's template (version 2) | **Agrees** | [CodeRabbit pre-merge checks](https://docs.coderabbit.ai/pr-reviews/pre-merge-checks.md) | 2026-12-13 |
| 6 | Version 3 disables built-in checks, custom checks live in `.coderabbit/pre-merge-checks/` | **Agrees** | same page, [custom checks](https://docs.coderabbit.ai/pr-reviews/custom-checks.md) | 2026-12-13 |
| 7 | A custom check reads the PR title, description and linked issues, read-only | **Agrees** | [custom checks](https://docs.coderabbit.ai/pr-reviews/custom-checks.md) | 2026-12-13 |
| 8 | Modes `off`, `warning`, `error`. `report: platform` gives a Check Run, GitHub rules decide if it is required | **Agrees** | [pre-merge checks](https://docs.coderabbit.ai/pr-reviews/pre-merge-checks.md) | 2026-12-13 |
| 9 | Custom checks need Team and above | **Agrees** on the page text. Verify the current plan | same page | 2026-12-13 |
| 10 | The door table in section 3 | **My own proposal** | none | 2026-12-13 |

## Sources

- [CodeRabbit pre-merge checks](https://docs.coderabbit.ai/pr-reviews/pre-merge-checks.md) and [custom checks](https://docs.coderabbit.ai/pr-reviews/custom-checks.md), read in part
- The lecturer's slide, copied to `img/pr-template-intent-contract-slide.png`
- Bezos, AWS and Google claims from search summaries, not read
- Sections 3 and 6 are my own reasoning.
