# Write a quality gate script for Python, C# and TypeScript

Date: 2026-12-20
Topic: one script that runs the base gate for each language in my projects, with examples
Lecture: S03E04 Verifying product outcomes, the quality gate figure

Related: [S03E04 05 Quality gate by R level](../Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) · [S03E04 03 AI Working Guide and trust](../Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md) · [W3 L3 01 Deterministic skills](../Week3_Lecture_3_AI_Native_Product_development/01_PR_Review_Deterministic_Skills.md) · [Reminders index](README.md)

I want to get back to this and prepare the script with working examples. The checks and the packages are in note 05, section 5. What is left is the script and a sample to prove each check fails when it should.

## What the script does

1. Runs the base gate of each language found in the repository: format, lint, types, unit tests, dependency audit, and the house-rule scripts.
2. Runs the checks side by side and ends with one verdict and one exit code, the way Kody's final check does. A check that was required and did not run counts as a failure, because GitHub treats a skipped required check as passing.
3. Takes the R level as an argument and adds the extras for it: tests per criterion at R2, contract checks at R3, the migration checks at R4. The agent never runs the R4 part.

## Packages to find and pin

| Language | To find and pin | Where the settings live |
|---|---|---|
| Python | `ruff`, `mypy`, `pytest`, `pip-audit` (run with `--strict`), and a Playwright binding if a browser test is needed | `pyproject.toml` |
| C# | the .NET SDK, an analyzer package if the built-in rules are not enough, a test framework, the Playwright for .NET package if needed | `global.json` (selects the SDK, otherwise the latest installed one is used), `Directory.Build.props` (including `NuGetAuditMode` set to `all`) and `.editorconfig` |
| TypeScript | `typescript`, `oxlint`, `oxfmt`, `vitest`, `@playwright/test`, `knip` | `tsconfig.json` and the package scripts |
| House rules | one script per rule, in the repository's main language | a `tools/` folder |

## Before I write it

1. Check the version of each tool that is current at that time, and read its docs again. Note 05 has two items I did not verify: pytest and the Playwright bindings.
2. Decide the runner that ties the checks together, and where the examples live: this repository, or a separate sample.
3. Write one deliberately broken example per check and require the gate to fail on it.
4. Record how long the base gate takes on one real project, so I know the cost of each rung.

Installing a package or running the script on a real project needs my yes. I start in a scratch folder and read only.
