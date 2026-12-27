# 2. AGENTS.md is a map, and I limit its content, not its line count

> The lecturer's idea is right: a short entry file with one hop to the page the task needs. His 20-line CI cap is his own rule. Vendors give a soft target and a byte limit, and the research says to cut what the agent can find itself. I keep the map and set no line cap.

Related: [01 ADRs keep the why](01_ADRs_Keep_The_Why_In_The_Repo.md) · [03 Primitive pages or an AI Work Guide](03_Primitive_Pages_Or_An_AI_Work_Guide.md) · [Week 2, L1: 06 Context window and compaction](../Week2_Lecture_1_Agent_Primitives/06_Context_Window_And_Compaction.md) · [Lecture 2: Insight 1, AGENTS.md](../Lecture_2_Context_Agents_md_Skills_Tools/Insight_1_Context_Agents.md) · [Lecture 3: 01 Simplify first](../Lecture_3_Simplify_Codebase_&_Knowledge_Base/01_Simplify_First_Knowledge_Guardrails.md) · [my docs/AGENTS.md](../docs/AGENTS.md) · [W3L3 08 Product engineer position within the organization](../Week3_Lecture_3_AI_Native_Product_development/08_Product_Engineer_Position_Within_Organization.md) · [The PR template asks for the door, and a one-way door m](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [grill-with-docs interviews the plan and writes the glos](08_Grill_With_Docs_Interviews_The_Plan_And_Writes_The_Docs.md) · [Principles and structure keep agents on course, and ADR](09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) · [DDD over ADRs works when the domain is complex and the ](10_DDD_Over_ADRs_Works_When_The_Domain_Is_Complex_And_Code_Can_Carry_The_Model.md) · [The anatomy skill draws an idea as a working machine, a](11_Anatomy_Skill_Draws_An_Idea_As_A_Working_Machine_At_A_High_Cost.md) · [One map with zoom levels, counts and a lens lets agent ](15_One_Map_With_Zoom_Levels_Counts_And_A_Lens_Lets_Me_Move_Between_Levels.md) · [AI Factory & Code Lenses](17_AI_Factory_And_Code_Lenses.md) · [Add product context that the code cannot show](../notes_for_later_use/2026-12-13-add-product-context-beyond-the-code-s03e02-note-02.md) · [W3 L5 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md)

Source: the lecturer's slide "A small map. The rest is one hop away." (5/12, his repo `kentcdodds/kody`), the Claude Code memory docs, the Codex and agents.md pages, and the ETH Zurich paper. Checked 2026-12-13.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| AGENTS.md | A Markdown file at the repo root that coding agents read at session start | Project instructions | README.md, which is written for people |
| CLAUDE.md | The same idea in Claude Code's own file name | Memory file | Auto memory (`MEMORY.md`), which the agent writes itself |
| Map file | An entry file that only points to the pages that hold the detail | Index, table of contents | A summary of the docs |
| Hop | One link followed on demand to open one page | Progressive disclosure | An `@import`, which loads at once |
| CI | Continuous integration: automated checks that run on each change | Pipeline | A code review |
| Path-scoped rule | A Claude Code rule file that loads only when the agent works on matching files | On-demand instructions | A rule that is always loaded |
| KiB | 1,024 bytes | Kibibyte | KB (1,000 bytes) |

## 1. The problem

Every line of AGENTS.md is sent on every run. More lines cost more tokens and may lower adherence. So how short must it be, and what goes in the pages one hop away?

## 2. What the lecturer shows

![The lecturer's AGENTS.md map](img/agents-md-map-slide.png)

```mermaid
flowchart LR
    A["AGENTS.md<br/>20 lines, CI-capped<br/>a map, not the docs"]
    A --> CT["docs/contributing/index.md<br/>setup, testing, decisions, friction log"]
    A --> PR["docs/principles/index.md<br/>one page per principle,<br/>each says when to open it"]
    CT --> DE["decisions/ 0001-0075<br/>the veto list"]
    CT --> FL["friction-log.md"]
    CT --> CL["cleanup-after-migrations.md"]
    PR --> P1["cleanup.md"]
    PR --> P2["lean-agent-context.md<br/>keep the entry map tiny"]
    PR --> P3["two-way-doors.md"]
    style A fill:#d44,stroke:#d44,color:#fff
    style DE fill:#2a7,stroke:#2a7,color:#fff
```

- **Important:** an index page at each level, every hop says when to open it, the decisions folder is part of the same system, and CI enforces the size.
- **Not important:** the highlight on `cleanup.md`, the webcam, the Chrome frame.
- **Lecturer's line:** "Agents open only the page the task touches."

## 3. What others say about size

| Source | What it says about size | Kind |
|---|---|---|
| [Claude Code memory](https://code.claude.com/docs/en/memory.md) | Target under 200 lines per CLAUDE.md. Longer files "consume more context and reduce adherence". A warning shows at 40,000 characters per file (200K window) | Vendor, soft target |
| [Codex AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md.md) | Stops adding files once the combined size reaches `project_doc_max_bytes`, 32 KiB by default. Raise it or split across nested directories | Vendor, hard byte limit |
| [agents.md](https://agents.md) | No size rule. Put another AGENTS.md in each package, and the nearest file wins | Open format |
| [ETH Zurich paper](https://arxiv.org/abs/2602.11988) | Context files do not generally improve task success and add over 20% cost. Instructions are followed. Repository overviews are not helpful. Useful for non-standard practices | Research |
| [HumanLayer blog](https://www.humanlayer.dev/blog/writing-a-good-claude-md) | Under 300 lines, shorter is better, its own root file under 60 (search summary, page not read) | Practitioner |

None sets 20 lines. The vendors count lines or bytes as a budget, and the paper says what to spend it on.

## 4. Where I land

- **I keep the map.** A short entry file with links is what Claude Code advises: move what matters for only part of the code out of the always-loaded file.
- **I set no line cap.** A line count measures size, not content. Long lines pass it, and a one-line rule I need fails nothing.
- **Some rules must always load.** My own AGENTS.md has 72 lines: never read secrets, no installs without a yes, voice, fact-check. A 20-line cap would push them one hop away, where the agent may never open them.
- **My test for each line:** can the agent find this in the repo or the code? If yes, cut it. If it is a non-standard practice or a hard limit, keep it. The paper supports this.
- **The ceiling is the vendor's number,** about 200 lines in Claude Code and 32 KiB in Codex. Below it, content decides.
- **A hop must be real.** A plain link is read on demand. Claude Code's `@path` import loads with the file, so it organizes but does not save context.

```mermaid
flowchart TD
    L["A line in AGENTS.md"] --> Q1{"Can the agent find it<br/>in the repo or code?"}
    Q1 -->|yes| CUT["Cut it"]
    Q1 -->|no| Q2{"Must it apply to<br/>every task?"}
    Q2 -->|yes| KEEP["Keep it in AGENTS.md"]
    Q2 -->|no| HOP["Move it one hop away,<br/>with a line on when to open it"]
    style CUT fill:#d44,stroke:#d44,color:#fff
    style KEEP fill:#2a7,stroke:#2a7,color:#fff
```

## Cautions

- The ETH result is about repository-level context files on coding benchmarks. It is not a measurement of my notes repo.
- I have not measured whether my agent opens the linked pages when it should.

## Summary

A map-style entry file is standard advice. A hard 20-line cap is the lecturer's own rule, and I do not adopt it. I cap the content by two questions, can the agent find this itself, and must it apply to every task, and I stay under the vendor ceilings.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The entry file is a short map, detail one hop away | **Agrees** | [Claude Code memory](https://code.claude.com/docs/en/memory.md), [agents.md](https://agents.md) | 2026-12-13 |
| 2 | CI caps AGENTS.md at 20 lines | **Lecture-specific (opinion)**. No vendor sets a line count this low | [Claude Code memory](https://code.claude.com/docs/en/memory.md), [Codex](https://developers.openai.com/codex/guides/agents-md.md) | 2026-12-13 |
| 3 | Agents open only the page the task touches | **Agrees, with a condition**: only plain links are on demand, `@path` imports load at once | [Claude Code memory](https://code.claude.com/docs/en/memory.md) | 2026-12-13 |
| 4 | A tiny entry file helps | **Agrees in direction**: context files add over 20% cost and overviews do not help | [arXiv 2602.11988](https://arxiv.org/abs/2602.11988) | 2026-12-13 |
| 5 | Codex truncates silently over the limit | **Unverified**. The docs say it stops adding files. "Silent" comes from a third-party page. Verify before presenting | [Codex](https://developers.openai.com/codex/guides/agents-md.md) | 2026-12-13 |
| 6 | An AGENTS.md cuts agent output tokens by about 20% | **Unverified**. Search summary of arXiv 2601.20404, page not read. Verify before presenting | [arXiv 2601.20404](https://arxiv.org/abs/2601.20404) | 2026-12-13 |

## Sources

- The lecturer's slide, copied to `img/agents-md-map-slide.png`. The claims in section 4 are my own reasoning.
- [Claude Code memory](https://code.claude.com/docs/en/memory.md), [Codex AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md.md), [agents.md](https://agents.md)
- [Evaluating AGENTS.md, ETH Zurich](https://arxiv.org/abs/2602.11988) (abstract read), [HumanLayer: Writing a good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md) (search summary)
