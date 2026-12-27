# 5. The quality gate is the same for every change, and the R level decides what I add on top

> Every change passes the same automated checks, and one final check decides. The R level does not remove checks, it adds evidence, a reviewer and a confirmation. Repeated review comments become house rules, so the gate keeps up with what agents get wrong.

Related: [01 PR changes and R1-R4 level of trust](01_PR_Changes_And_R1-R4_Level_Of_Trust.md) · [03 AI Working Guide and trust](03_AI_Working_Guide_And_Trust.md) · [04 System diff skill](04_System_Diff_Skill.md) · [W3 L2 04 Done is a claim](../Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [W3 L2 05 Enforcement has levels](../Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) · [W3 L3 01 Deterministic skills](../Week3_Lecture_3_AI_Native_Product_development/01_PR_Review_Deterministic_Skills.md) · [Reminder: a polyglot gate script](../notes_for_later_use/2026-12-20-write-a-polyglot-quality-gate-script-s03e04-note-05.md) · [Reminder: adjust my R1-R4 matrix](../notes_for_later_use/2026-12-20-adjust-my-r1-r4-matrix-s03e04-note-03.md) · [W3 L5 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [W3 L5 02 Weekly deletion run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md) · [W3 L5 10 Repeated misses become enforcement](../Week3_Lecture_5_Product_That_Learns_After_Release/10_Repeated_Misses_Become_Enforcement_And_Only_A_Required_Check_Cannot_Be_Skipped.md) · [W3 L5 04 Signal to reply](../Week3_Lecture_5_Product_That_Learns_After_Release/04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md) · [W3 L5 05 When the agent stops](../Week3_Lecture_5_Product_That_Learns_After_Release/05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md) · [W3 L5 08 Agent disaster recovery](../Week3_Lecture_5_Product_That_Learns_After_Release/08_Agent_Disaster_Recovery_Is_A_Runbook_Written_Before_The_Incident.md)

Source: the S03E04 lesson and its figure 8, the Kody repository's `validate.yml`, `nightly-validate.yml`, `agents-md-cap.yml` and `tools/` folder read through `gh` on `main`, GitHub's protected-branch page, and the Ruff, mypy and pip-audit docs through Context7. Microsoft Learn pages seen in search summaries only. Checked 2026-12-20.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Quality gate | The set of automated checks a change must pass before it can merge | CI gate | A code review |
| Required check | A check that GitHub requires before the merge button works | Required status check | Any check that runs |
| Final check | One job that waits for every other check and reports pass or fail | Aggregator job, merge gate | The last step of one job |
| House rule | A check written for my project's own rules, as a script | Custom lint, architecture test | A common tool such as a formatter |
| Weak test | A test that passes while the behavior is broken, or tests nothing | Low-value test | A flaky test |
| R1 to R4 | My risk levels (note 03). R3: several services, an engineer confirms, above all for a contract. R4: one-way changes, the agent advises only | Risk tier | The lecture's three levels |

## 1. The problem

Agents write more code than I read. Reading cannot be the only guarantee, and the agent's "done" is a claim ([note 01](01_PR_Changes_And_R1-R4_Level_Of_Trust.md)). I need a gate that does not depend on the agent's word, and I need to know how much confidence it gives at each R level.

## 2. The lecturer's example: Kody's gate

![Every pull request starts six groups of checks side by side, a final check waits for all of them, static checks hold common tools and house rules, and two loops keep the gate useful](img/quality-gates.png)

- **Important:** the six groups run together and one final check decides. House rules are the red part, the checks specific to the project. A comment a reviewer makes twice becomes a rule, and weak tests leave every night.
- **Not important:** the exact tool names, which belong to a TypeScript and Cloudflare project.

| What I read in the repository | Fact |
|---|---|
| `validate.yml` | The final job `✅ Validate` lists 13 other jobs in `needs`, runs with `always()` so a failed sibling still reports, and ignores drafts. 15 jobs in all |
| `tools/` | 28 `check-*` scripts: file-size ratchet, migrations, deploy guardrails, worker startup bundles, doc link targets, Mermaid syntax, and more. I read the names, not the code |
| `agents-md-cap.yml` | A line cap on `AGENTS.md`. It runs from `main`, so a PR cannot raise its own cap |
| `nightly-validate.yml` | The whole suite once a day on `main` |

GitHub treats a skipped required check as passing ([protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)). So a final check must itself fail when a job that has to run did not. Kody's job does that by comparing which jobs ran.

## 3. The gate by R level

```mermaid
flowchart LR
    B["Base gate, every change:<br/>format, lint, types, tests,<br/>dependency audit, house rules"] --> R1["R1: merge on green"]
    B --> R2["R2: plus tests per criterion,<br/>separate reviewer"]
    R2 --> R3["R3: plus contract checks,<br/>an engineer confirms"]
    R3 --> R4["R4: the agent advises,<br/>a person acts, the gate still runs"]
    style B fill:#2a7,stroke:#2a7,color:#fff
    style R4 fill:#d44,stroke:#d44,color:#fff
```

| Level | Change | On top of the base gate | Who publishes | Confidence I want |
|---|---|---|---|---|
| R1 | Small fix | Before and after | The agent, on green | The gate alone decides |
| R2 | Large change, one service | Tests for each criterion, a separate reviewer, existing tests locked for the implementation agent, browser tests for what a user sees | The agent, after I read the acceptance table | The table shows captured evidence for every criterion |
| R3 | Several services | Contract checks between services, end-to-end across them, the system diff map | The agent manages it, an engineer confirms | A person confirms, above all a contract change |
| R4 | One-way: migration, onboarding, offboarding, PROD | The migration checks and a dry run, a rehearsed way back | A person. The agent writes advice and runs nothing | A named approver, with the way back tested |

The checks are the same at R1 and at R4. A small fix is cheap to accept because the gate is automated, and a one-way change is never accepted by the gate alone. This table is my proposal: the lecture gives the gate, not the levels.

## 4. What keeps the gate useful

| Loop | How it works | Risk and my guard |
|---|---|---|
| Review comment becomes a rule | A finding two reviewers raise, or one raises twice, becomes a house rule | My `review-loop` already treats two sources as the strongest signal. I add the step: write the check |
| Weak tests removed nightly | The lecture says an agent removes them so tests stay fast | Deleting a test lowers confidence without notice. I want the removal as a PR with mutation evidence ([note 01](01_PR_Changes_And_R1-R4_Level_Of_Trust.md)) |

## 5. The same gate in my stack: Python, C# and TypeScript

| Check | TypeScript (Kody) | Python | C# |
|---|---|---|---|
| Format | oxfmt | `ruff format --check` | `dotnet format --verify-no-changes` |
| Lint | oxlint | `ruff check` | Roslyn analyzers in the build, `EnforceCodeStyleInBuild`, `AnalysisMode` |
| Types | `tsc` | `mypy --strict` | The compiler, with `TreatWarningsAsErrors` |
| Unit tests | Vitest | pytest | `dotnet test` |
| Browser tests | Playwright | Playwright for Python (verify before presenting) | Playwright for .NET (verify before presenting) |
| Dependency audit | `npm audit` | `pip-audit --strict` | NuGet restore audit with `NuGetAuditMode` set to `all` and NU1901 to NU1904 as errors. `dotnet package list --vulnerable --include-transitive` is the report |
| House rules | `tools/check-*.ts` | scripts in the repository | build targets or analyzers |

Exit codes decide the gate. `ruff check` and `ruff format --check` exit 1 when something is wrong and 2 on a broken setup, and `pip-audit` exits 1 when it finds a vulnerability. With `--strict` a skipped dependency also fails the audit. Microsoft's page for `dotnet package list` names no exit code, so I gate C# on restore auditing: it audits direct packages only below `net10.0` unless `NuGetAuditMode` is `all`, and `WarningsAsErrors` turns the audit warnings into build errors. `mypy --strict` turns on a set of checks that the docs say can change between versions, so I pin the mypy version.

## 6. My Markdown repository

The checklist in `.claude/rules/note-format.md` is already a list of house rules: links resolve, 150 lines at most, a README row per note, no local paths, Mermaid only. Kody has scripts for doc links and Mermaid syntax, and a cap on `AGENTS.md`. A small script that runs mine is the next step.

## Cautions

- The R-level table is my own reasoning. R3 and R4 here use the wording in [the matrix reminder](../notes_for_later_use/2026-12-20-adjust-my-r1-r4-matrix-s03e04-note-03.md), and notes 01 and 03 still describe R4 as PROD changes.
- The check counts are from the repository today, and the workflow changes often. The lecture's "about 30" is close to the 28 scripts and not the same count.
- A green gate shows the checks passed. It does not show the checks were good ([note 01](01_PR_Changes_And_R1-R4_Level_Of_Trust.md)).

## Summary

One gate for every change, one final check that fails when a required job did not run, and house rules that grow from review comments. R1 to R4 add proof and people on top. The gate never replaces a person at R3 and R4.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | One final check waits for every other check | **Agrees** | [`validate.yml`](https://github.com/kody-hq/kody/blob/main/.github/workflows/validate.yml), the `validate` job and its `needs` | 2026-12-20 |
| 2 | About 30 checks specific to the project | **Differs** slightly: 28 `check-*` scripts and 15 jobs on `main` today | [`tools/`](https://github.com/kody-hq/kody/tree/main/tools) | 2026-12-20 |
| 3 | A comment said twice becomes a house rule, and an agent removes weak tests nightly | **Unverified**. The first lines of `nightly-validate.yml` show a suite run only. Verify before presenting | [nightly-validate.yml](https://github.com/kody-hq/kody/blob/main/.github/workflows/nightly-validate.yml) | 2026-12-20 |
| 4 | A skipped required check counts as passing | **Agrees** | GitHub protected branches page | 2026-12-20 |
| 5 | A single aggregate job is the recommended pattern | **Unverified**. GitHub's page has no guidance on it | same | 2026-12-20 |
| 6 | `ruff check` and `ruff format --check` exit 1 on findings | **Agrees** | [Ruff docs](https://github.com/astral-sh/ruff/tree/main/docs), via Context7 | 2026-12-20 |
| 7 | `mypy --strict` enables a subset of checks that may change over time | **Agrees** | [mypy docs](https://github.com/python/mypy/tree/master/docs), via Context7 | 2026-12-20 |
| 8 | `pip-audit --strict` exits 1 on vulnerabilities and on skipped dependencies | **Agrees** | [pip-audit](https://github.com/pypa/pip-audit), via Context7 | 2026-12-20 |
| 9 | `dotnet format --verify-no-changes` and the MSBuild properties named above | **Agrees**, from search summaries of Microsoft Learn. Pages not opened. Verify before presenting | [dotnet format](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-format), [code analysis](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/overview) | 2026-12-20 |
| 10 | `dotnet package list --vulnerable --include-transitive` reports, and names no exit code. `NuGetAuditMode` defaults to `direct` below `net10.0`. `WarningsAsErrors` for NU1903 and NU1904 fails the build | **Agrees**, read on the pages | [dotnet package list](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-package-list), [NuGet auditing](https://learn.microsoft.com/en-us/nuget/concepts/auditing-packages) | 2026-12-20 |
| 10 | pytest, Playwright for Python and .NET | **Unverified**. Names only | none | 2026-12-20 |

## Sources

- [Kody repository](https://github.com/kody-hq/kody): workflows and `tools/`, read on `main`
- [GitHub protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- Ruff, mypy and pip-audit docs through Context7, and Microsoft Learn through search results
- Sections 3, 4 and 6 are my own reasoning.
