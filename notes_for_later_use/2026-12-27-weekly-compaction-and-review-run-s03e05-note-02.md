# Run a weekly compaction and review pass on my repositories

Date: 2026-12-27
Topic: one scheduled run that compacts problems, knowledge and tests, and reviews the codebase for what can be removed or simplified
Lecture: S03E05 Products that learn after release, deleting as important as adding

Related: [S03E05 02 Weekly night run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md) · [S03E05 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [W3 L4 05 Quality gate by R level](../Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) · [Reminder: compact my memory file](2026-12-27-compact-my-memory-file-in-the-work-repo-s03e05-note-02.md) · [Reminder: make my repos self-driven](2026-12-27-make-my-repos-self-driven-resolve-friction-s03e05-note-01.md)

I want to try this once on one repository, as a report only. The run should read what agents add every week and tell me what to remove, merge or simplify.

## What one run covers

| Area | What the run does | What finds it, not the agent's opinion | Output |
|---|---|---|---|
| Problems | Close or merge friction entries and gaps that were fixed or duplicated, and move the done ones to an archive | The entry list and the merged PRs of the week | A short list to confirm |
| Knowledge | Find stale notes and docs, orphaned pages, duplicates, broken links, rows missing in indexes | The link checker and the index check | Proposed edits or deletions, each with the reason |
| Tests | Find duplicate tests, tests that guard nothing, and slow ones | A mutation check, so no detected fault is lost | A list of tests to remove or merge, with the check result |
| Codebase | Find dead code, flags past their rollout, one-use wrappers | A dead-code analyzer for the language | Small deletion proposals |
| Reorganize | Suggest a module split that lets old methods go | The agent's plan only | A plan for me, never code |

## Shape of the run

```mermaid
flowchart LR
    S["Weekly, at night"] --> A["Analyzers and checks"]
    A --> R["Agent sorts and writes<br/>one report, eight items or fewer"]
    R --> M["Morning: I decide"]
    M -->|"approve"| G["Gate by R level, then merge by me"]
    M -->|"reject"| N["Record why"]
    style M fill:#d44,stroke:#d44,color:#fff
```

## Rules

- The run proposes and never merges. Its branches carry a prefix and branch protection applies.
- An analyzer finds candidates first. The agent judges them.
- A test is removed only when a mutation check shows no loss.
- Data drops, auth and tokens always go to me.
- The report has at most eight items, as in the nightly PR triage idea.
- Every rejection is recorded, so the same item is not proposed again.

## Small test

Run it once as a report on one repository, with no changes made. Pass: at least half of the proposals are ones I would accept, no proposal is wrong in a way that loses behavior, and I know what the run cost in time and usage. Then allow it to open small deletion PRs for one area only.

## Can it run in the cloud, or only locally?

It can run in a Claude Code cloud scheduled task, which is in research preview. Source: the Claude Code docs on scheduled tasks, cloud sessions and cloud environments, read 2026-12-27. The catch is that every run starts from a fresh clone on an Ubuntu VM, so the process must live in the repo, not on my machine.

| In the cloud run | What it means for this pass |
|---|---|
| A fresh clone each run, with no gitignored files, no `.env`, no `~/.claude` | Everything the run needs is committed: the prompt as a repo skill, the analyzer config, the list of rejected proposals, the archive |
| Node 22 and 24, Python with ruff, mypy and pytest, and Go are installed. The .NET SDK is not | A setup script installs it. It should finish in about five minutes, or the environment is not cached. The cache lasts about two days, so a weekly run probably reruns it. nuget.org is on the allowlist |
| Network is Limited by default, with package managers allowed. GitHub is reachable at every level | Add domains for any analyzer that needs them. The new policy applies from the next run |
| `gh` is installed, but GraphQL is blocked, so `gh pr` and `gh issue` return 403 | Use `gh api` with REST. Creating an issue or PR that way is not documented, so I test it first |
| Pushes go to a `claude/` branch, branch deletions are rejected, and branch rules on GitHub decide the rest | The run proposes on a branch and I merge. Protect the default branch |
| The repo's CLAUDE.md, rules, skills, agents and hooks load. Personal settings and `allow` rules do not. AGENTS.md is not mentioned in the docs | Keep the weekly pass as a repo skill, and keep CLAUDE.md importing AGENTS.md. Verify the import in a first run |
| 4 vCPUs, 16 GB RAM, 30 GB disk. A foreground command waits 2 minutes by default and up to 10 | A mutation check may be too slow. Run it per area, in the background, or only on files changed this week |
| Nothing carries over between runs except the setup cache and what I push | State is files in the repo: the rejected list, a last-run date, the archive |
| Each run is its own session on claude.ai/code. No notification setting is documented. A connector such as Slack can post | The morning report is a draft PR with a report file, or a Slack message. I test which one I actually see |
| The run acts as me, all my connectors are on by default, and environment variables are visible to anyone using the environment | Remove connectors the task does not need. Keep secrets as network secrets |
| Team and Enterprise need an Owner to enable scheduled tasks. Zero Data Retention organizations cannot use cloud sessions | At work, check the organization's policy and approved providers before anything runs |

Alternatives when the cloud does not fit: a self-hosted environment (my runner image, so .NET can be installed, with no network secrets; I did not read its pages), a desktop scheduled task that runs on my machine (not read), or a scheduled workflow in the repository, as in GitHub's dead-code agent.

### First cloud test

1. A repo skill `weekly-review` that writes one report file and nothing else.
2. A setup script that installs only the analyzers I use.
3. A weekly schedule, at a minute that is not the hour, for example `7 2 * * 1` in UTC.
4. Check, in this order: the skill loads, the analyzers run, the run can create a draft PR or issue, the setup stays under five minutes, and the report reaches me.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [S03E05 02 Weekly night run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md) | The three kinds of deletion proposal and the evidence for each |
| [S03E05 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) | Review dates for guardrails |
| [W3 L4 05 Quality gate by R level](../Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) | The gate every proposal passes |
| [Reminder: compact my memory file](2026-12-27-compact-my-memory-file-in-the-work-repo-s03e05-note-02.md) | The same idea for one file in my work repository |
| [Reminder: make my repos self-driven](2026-12-27-make-my-repos-self-driven-resolve-friction-s03e05-note-01.md) | The parts a repository must hold |

## Open questions

- Does AGENTS.md load in a cloud run through CLAUDE.md, and can the run create a draft PR or issue with `gh api`?
- Is a cloud session allowed on my work repository at all?
- Which dead-code analyzer fits each of Python, C# and TypeScript?
- What is the first measure of "simpler": lines, flags, or the time an agent needs for the same task?
