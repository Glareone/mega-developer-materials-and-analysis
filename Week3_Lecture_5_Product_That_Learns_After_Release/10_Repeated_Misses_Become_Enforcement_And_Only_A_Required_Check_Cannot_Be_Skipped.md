# 10. A repeated miss becomes enforcement: one check script, run by a Stop hook, a git hook and a required CI check, and only the last cannot be skipped

> When my agent skips ruff, mypy or the TypeScript and C# linters a second time, a line in AGENTS.md is not the answer. I write one check script and run it at three places with different strength. The agent's Stop hook sends it back to work, the git hook catches a commit, and a required CI check decides the merge.

Related: [01 Friction loop](01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [05 When the agent stops](05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md) · [W3 L2 05 Enforcement has levels](../Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) · [W3 L2 04 "Done" is a claim](../Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [W3 L4 05 Quality gate by R level](../Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) · [Reminder: a polyglot gate script](../notes_for_later_use/2026-12-20-write-a-polyglot-quality-gate-script-s03e04-note-05.md)

Source: the S03E05 lesson ("promote repeated guidance into enforcement"). Claude Code hooks docs and Husky docs through Context7, 2026-12-27. I ran none of the commands below.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Stop hook | A script Claude Code runs when the agent tries to finish, and exit code 2 sends it back to work | Completion guard | A git hook |
| Git hook | A script git runs at an event such as commit. Skipping it with `--no-verify` is a bypass | Pre-commit hook | A CI job |
| Required check | A CI job a protected branch needs before merge | Status check | An optional job |

## 1. The problem

My agent often finishes without running ruff and mypy in Python, ESLint and `tsc` in the TypeScript and React repo, and sometimes the C# checks. The same miss twice is a signal, so the fix moves from text to a mechanism.

## 2. The ladder, from a first miss to a repeated one

```mermaid
flowchart LR
    M["Same miss twice"] --> A["AGENTS.md line"] --> S["Stop hook"] --> G["Git hook"] --> C["Required CI check"]
    style C fill:#2a7,stroke:#2a7,color:#fff
```

| Layer | What it guarantees | Who can bypass it |
|---|---|---|
| 1 AGENTS.md line | Nothing, the agent may skip it | The agent |
| 2 Stop hook | The agent cannot end its turn while the script fails. After 8 blocks in a row with no tool call in between, Claude Code lets the turn end | A person editing the settings, or the block cap |
| 3 Git hook (Husky) | A commit runs the script | `git commit -n` or `HUSKY=0`, so also an agent. Husky itself advises `HUSKY=0` on CI servers |
| 4 Required CI check | A pull request cannot merge red, if the rule has no bypass | Nobody with bypass turned off |

Only the fourth layer gives high confidence.

## 3. One script for all three

```bash
#!/usr/bin/env bash
# scripts/check.sh: run every check for each project folder, fail on the first problem.
set -euo pipefail
cd "$(git rev-parse --show-toplevel)"
ran=0
for dir in ${PROJECTS:-.}; do   # monorepo: PROJECTS="frontend services/api"
  pushd "$dir" >/dev/null
  if [ -f pyproject.toml ]; then ruff check .; ruff format --check .; mypy .; ran=$((ran + 1)); fi
  if [ -f package.json ]; then npx eslint . --max-warnings 0; npx tsc --noEmit; npx prettier --check .; ran=$((ran + 1)); fi
  if ls ./*.sln >/dev/null 2>&1; then dotnet format --verify-no-changes; dotnet build -warnaserror --nologo; ran=$((ran + 1)); fi
  popd >/dev/null
done
[ "$ran" -gt 0 ] || { echo "No checks ran: set PROJECTS to the folders that hold the code." >&2; exit 1; }
```

Commands are separated with semicolons, because `set -e` does not stop on a failure in the middle of an `&&` chain. A green run needs at least one stack to have been checked, so a monorepo with no root manifest fails and does not pass silently. I use the repository's own script names where they exist.

## 4. Layer 2: the Stop hook and the no-skip hook

```json
{
  "hooks": {
    "Stop": [
      { "hooks": [ { "type": "command", "command": "bash scripts/check.sh 1>&2 || exit 2" } ] }
    ],
    "PreToolUse": [
      { "matcher": "Bash", "hooks": [ { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/no-skip-hooks.sh" } ] }
    ]
  }
}
```

Exit code 2 blocks the stop, and what the command prints to stderr goes back to the agent. The docs offer a `stop_hook_active` guard that lets the agent stop after one retry, and I leave it out to allow up to eight fix attempts. The second entry registers a script that stops the agent from skipping layer 3:

```bash
#!/bin/bash
# .claude/hooks/no-skip-hooks.sh: a PreToolUse hook for Bash
jq -er '.tool_input.command // ""' | grep -Eq -- '--no-verify|HUSKY=0' || exit 0
echo "Blocked: do not skip the git hooks. Fix the failing check." >&2
exit 2
```

It catches two spellings and not every one, so it is a speed bump and CI is the guarantee.

## 5. Layers 3 and 4

For the git hook I run `npx husky init` and put `bash scripts/check.sh` in `.husky/pre-commit`. For CI:

```yaml
name: check
on: pull_request
jobs:
  check:
    runs-on: ubuntu-latest
    env: { HUSKY: "0" }
    steps:
      - uses: actions/checkout@v4   # pin the current version of every action
      - { uses: actions/setup-python@v5, with: { python-version: "3.12" } }
      - { uses: actions/setup-node@v4, with: { node-version: 22 } }
      - { uses: actions/setup-dotnet@v4, with: { dotnet-version: 9.0.x } }
      - run: pip install ruff mypy && npm ci   # or the repository's own install commands
      - run: bash scripts/check.sh
```

The job becomes a required status check in the branch rule, with bypass off, as in [W3 L2 05](../Week3_Lecture_2_SDLC_Development_Environment/05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md).

## 6. When a miss moves up the ladder

The first miss gets one line in AGENTS.md, written as the command to run. The second adds the Stop hook and, with it, the git hook, which is cheap and stops a bad commit early. A third miss, or any miss that reached a pull request, makes the CI check required. I count a miss when CI fails on a lint or type check after the agent reported done, as in [01](01_Friction_Loop_Turns_Blockers_Into_Fixes.md).

## Cautions

- **The agent can weaken the check.** It can edit the ESLint or Ruff config, change `scripts/check.sh` to exit 0, or remove its call from the workflow, and the required job stays green. I put the tool configuration, `.claude/settings.json`, `.husky`, `scripts/check.sh` and `.github/workflows/` under CODEOWNERS, require code-owner review with bypass off, and lock existing tests as in [W3 L4 01](../Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md).
- **A slow Stop hook costs time on every turn,** and eight blocks in a row end the turn. Locally I run the fast subset, and CI runs everything.

## Summary

A repeated miss climbs from a line of text to a Stop hook and then a required CI check. The Stop hook and the git hook make the agent do the work, and the required check is what I rely on.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | A Stop hook exiting 2 blocks the stop and sends stderr to Claude, with a cap of eight consecutive blocks, and `stop_hook_active` lets a hook stop early | **Agrees** | [Claude Code docs](https://code.claude.com/docs/en/hooks-guide) via Context7 | 2026-12-27 |
| 2 | A PreToolUse hook registered with a `Bash` matcher that exits 2 blocks the command, and it reads `tool_input.command` | **Agrees** | [Claude Code hooks](https://code.claude.com/docs/en/hooks) | 2026-12-27 |
| 3 | `-n/--no-verify` and `HUSKY=0` skip Husky hooks, and `HUSKY=0` is advised on CI | **Agrees** | [Husky how-to](https://github.com/typicode/husky/blob/main/docs/how-to.md) | 2026-12-27 |
| 4 | The commands in `scripts/check.sh` and the workflow | **Unverified**: not run here, flags such as `--max-warnings 0` and `-warnaserror` and the action and tool versions not checked. Verify before presenting, and run each on its repository first | | 2026-12-27 |
| 5 | Repeated guidance should be promoted into enforcement, and the miss thresholds in section 6 | **Agrees** with the lesson's improvement loop. The thresholds are **my proposal**, untested | S03E05 lesson | 2026-12-27 |

## Sources

S03E05 lesson, "Feedback loops". [Claude Code hooks guide](https://code.claude.com/docs/en/hooks-guide), [Husky docs](https://github.com/typicode/husky/blob/main/docs/how-to.md). Sections 2, 3 and 6 are my own reasoning.
