# 11. The anatomy skill draws an idea as a working machine, and it costs hours and a toolchain

> `anatomy` builds interactive isometric figures in which a real-looking machine is the explanation. It is a heavy skill for a few polished figures, not a daily tool. I keep a read-only copy to review.

Related: [12 show-me](12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) · [09 Principles and structure](09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) · [02 AGENTS.md is a map](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) · [02 PR review skill blueprint](../Week3_Lecture_3_AI_Native_Product_development/02_PR_Review_Skill_Blueprint.md) · [An interactive review page lets me judge a change befor](13_An_Interactive_Review_Page_Lets_The_Human_Judge_A_Change_Before_It_Is_Built.md) · [Tools for showing a change](16_Show_Diff_Change_Tools.md) · [Review the anatomy skill copy](../notes_for_later_use/2026-12-13-review-anatomy-skill-copy-s03e02-note-11.md)

Source: [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy), MIT, commit `1482e846` (2026-10-18), the page [skills.wheresryan.sh/anatomy](https://skills.wheresryan.sh/anatomy) (the page itself I did not read, only the repository). I read `SKILL.md` (185 lines) and the file list. I did not install or run it. Checked 2026-12-13.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Anatomy | An agent skill that builds one interactive figure of a concept as a physical machine | Explorable explanation | A medical diagram |
| Isometric | A drawing from a fixed angle without perspective, so parallel lines stay parallel | Axonometric | 3D rendering |
| SVG | A vector image written as text | Vector graphics | A bitmap |
| WebGL | A browser API for GPU graphics, used here for light and shadow layers | | A game engine |
| Figure, Hero, Epic | The three sizes the skill uses: 40–80 parts, 80–150 parts, more | T-shirt sizing | Severity |
| Kit | The skill's own library of drawing helpers in `kit/` | | A package I install |
| Audit | A script that proves the geometry is consistent, at rest and in motion | Visual lint | A security audit |

## 1. The problem

Prose and flat diagrams explain some ideas badly: caches, shared GPU contexts, separable blurs. Can an agent produce a figure the reader recognises at once, with numbers that come from a model?

## 2. How it works

```mermaid
flowchart TD
    S["1 Size it: Figure, Hero or Epic"] --> T["2 Truth first: real numbers in a small model"]
    T --> O["3 Invent an object whose working is the concept"]
    O --> P["4 Parts list, 40 or more"]
    P --> G["5 to 7 Plan, build geometry, paint back to front"]
    G --> F["8 and 9 Frame it, make it live"]
    F --> V["10 Verify: captures, audit to zero, line check, 4x close-ups"]
    V -->|"a bare region"| P
    style T fill:#2a7,stroke:#2a7,color:#fff
    style V fill:#d44,stroke:#d44,color:#fff
```

Its one rule: "The object is the explanation." Its examples map a cache key to a pin-tumbler lock, and seven render targets to a chest of seven drawers.

## 3. Cost and risk

| Item | What the skill says |
|---|---|
| Time | Figure under an hour, Hero 2–4 hours, Epic 6 hours or more, which it will not start without the user's choice |
| Needs | Node.js 20.10 or newer, and Chrome or Chromium for the checks |
| Runs | `node` build scripts and headless Chrome scripts (`capture`, `drive`, `lines`, `print`) |
| Size | `SKILL.md` is 33 KB. The repository holds about 700 KB of kit scripts, 310 KB of references and 25 MB of examples |
| Agents | Written for Claude Code. Antigravity, OpenCode, Codex and MiniMax Code are listed as compatible |

## 4. Against my needs

| | anatomy | My `explainer` skill | Mermaid in a note |
|---|---|---|---|
| Output | A polished interactive figure | A diagram or chart in one HTML file | A small diagram in Markdown |
| Effort | Hours | Minutes | Seconds |
| Fits a note repo | No, the output is a large HTML page | Sometimes | Yes, my rule |
| Fits | A site, a talk, a signature figure | A shareable page | Everyday notes |

My view: I would use it for one or two figures I present, not for notes. It does not help with my agent's reliability.

## Cautions

- **Not reviewed beyond `SKILL.md` and the examples.** My copy has `SKILL.md` and the eight examples it names (25 MB). It omits `kit/`, `scripts/` and `references/`. A real review needs them and my yes to install.
- **Popularity is not review.** Search results report thousands of stars within days. I could not confirm that, and the repository's own count is only a count.
- The skill tells the agent to take hours and to run scripts. Under my AGENTS.md rule this needs a yes.

## Open questions

- Is there a concept in my course where a machine metaphor beats a Mermaid diagram?
- Does the output work as a slide, or only as a page?
- Are the audit scripts safe to run on my laptop?

## Summary

`anatomy` turns an idea into a crafted, interactive machine, at the cost of hours, Node and Chrome. I keep it for a rare figure and review it later.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | MIT licence | **Agrees** | `LICENSE` in the repository, copied | 2026-12-13 |
| 2 | Needs Node 20.10+ and Chrome | **Agrees** | `SKILL.md` front matter | 2026-12-13 |
| 3 | Sizes and times (Figure, Hero, Epic) | **Agrees** | `SKILL.md`, workflow step 1 | 2026-12-13 |
| 4 | Works in Claude Code and four other agents | **Unverified**. The skill says so, I did not test | `SKILL.md` | 2026-12-13 |
| 5 | Thousands of stars in days | **Unverified**. Secondary pages | search results | 2026-12-13 |

## Sources

- [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy), my copy in `.claude/skills/anatomy/`
- Section 4 is my own reasoning.
