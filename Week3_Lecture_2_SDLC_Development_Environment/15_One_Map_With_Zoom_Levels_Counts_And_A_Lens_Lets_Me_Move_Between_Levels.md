# 15. One map with zoom levels, counts and a lens lets agent and developer move between levels

> A figure shows a system as three zoom levels (plant, module, place) with a breadcrumb, four lenses over the same data, counts at every level and a "what touches this?" button. The counts are what stop me from missing a topic. C4 describes the same idea for software architecture.

Related: [17 AI Factory & Code Lenses](17_AI_Factory_And_Code_Lenses.md) · [14 Five tools compared](14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) · [12 show-me](12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) · [02 AGENTS.md is a map](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) · [01 ADRs keep the why](01_ADRs_Keep_The_Why_In_The_Repo.md) · [10 DDD over ADRs](10_DDD_Over_ADRs_Works_When_The_Domain_Is_Complex_And_Code_Can_Carry_The_Model.md) · [Add a coverage check to my READMEs](../notes_for_later_use/2026-12-13-add-a-coverage-check-to-my-readmes-s03e02-note-15.md) · [Choose my lenses and read the code-graph tools](../notes_for_later_use/2026-12-13-choose-my-lenses-and-read-code-graph-tools-s03e02-note-17.md) · [W3 L4 04 The system-diff skill](../Week3_Lecture_4_Verify_Outcome/04_System_Diff_Skill.md)

Source: one figure I saved, the [C4 model](https://c4model.com/) site, Mermaid's C4 documentation through Context7. Checked 2026-12-13.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Zoom level | One depth of the same system: the whole, a part, a detail | Level of abstraction | Browser zoom |
| Breadcrumb | The path from the top to where I am, such as plant / module / place | Navigation path | A history of pages |
| Lens | A way to slice the same data: places, work, journeys or days | View, facet | A filter that hides data |
| Page state | A small record of focus: lens, zoom, path and what is lit | View state, URL state | Application state |
| Coverage count | The number shown at each level, so I can check that the children add up | Completeness check | A metric |
| C4 model | Four levels for software architecture: system, container, component, code | | A diagram tool |
| Container (C4) | An application or a data store | | A Docker container |

## 1. The problem

I need to go from the big picture to a detail and back without losing my place, and I must be sure nothing important is missing. The agent has the same need when it reads my repository.

## 2. What the figure shows

![Three zoom levels with a breadcrumb, four lenses, a page-state record and a what-touches-this button](img/zoom-levels-lens-and-page-state.png)

```mermaid
flowchart LR
    P["Plant<br/>14 modules, 88 places, 209 connections"] --> M["Module<br/>its places, each with a count"]
    M --> L["Place<br/>26 work items, 1 journey, 7 connections"]
    B["Breadcrumb: where I am"] -.-> L
    S["Page state: lens, zoom, path, what is lit"] -.-> L
    Q["What touches this?"] --> L
```

| Part | What it does |
|---|---|
| Three levels, left to right | High-level concepts to low-level details. The chosen item at one level opens the next |
| Breadcrumb | One line that says where I am, so I can climb back up |
| Lens: places 88, work 457, journeys 4, days 27 | The same system sliced by structure, tasks, user flows and time. Each lens shows its own count |
| Counts on every card | A level can be checked: the children should account for the parent |
| Page state | The position as a small record the page can read and write: lens, zoom, path, lit connections |
| What touches this? | A reverse lookup from the place I am on: its connections, journey and work items |

## 3. Why it helps me not to miss topics

| Mechanism | What it catches |
|---|---|
| A count per level | A child that nobody listed, or listed twice |
| Several lenses | A topic that exists in the work but has no place, or the other way round |
| "What touches this?" | The neighbours I did not think of before a change |
| A named path | Two people, or a person and an agent, point to the same spot |

## 4. How it maps to what I use

| Figure | C4 model | My repository |
|---|---|---|
| Plant | System context | Root `README.md` |
| Module | Container | Lecture `README.md` |
| Place | Component | One note |
| Work item | Code, usually generated | A section or a line |
| Lens | A diagram type: static, dynamic or deployment | A grid by keyword or by reminder |

C4 says the context and container diagrams are recommended for every team. The component diagram is optional, and the code level is "not recommended", because an IDE generates it on demand. So three levels are enough, and the lowest level comes from tools.

## 5. My proposals

- **Keep three levels** for a codebase and for a knowledge base. My repository already has them: root, lecture, note.
- **Add a coverage check.** A script compares the files in a folder with the rows in its `README.md` and reports a mismatch. It does what the counts do in the figure.
- **Give the agent the path and the count.** `docs/architecture/overview.md` is the first level. A per-module page is the second. [`AGENTS.md`](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) points to them.
- **Add a "what touches this" section** to the module page when the module has more than a few neighbours.
- **Draw the levels as Mermaid** (`C4Context`, `C4Container`, `C4Component`), or as a page from my `explainer` skill when a person must click through.

## Cautions

- The counts are only as good as the list they come from. An unlisted child is a mismatch only when something else counts it.
- Mermaid's C4 does not support sprites, tags, links or a legend, so clickable levels need another tool.
- I read the figure as a picture. I do not know the tool that made it, or whether the counts are computed.

## Open questions

- Which codebase at work has a module list I can count against its documentation?
- Is a coverage script for my READMEs worth writing, and may it live in the repository?
- Which tool can produce a clickable three-level view at work?

## Summary

Three zoom levels, a breadcrumb, counts that add up, several lenses and a reverse lookup make it hard to miss a topic. C4 gives the same levels, and my repository already follows them. The addition is a coverage check.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | C4 has four hierarchical levels: system, container, component, code | **Agrees** | [c4model.com](https://c4model.com/abstractions) | 2026-12-13 |
| 2 | Context and container diagrams are recommended, component and code are optional | **Agrees** | [system context](https://c4model.com/diagrams/system-context), [container](https://c4model.com/diagrams/container), [component](https://c4model.com/diagrams/component), [code](https://c4model.com/diagrams/code) | 2026-12-13 |
| 3 | Mermaid has C4 diagrams with no sprite, tag, link or legend support | **Agrees** | Context7, `/mermaid-js/mermaid`, `c4.md` | 2026-12-13 |
| 4 | The counts in the figure add up | **Unverified**. The figure is a picture | the figure | 2026-12-13 |
| 5 | Where the figure comes from | **Unverified** | none | 2026-12-13 |

## Sources

- [C4 model](https://c4model.com/) by Simon Brown, Mermaid C4 docs through Context7, the figure
- Sections 3 to 5 are my own reasoning.
