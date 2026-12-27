# 04. Verification skills: one generates the skill that drives my app, the other keeps its feature map honest

> Cursor's pstack has two skills for proving behaviour. `create-verification-skill` writes a project-local skill that launches an app, drives it like a user and captures evidence. `maintain-verification-skill` re-checks that skill against the source and the live app. They fit apps, not this Markdown repo, but their shape is a good template.

Related: [05 Evidence: when they help and where they fail](05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) · [02 PR review skill blueprint](02_PR_Review_Skill_Blueprint.md) · [01 PR review deterministic skills](01_PR_Review_Deterministic_Skills.md) · [W3L2 04 Done is a claim until the agent shows evidence](../Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [W3L2 21 Agent verifies: Browserbase and Agent Computer](../Week3_Lecture_2_SDLC_Development_Environment/21_Agent_Verifies_Browserbase_AgentComputer.md) · [W3L2 20 Arena, swarm, ToT, GoT](../Week3_Lecture_2_SDLC_Development_Environment/20_Arena_Swarm_ToT_GoT_And_LangGraph.md) · [Lecture 5: 11 Reviewer agent and revision loop](../Lecture_5_Workflows_not_tool_sets/11_Reviewer_Agent_And_Revision_Loop.md) · [06 Background agents and edge cases](06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md) · [10 Feedback structures](10_Feedback_Structures_For_Agents.md) · [W3L3 09 Cloud agents](09_Cloud_Agents.md) · [Research 02 Four proposals to make the agent worth paying for](../real_researchers/01_Why_Clients_Pay_For_A_Personalized_Agent/02_Four_Proposals_To_Make_The_Agent_Worth_Paying_For.md) · [Try the verification skills on a real app, with a delib](../notes_for_later_use/2026-12-19-try-the-verification-skills-on-a-real-app-s03e03-note-04.md) · [W3 L4 04 The system-diff skill](../Week3_Lecture_4_Verify_Outcome/04_System_Diff_Skill.md) · [W3 L5 05 When the agent stops](../Week3_Lecture_5_Product_That_Learns_After_Release/05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md) · [W3 L5 06 Agents over-build](../Week3_Lecture_5_Product_That_Learns_After_Release/06_Agents_Over_Build_So_I_Give_Context_First_And_Check_Size_Against_The_Ask.md) · [W3 L5 09 Where the lesson goes](../Week3_Lecture_5_Product_That_Learns_After_Release/09_Every_Activity_Ends_With_Where_Did_The_Lesson_Go.md)

My skills: [feature-map](../.claude/skills/feature-map/SKILL.md), [create-verification-skill](../.claude/skills/create-verification-skill/SKILL.md), [maintain-verification-skill](../.claude/skills/maintain-verification-skill/SKILL.md). Evidence on when the skills help and where they failed is in [note 05](05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md). Source: the two `SKILL.md` files, the feature-map example, the pstack README and its Claude Code mirror (MIT), read 2026-12-19. The lecture names the two skills. I ran nothing.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Verification skill | A project-local skill that launches the app, drives it like a user and captures proof | Smoke or end-to-end harness | A unit test |
| Feature map | A folder with one file per user-facing feature: how to reach it, how to drive it, what proves it | Test plan | The README of the app |
| Doctor | One read-only check that says whether an instance is worth driving | Health check | A fix |
| Source wave | One read-only subagent per feature file, reading the source for drift | Parallel review | The live pass |
| Drift | The map says something the app no longer does | Stale docs | A product bug |
| Evidence | Screenshots, transcripts, response bodies, exit codes that survive cleanup | Test artifacts | The final screen only |

## 1. The problem

"Done" is a claim until something shows it. Note [W3L2 04](../Week3_Lecture_2_SDLC_Development_Environment/04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) asks for evidence. These two skills answer how an agent gets it in a repo that has no scripted way to drive the app, and how that script stays true.

## 2. How the two skills work

```mermaid
flowchart TD
    I["Interview the repo:<br/>surface, run, drive, observe, isolate"] --> G["Generate verify-app skill:<br/>Launch, Doctor, Drive, Evidence, Cleanup, Helpers"]
    G --> M["Seed feature map:<br/>3 to 5 features, four fixed sections each"]
    M --> P["Prove it: run one feature end to end,<br/>check the evidence survived cleanup"]
    P --> U["Maintain: index hygiene"]
    U --> S["Source wave:<br/>one read-only subagent per feature"]
    S --> L["Live pass:<br/>one coordinator drives every feature"]
    L --> T{"Triage"}
    T -->|"doc drift or harness gap"| PR["One PR of proven corrections"]
    T -->|"product bug"| B["Report, keep out of the PR"]
    style P fill:#2a7,stroke:#2a7,color:#fff
    style L fill:#2a7,stroke:#2a7,color:#fff
    style B fill:#d44,stroke:#d44,color:#fff
```

Both files set `disable-model-invocation: true`, so I start them by hand with a slash command. This is the same invocation lever as in note [02](02_PR_Review_Skill_Blueprint.md).

## 3. Rules worth keeping

| Rule in the skill | Why it matters |
|---|---|
| Interview the repo, ask the user only what the code cannot show | Fewer questions, grounded steps |
| Ready means usable, not "a process answers" | A database can pass its health check while init scripts still run |
| Never kill by process name, kill what you started | Protects other work on the machine |
| Cleanup removes instances, never the evidence | A cleanup that eats the proof fails the step |
| Prove the real user path, not internal setters or test-only endpoints | Otherwise the proof tests the test hook |
| Check what a dry run really skips by observing files, network and refs | Some dry runs still touch the network |
| A skill never executed is a draft, not a deliverable | The generator must run its own output once |
| List setup steps a stand-in did that the target will not | Those stay unverified |
| Never weaken a journey to make it pass; put the reason in `Gotchas` | A green result that hides a missing precondition |
| Maintain edits only the verification skill's folder, never product code | Drift is fixed in docs, a regression is reported |
| Outcome is `clean`, `changed` or `blocked`, with at most one PR | A pass can end with nothing to ship |
| `verified-unreachable` needs the concrete prerequisite and the route tried | No silent skips |

## 4. The map as a guard against breaking what worked

The lecture adds a second job for the map: it helps during exploration and implementation, not only afterwards. Its example is a music player. The bug is "after editing a playlist, shuffle plays the same track twice". The cause sits in the queue, not the playlist.

![Agent reads the feature map, finds the queue dependency, fixes the bug and writes what it learned](img/feature-map.png)

```mermaid
sequenceDiagram
    participant A as Agent
    participant P as playlist.md
    participant Q as queue.md
    A->>P: read "Keep in mind"
    P-->>A: editing a playlist rebuilds the queue
    A->>Q: read "How to verify"
    Q-->>A: load test playlist, shuffle, play 5 tracks, no repeats
    A->>A: reproduce, fix: clear cached shuffle order on rebuild, re-run
    A->>Q: write "Keep in mind": shuffle order is cached
```

What matters: a note on one feature points to another feature it touches, and the other feature carries the recipe that proves it still works. The agent then fixes the cause, re-runs the same check, and records what it learned for the next run. What does not matter: the music app itself.

The second figure shows the same map at planning time. The user asks for crossfade between tracks that should also work with downloads. The agent matches those few words to three feature files (player, queue, offline), follows the labelled links (`queue` feeds `player`, `offline` has no preload into `queue`), notes that shuffle is cached so preloading needs the cached order, and proposes to start with the queue because the player depends on it. The user then says "OK, plan it".

![User names a feature in a few words, the agent matches it to features, follows the links and replies with what the change will touch](img/feature-map-2.png)

| Moment | Job of the map | What it reads |
|---|---|---|
| Planning | Impact list from a few words: which features, in which order | Names and labelled links between features |
| Fixing | Find the cause in another feature, then record what was learned | "Keep in mind", "How to verify" |
| Verifying | Drive each feature and capture proof | The driving recipe |

This differs in two ways from the Cursor skills I read. Its example map has `Sub-features`, `How to get to it`, `Driving it` and `Gotchas`, with no field for links between features, and `maintain` runs as a periodic pass, not at the end of every fix. The labelled dependency links, the impact list at planning time and the write-back are the lecture's extension.

## 5. Can I use them in this repository?

This repo is not an app. It has no launch, no user surface and no browser. Most of `create-verification-skill` has nothing to drive.

| Part | Fit for this repo | Why |
|---|---|---|
| Launch, Drive with a browser or PTY | No | Nothing runs |
| Doctor | Partly | A read-only check of branch and tools, which I already do by hand |
| Evidence that survives cleanup | Yes, as a rule | My checks print results that must reach the note or CHANGELOG |
| Feature map | Yes, as a pattern | My lecture README grid is an index with one file per topic, and `Related:` lines are the links between them |
| `maintain`: index hygiene | Yes | It equals my rule to keep each README row, link and `Related:` line in sync |
| `maintain`: source wave and live pass | No | No app, and subagents need my yes |

I built the map half of this for the notes: the `feature-map` skill and [docs/feature-map](../docs/feature-map/README.md), with five features, labelled links and a verify recipe for each. I also wrote my own `create-verification-skill` and `maintain-verification-skill` for Claude Code in `.claude/skills/`, with the additions from note 05. The useful result is a different skill, which I would call `verify-notes`, with its own checks: relative links, the 150-line cap, Mermaid-only diagrams, the privacy grep and README rows against files. That is my proposal. The two Cursor skills would not generate it, because they interview an app, not a note set.

The better place is my own projects with a real app, and `review-loop` could call a generated `verify-<app>` in its review step. Installing needs my yes. The Claude Code mirror places them in `.claude/skills/`, and its adapter maps the Cursor names.

## Cautions

- The pstack README says these skills are the author's daily workflow. I found no measurement of their results.
- The skills tell an agent to run app commands. Any generated `verify-<app>` is code I read before the first run.
- The mirror differs from the source by an adapter line, so I read the mirror I install.

## Summary

Verification skills turn "prove it works" into a launch, a doctor, a drive and surviving evidence, and the maintain loop stops the map from rotting. A map that links features and records what each fix taught also guards against breaking what worked, which is the lecture's extension. The pattern fits apps. For this Markdown repo only the index hygiene and the evidence rule carry over.

## Open questions

- Which of my projects has an app with a surface a driver can reach?
- Does the generated skill beat a Playwright spec I write by hand, measured by setup time and proof quality?
- Where would a "Keep in mind" line about a feature dependency live in a real app, in the feature file or in a separate dependency list?
- Do I want a `verify-notes` skill, or are my existing checks enough?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | `create` writes a project-local skill with Launch, Doctor, Drive, Evidence, Cleanup, Helpers and a seeded feature map, and runs it once before handing it over | **Agrees** | [create SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md) | 2026-12-19 |
| 2 | `maintain` ends `clean`, `changed` or `blocked`, edits only the skill's folder, ships at most one PR | **Agrees** | [maintain SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/maintain-verification-skill/SKILL.md) | 2026-12-19 |
| 3 | Both set `disable-model-invocation: true` | **Agrees** | both files | 2026-12-19 |
| 4 | A Claude Code copy exists and differs only by an adapter line (the mirror is not in this repo, so the diff cannot be re-checked here) | **Agrees**, checked by diff for both | [mirror](https://github.com/cursor/plugins/blob/main/harness/pstack/claude-code/skills/create-verification-skill/SKILL.md) | 2026-12-19 |
| 5 | The skills improve proof quality or save time | **Unverified.** Verify before presenting | none found | 2026-12-19 |
| 6 | A feature map helps exploration and implementation, and the agent should write what it learns back into it | **Lecture-specific (opinion).** The skills call the map "the repo's maintained verification source" and fix drift in a periodic pass. They do not describe a write-back during a bug fix, and I found no measurement | the two skill files, lecture figure | 2026-12-19 |
| 7 | A map with labelled links lets the agent list the features a change touches from a few words | **Lecture-specific (opinion).** Plausible from the figure. I found no measurement. Verify before presenting | lecture figure | 2026-12-19 |

## Sources

- My own reasoning, not a sourced claim: My `verify-notes` idea and the fit table.

- [create-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md), [maintain-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/maintain-verification-skill/SKILL.md), [feature-map example](https://github.com/cursor/plugins/tree/main/pstack/skills/create-verification-skill/references/feature-map-example), [pstack README](https://github.com/cursor/plugins/blob/main/pstack/README.md)
