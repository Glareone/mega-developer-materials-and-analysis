# Review the CodeRabbit checks for description, evidence and risk

Date: 2026-12-13
Topic: Which CodeRabbit settings make a PR's description, evidence and door label reliable, and how I switch them on in steps
Lecture: S03E02 Translating intent into agent work, part "PR template and doors"

Related: [S03E02 07 CodeRabbit checks the description](../Week3_Lecture_2_SDLC_Development_Environment/07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md) · [S03E02 06 The PR template asks for the door](../Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [S03E02 04 Done is a claim](../Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [Reminders index](README.md)

I want to come back to this, review the first configuration in note 07, and decide what to try on a real repository. What CodeRabbit recommends, in short:

- **Start every check in `warning` mode.** Count false results, then move the ones I trust to `error`.
- **Check the description.** Turn on the built-in description check. Add a title rule.
- **Check evidence.** One custom check: each acceptance criterion has a command with output, a screenshot or a trace link. CI still proves the run.
- **Check the door.** A custom check "Door matches the diff": a two-way label on a diff that changes stored data, a public contract, deletes data or touches AUTH, authorization or PROD fails.
- **Label and rate.** `labeling_instructions` with `auto_apply_labels` for the two door labels, `merge_risk_instructions` for what makes a PR risky here, `estimate_code_review_effort` for the review effort.
- **Limit the approval.** `auto_approvals.max_merge_risk` withholds CodeRabbit's approval above a risk level, so a human reviews high-risk PRs.
- **Optionally gate on its own comments.** A severity-gate custom check fails while a Critical or Major comment has no confirmed fix.
- **Keep a human on one-way doors.** AUTH, authorization and PROD always get a named person.

```mermaid
flowchart LR
    W["All checks in warning mode"] --> M["Measure false results<br/>on ten past PRs"]
    M --> E["Move trusted checks to error"]
    E --> L["Set the risk limit"]
    L --> H["Human on every one-way door"]
    style H fill:#d44,stroke:#d44,color:#fff
```

Where the topic already appears:

| Where | What it holds |
|---|---|
| [S03E02 07](../Week3_Lecture_2_SDLC_Development_Environment/07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md) | The settings, a first configuration, review depth by class of PR |
| [S03E02 06](../Week3_Lecture_2_SDLC_Development_Environment/06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) | The lecturer's PR template and what each door adds |
| [S03E02 05](../Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) | Why a warning is a guide and a required check is a gate |

Open: whether my work account is on the plan that has custom checks, whether GitHub counts CodeRabbit's approval toward a required approval, and whether the risk rating matches my own on ten past PRs.
