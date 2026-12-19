# 17. AI Factory & Code Lenses: one graph, a few lenses, three zoom levels and counts that must add up

> I keep one graph of items and links, look at it through a few lenses, zoom through three levels, and check that counts add up. Research on code graphs for agents supports the lens (a task-sized region), and warns that a view can be stale or wrong.

Related: [15 One map with zoom levels](15_One_Map_With_Zoom_Levels_Counts_And_A_Lens_Lets_Me_Move_Between_Levels.md) · [14 Five tools compared](14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) · [02 AGENTS.md is a map](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) · [10 DDD over ADRs](10_DDD_Over_ADRs_Works_When_The_Domain_Is_Complex_And_Code_Can_Carry_The_Model.md) · [W3 L1 01 Coder, engineer, product engineer](../Week3_Lecture_1_Product_Engineering/01_Coder_Engineer_Product_Engineer.md) · [Choose my lenses and read the code-graph tools](../notes_for_later_use/2026-12-13-choose-my-lenses-and-read-code-graph-tools-s03e02-note-17.md)

Source: the zoom-level figure in note 15, the C4 model, and the abstracts of three 2026 arXiv papers on code graphs for agents. Checked 2026-12-13. I installed and ran no tool.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| AI factory (my usage) | The setup in which agents build software under my control | Software factory | NVIDIA's "AI factory", which is compute infrastructure, see [W3 L1 note 01](../Week3_Lecture_1_Product_Engineering/01_Coder_Engineer_Product_Engineer.md) |
| Knowledge graph | Items (nodes) and typed links (edges) between them | Graph database | A diagram |
| Node, edge | An item, and a link such as "belongs to" or "touches" | Vertex, relation | A page, a hyperlink |
| Zoom level | Depth in the parent-child tree: plant, module, place | Level of abstraction | Screen zoom |
| Lens | A saved way to group the same nodes, such as by place, work, journey or day | Facet, view | A filter that drops nodes |
| Orphan | A node with no parent or no incoming link | Dangling item | A deleted node |
| Stale view | A view built before the code or notes changed | Outdated index | A wrong answer |
| Code graph | A graph of functions, classes and calls built from source | Call graph | A UML diagram |

I use the title's wording at my own choice. Where it matters, I say "software factory" for the process.

## 1. The problem

I move from the whole to a detail and back. I must not lose the place, and I must not miss a topic. An agent reading my repository has the same problem and a limited context.

## 2. The model

```mermaid
flowchart TD
    N["Nodes: every item has an id, a type and one parent"] --> E["Edges: belongs to, touches, implements, decided by"]
    E --> Z["Zoom: depth in the parent tree, three levels"]
    E --> L["Lens: a saved grouping of the same nodes"]
    Z --> S["Page state: lens, zoom, path"]
    L --> S
    S --> C{"Coverage: do counts add up, is any node orphaned?"}
    style C fill:#d44,stroke:#d44,color:#fff
```

| | My course repository | A work codebase |
|---|---|---|
| Level 1 | Root `README.md` | System |
| Level 2 | Lecture `README.md` | Module |
| Level 3 | One note | Component |
| Node types | Note, reminder, skill, ADR, source | Module, component, ticket, PR, decision, journey |
| Edge types | `Related:` link, source link, "reminder for" | Calls, owns, touches, decided by |

## 3. Lenses

A lens changes the grouping and keeps the nodes. Every lens must cover every node, or say which nodes it leaves out.

| Lens | Groups by | Question it answers | Exists in my repo as |
|---|---|---|---|
| Place | Structure | Where does it live? | Folder and README grid |
| Topic | Keyword | Where else is this idea? | Keywords column |
| Tool | Skill, product, source | What did I read or install? | The reference-setup tables in the root README |
| Decision | ADR, guide rule | Why is it like this? | `docs/decisions/` and the AI Working Guide |
| Review | Date | What do I owe a check? | `notes_for_later_use/` |
| Work (code) | Ticket, PR | What changed, and for whom? | Not in this repo |
| Journey (code) | User flow | Which flows touch this? | Not in this repo |

These are my proposals. The lenses in the figure are places, work, journeys and days.

## 4. How I would not miss context

| Check | Catches |
|---|---|
| Every node has one parent | An orphan |
| Children add up to the parent's count | A missing or duplicated child |
| Every node appears in each lens, or is marked "not applicable" | A note with no keyword, a decision with no source |
| Every link resolves | A broken `Related:` line (I already run this) |
| "What touches this?" lists the incoming edges | A neighbour I forgot before changing something |
| Each view carries a build date | A stale view |

## 5. What the research says

| Paper (arXiv abstract) | Finding | Use for me |
|---|---|---|
| [Codebase-Memory](https://arxiv.org/abs/2603.27277), 2026-03 | A tree-sitter graph served over MCP gave 83% answer quality against 92% for file exploration, with ten times fewer tokens and 2.1 times fewer tool calls, on 31 repositories | A graph is cheaper and a little less accurate than reading files |
| [RepoAtlas](https://arxiv.org/abs/2609.16936), 2026-09 | A full graph is too dense to read. Selecting a task-relevant region under a budget and refreshing it raised the SWE-bench Verified resolve rate by 2.4 points, with 5.8% fewer input tokens | This is a lens: a region sized to the task, refreshed as I explore |
| [CodeNib](https://arxiv.org/abs/2607.25431), 2026-07 | An index can update without error and still be wrong. Symbol-level repair matched a rebuild on 13 of 24 held-out changes | A view needs a check against a rebuild, so I need the coverage and staleness checks |

I read the abstracts only. The papers are months old, and I did not reproduce a result.

## 6. Where the graph lives

| Option | For | Against |
|---|---|---|
| Plain Markdown: READMEs and `Related:` lines. A coverage script is proposed in note 15 and does not exist yet | The Markdown exists, nothing to install, agents read it | I maintain the grids, and the check is not running |
| A code-graph tool for work code | Built automatically from source | New, unverified here, and it needs my yes to install |

My proposal: Markdown for the course repository, and a read-first look at a code-graph tool for work code.

## Cautions

- A graph is only as complete as its source. An item I never listed is a mismatch only if another count catches it.
- A lens that hides nodes causes the problem it should prevent.
- Tools in this area are months old. I treat the papers as direction, not as proof for my codebase.

## Open questions

- Is the graph for the course repository, for a work codebase, or for both?
- Which three or four lenses do I keep?
- Do I write the coverage script, and where does it run?

## Summary

One graph, a few lenses, three levels and counts that add up. A lens is a task-sized region, which is what RepoAtlas tests. Because a view can be stale, I check it. I start with Markdown and read code-graph tools before I install any.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Codebase-Memory: 83% against 92% answer quality, ten times fewer tokens, 2.1 times fewer calls, 31 repositories | **Agrees** with the abstract | [arXiv 2603.27277](https://arxiv.org/abs/2603.27277) | 2026-12-13 |
| 2 | RepoAtlas: +2.4 points on SWE-bench Verified, 5.8% fewer input tokens | **Agrees** with the abstract | [arXiv 2609.16936](https://arxiv.org/abs/2609.16936) | 2026-12-13 |
| 3 | CodeNib: symbol-level repair reproduces the rebuild on 13 of 24 | **Agrees** with the abstract | [arXiv 2607.25431](https://arxiv.org/abs/2607.25431) | 2026-12-13 |
| 4 | C4 levels and their recommendation | **Agrees** | [c4model.com](https://c4model.com/), see [note 15](15_One_Map_With_Zoom_Levels_Counts_And_A_Lens_Lets_Me_Move_Between_Levels.md) | 2026-12-13 |
| 5 | "AI factory" means agent-built software | **Differs** from NVIDIA's usage | [W3 L1 note 01](../Week3_Lecture_1_Product_Engineering/01_Coder_Engineer_Product_Engineer.md) | 2026-12-13 |
| 6 | The lens set and the checks in sections 3 and 4 | **My own analysis** | none | 2026-12-13 |

## Sources

- The three arXiv abstracts above, [C4 model](https://c4model.com/), the figure in [note 15](15_One_Map_With_Zoom_Levels_Counts_And_A_Lens_Lets_Me_Move_Between_Levels.md)
- Sections 2 to 4 and 6 are my own reasoning.
