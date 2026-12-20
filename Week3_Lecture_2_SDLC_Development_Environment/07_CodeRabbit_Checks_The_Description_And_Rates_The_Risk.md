# 7. CodeRabbit checks the description and rates the risk, and a human decides the one-way door

> I propose to configure CodeRabbit to check that the description is sufficient, that evidence is shown, and that the door label matches the diff, and to rate merge risk and review effort. The checked-in `.coderabbit.yaml` does not have these checks yet. Once set, they would route the review. They do not replace a human on a one-way door or the CI that proves the code works.

Related: [06 PR template and doors](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [05 Enforcement has levels](05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) · [04 "Done" is a claim](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [Week 3, L1: 04 PR quality starts in the ticket](../Week3_Lecture_1_Product_Engineering/04_PR_Quality_Starts_In_The_Ticket.md) · [W3L3 03 Several reviewers find different things, up to a p](../Week3_Lecture_3_AI_Native_Product_development/03_Several_Reviewers_Find_Different_Things_Up_To_A_Point.md) · [The show-me skill replaces prose with the smallest visu](12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) · [CodeRabbit Explain vs GitHub image diff vs Playwright s](14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) · [Review the CodeRabbit checks for description, evidence ](../notes_for_later_use/2026-12-13-review-coderabbit-checks-for-description-evidence-risk-s03e02-note-07.md)

Source: the CodeRabbit configuration schema (version 2) and its pre-merge-check and custom-check docs. My repository's `.coderabbit.yaml` uses the version 2 schema. Checked 2026-12-13.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Pre-merge check | A rule CodeRabbit evaluates on the PR. Result: passed, failed or inconclusive | Merge gate | A CI test |
| Custom check | A pre-merge check I write in natural language, with pass-or-fail criteria | Policy check | The built-in description check |
| Mode | `off`, `warning` or `error` for a check | Severity | The review profile |
| Merge risk | A rating from minimal to critical that CodeRabbit gives a PR, guided by my instructions | Risk score | My door label |
| Auto approval | CodeRabbit approves when threads are resolved, checks pass and risk limits hold | Bot approval | A human approval |
| Review effort | CodeRabbit's estimate of how hard the PR is to review, shown in the walkthrough | Review size | The merge risk |
| Walkthrough | CodeRabbit's summary comment on the PR | PR summary | The PR description |
| Labeling instruction | A label and the rule for when to suggest it | Auto-label rule | A GitHub label itself |

## 1. The problem

I want CodeRabbit to judge three things on every PR: is the description good enough, is evidence shown, and how risky is the change. A one-way PR must get a closer look.

## 2. Four jobs, four settings

```mermaid
flowchart LR
    PR["PR opened"] --> A["1 Description<br/>pre_merge_checks.description"]
    PR --> B["2 Evidence<br/>custom check"]
    PR --> C["3 Door and risk<br/>labels, merge risk, effort,<br/>door-matches-diff check"]
    A --> G["Walkthrough and checks"]
    B --> G
    C --> G
    G --> D{"Risk limit and<br/>checks pass?"}
    D -->|yes| AP["CodeRabbit may approve"]
    D -->|no| H["Human review required"]
    style C fill:#d44,stroke:#d44,color:#fff
    style H fill:#2a7,stroke:#2a7,color:#fff
```

| Job | Setting in `.coderabbit.yaml` (version 2) | What it does |
|---|---|---|
| Description quality | `reviews.pre_merge_checks.description.mode` | Built-in check that the description follows best practices |
| Title | `pre_merge_checks.title` with `requirements` | Validates the title against my text |
| Linked work | `pre_merge_checks.issue_assessment`, `assess_linked_issues` | Does the PR address the linked issue |
| Evidence and door rules | `pre_merge_checks.custom_checks` | Name up to 50 characters, instructions up to 10,000, per-check mode |
| Door label | `labeling_instructions` with `auto_apply_labels` | Suggest only my labels, with the rule for each (up to 3,000 characters) |
| Effort | `estimate_code_review_effort` | Adds the estimate to the walkthrough |
| Risk | `merge_risk_instructions` (up to 32,000 characters) | What makes a PR more or less risky here |
| Security risk | `security_risk_instructions` | Facts about my system, such as what is internet-facing. Advanced plan |
| Who reviews | `suggested_reviewers_instructions` | Map reviewers to PR scenarios |
| Approval limit | `auto_approvals.max_merge_risk` | No automatic approval above this risk |

## 3. A first configuration to test

My proposal, in warning mode first (the docs advise it):

```yaml
reviews:
  estimate_code_review_effort: true
  auto_apply_labels: true
  labeling_instructions:
    - label: "door:one-way"
      instructions: "Apply when the change alters stored data shapes, public API or event contracts, deletes user data, or touches AUTH, authorization or PROD."
    - label: "door:two-way"
      instructions: "Apply when the change can be reverted by reverting the PR."
  merge_risk_instructions: "Schema migrations, public contracts, AUTH, authorization and production configuration are high risk. Docs-only and test-only changes are low risk."
  pre_merge_checks:
    description:
      mode: "warning"
    custom_checks:
      - name: "Door matches the diff"
        mode: "warning"
        instructions: "Fail if the description says Door: two-way but the diff changes a stored data shape, a public contract, deletes data, or touches AUTH, authorization or PROD. Fail if Door is one-way and the description lacks why, the rollback steps or the reason there is none, the data affected, and an ADR link."
      - name: "Evidence in the description"
        mode: "warning"
        instructions: "Fail if the description lacks, for each acceptance criterion, a command with its output, a screenshot or a trace link. Fail if a UI change has no before and after screenshot."
  auto_approvals:
    max_merge_risk: "moderate"
```

I would run each check on a test PR before enabling it. `auto_approvals.enabled` must also be on for `error` mode and the risk limit to bite, which is my reading of the schema text.

## 4. Review depth by class of PR

| PR class | CodeRabbit | Human |
|---|---|---|
| Docs-only or test-only, two-way, low risk | Review, may approve | Skim |
| Two-way code change, moderate risk | Review, may approve | Normal review |
| One-way door, high risk | Approval withheld by the risk limit | Second reviewer, ADR read, I confirm |
| AUTH, authorization or PROD | Never decides | Always a named person (R4 in my AI Working Guide) |

## 5. What this can and cannot see

- **It reads** the changed files, the PR title and description, linked issues, review discussion and its own comments with severity and resolution status.
- **A severity gate is possible:** the docs show a custom check that fails while a Critical or Major comment lacks a confirmed code fix.
- **It cannot prove the evidence is true.** It checks that evidence is present and well formed. CI required checks prove the run ([note 04](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md)).
- **Inconclusive is not passed.** The check can end in passed, failed or inconclusive.

## 6. The summary lists the sections affected and the material types

`reviews.high_level_summary_instructions` in my `.coderabbit.yaml` sets the shape of CodeRabbit's summary. It appends to the PR description unless the description holds the `@coderabbitai summary` placeholder. My summary has five parts:

| Part | Holds |
|---|---|
| Sections affected | A table: area (lecture folder, root README, reminders, skills, CHANGELOG), file counts, new and renamed files |
| Material types | Each type added or extended, from the same list as the root README's "Where to find what" (for example Agent risks, guardrails and trust, SDLC and PR review, Harness, loop and hooks, Context, caching and memory) |
| Navigation and open items | README rows and Related lines touched, and unverified claims |

## Cautions

- The criteria are natural language, so a result can be wrong. I calibrate in warning mode and count false results before I move to `error`.
- An agent can write a description that satisfies the check. The door-matches-diff check helps, and a human still confirms.
- Whether a human must act is decided by GitHub rules, not by CodeRabbit's mode alone.

## Open questions

- Does GitHub count CodeRabbit's approval toward a required approval, or must a directory check with `report: platform` be marked required?
- Which plan is my work account on? Custom checks need Team or above, security risk needs Advanced.
- Does the effort estimate and the merge risk match my own judgment on ten past PRs?

## Summary

CodeRabbit can check the description, check that evidence is shown, label the door, rate merge risk and withhold its approval above a limit. I start in warning mode, measure, and keep a human and CI on everything that cannot be undone.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Version 2 has `pre_merge_checks` with `title`, `description`, `issue_assessment`, `custom_checks` | **Agrees** | [Schema v2](https://coderabbit.ai/integrations/schema.v2.json) | 2026-12-13 |
| 2 | Custom check: name up to 50 characters, instructions up to 10,000 | **Agrees** | same schema | 2026-12-13 |
| 3 | `labeling_instructions` limits suggestions to my list, `auto_apply_labels` applies them | **Agrees** | same schema | 2026-12-13 |
| 4 | `estimate_code_review_effort` adds an estimate to the walkthrough | **Agrees** | same schema | 2026-12-13 |
| 5 | `merge_risk_instructions` guides the merge-risk rating, `auto_approvals.max_merge_risk` limits approval | **Agrees** | same schema | 2026-12-13 |
| 6 | Security risk rating needs the Advanced plan | **Agrees** on the schema text | same schema | 2026-12-13 |
| 7 | A custom check reads files, description, linked issues, review discussion, CodeRabbit comments, read-only | **Agrees** | [Custom checks](https://docs.coderabbit.ai/pr-reviews/custom-checks.md) | 2026-12-13 |
| 8 | Custom checks need Team (formerly Pro+), Advanced or Enterprise | **Agrees** on the page text. Verify the current plan | same page | 2026-12-13 |
| 9 | Start new checks in warning mode, then move to error | **Agrees** | [Pre-merge checks](https://docs.coderabbit.ai/pr-reviews/pre-merge-checks.md) | 2026-12-13 |
| 10 | `error` mode blocks only with the request-changes workflow or auto approvals | **Agrees** on the schema text | same schema | 2026-12-13 |
| 11 | The configuration in section 3 and the table in section 4 | **My own proposal**, not run | none | 2026-12-13 |
| 12 | `high_level_summary_instructions` shapes the summary, and the summary is appended to the description unless the placeholder is used | **Agrees**, not run | [Summaries](https://docs.coderabbit.ai/pr-reviews/summaries), via Context7 | 2026-12-20 |

## Sources

- [CodeRabbit schema v2](https://coderabbit.ai/integrations/schema.v2.json), searched for the keys named above
- [Pre-merge checks](https://docs.coderabbit.ai/pr-reviews/pre-merge-checks.md) and [custom checks](https://docs.coderabbit.ai/pr-reviews/custom-checks.md), read in part
- Sections 3 and 4 are my own reasoning.
