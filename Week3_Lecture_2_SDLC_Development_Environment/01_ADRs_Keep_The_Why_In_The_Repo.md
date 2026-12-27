# 1. ADRs keep the why in the repo, and the consequences are the part that matters

> I keep decisions in `docs/decisions/` as short, dated, never-rewritten records. The lecturer's template is three sections and half a page. Mine adds requirements, a comparison and a decision log, and puts the effort into consequences.

Related: [09 Principles and structure](09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) · [08 grill-with-docs](08_Grill_With_Docs_Interviews_The_Plan_And_Writes_The_Docs.md) · [02 AGENTS.md is a map](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) · [my template](../docs/decisions/template.md) · [the `write-adr` skill](../.claude/skills/write-adr/SKILL.md) · [docs README](../docs/README.md) · [W3L3 08 Product engineer position within the organization](../Week3_Lecture_3_AI_Native_Product_development/08_Product_Engineer_Position_Within_Organization.md) · [Primitive pages hold one rule each, the AI Work Guide h](03_Primitive_Pages_Or_An_AI_Work_Guide.md) · [The PR template asks for the door, and a one-way door m](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [DDD over ADRs works when the domain is complex and the ](10_DDD_Over_ADRs_Works_When_The_Domain_Is_Complex_And_Code_Can_Carry_The_Model.md) · [The show-me skill replaces prose with the smallest visu](12_Show_Me_Skill_Replaces_Prose_With_The_Smallest_Visual.md) · [An interactive review page lets me judge a change befor](13_An_Interactive_Review_Page_Lets_The_Human_Judge_A_Change_Before_It_Is_Built.md) · [One map with zoom levels, counts and a lens lets agent ](15_One_Map_With_Zoom_Levels_Counts_And_A_Lens_Lets_Me_Move_Between_Levels.md) · [Try grill-with-docs on a real plan](../notes_for_later_use/2026-12-13-try-grill-with-docs-on-a-real-plan-s03e02-note-08.md) · [W3 L5 09 Where the lesson goes](../Week3_Lecture_5_Product_That_Learns_After_Release/09_Every_Activity_Ends_With_Where_Did_The_Lesson_Go.md)

Source: the lecturer's slide "One template for every decision" (8/12, his repo `kentcdodds/kody`) and his decision-record figure, the MADR 4.0.0 release and template, and the pages in Sources. Checked 2026-12-13.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| ADR | Architecture Decision Record: a short document for one decision, with its context and consequences | Decision record | Design doc, which proposes before the decision |
| MADR | Markdown Any Decision Records: a template and naming guide for ADRs (from 3.0.0 "Any", before that "Architectural") | | An ADR tool |
| Supersede | A new ADR replaces an old one. The old one is linked, not edited | Deprecate | Delete |
| FR / NFR | Functional requirement (what the system does) / non-functional requirement (how well: latency, cost, security) | Quality attributes | Acceptance criteria of one ticket |
| Revisit-if | The concrete condition that reopens a decision | Trigger, review date | A calendar reminder |
| Decision log | A table at the end of one ADR: date, what changed, by whom, why | Change history | Git history, which records every edit |
| Runbook | Steps to operate or fix one thing | Playbook | An ADR, which explains why |
| Exit criterion | A dated, measurable readout that ends a decision | Revisit trigger | A reminder to look again |
| Declined record | An ADR that records something ruled out, so it is not proposed again | Rejected ADR | A superseded one |

## 1. The problem

Months later nobody remembers why the system looks this way, and an agent cannot ask. Where do the reasons live so that people and agents find them, and how big may one record be?

## 2. Three questions, three folders

```mermaid
flowchart TD
    D["docs/<br/>README.md and AGENTS.md as the map"] --> A["architecture/<br/>overview.md<br/>What is it now?"]
    D --> R["runbooks/<br/>How do I operate or fix it?"]
    D --> X["decisions/<br/>template.md, README.md index<br/>Why is it this way?"]
    X --> F["YYMMDD-title.md<br/>one ADR, never rewritten"]
    style X fill:#d44,stroke:#d44,color:#fff
    style F fill:#2a7,stroke:#2a7,color:#fff
```

- **Architecture and runbooks are edited in place** and stay true. **ADRs are append-only.** Mixing them makes both unreliable.
- A change that contradicts an accepted ADR needs a superseding ADR first, then an edit to `overview.md`.
- `docs/AGENTS.md` is a map in the sense of [note 02](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md).

## 3. The lecturer's template, MADR and mine

![The lecturer's ADR template](img/adr-template-slide.png)

- **Important in the slide:** only three sections, the record is usually a product-shaped "no", `revisit-if` is concrete, context is written after the decision, and it lists what not to record: a layout or UI tweak, a library pick the code already encodes, or "because a PR shipped".
- **Not important:** the webcam, the Chrome frame, the status comment syntax.

| | Lecturer | MADR 4.0.0 | Mine |
|---|---|---|---|
| Size | 23 lines, "half a page" | Full, minimal and bare variants | Full, with optional parts |
| File name | `NNNN-slug.md` | `NNNN-title.md` | `YYMMDD-title.md` |
| Sections | Context, Decision, Consequences | Context, Drivers, Options, Outcome, Consequences, Confirmation, Pros and cons, More information | Executive summary, requirements (FR, NFR), options table, decision, consequences, decision log |
| Front matter | Status, date | Status, date, decision-makers, consulted, informed | Status, date, decision-makers, supersedes |
| Consequences | What stays simple, what gets harder, revisit-if | Good and bad bullets | Better, worse, risks, follow-up, revisit-if |
| When not to write | Stated | Not stated | Not stated yet |

### The lecturer's second figure: what the agent no longer has to ask

![The lecturer's decision-record figure](img/decision-record-what-the-agent-no-longer-asks.png)

```mermaid
flowchart LR
    O["Owner explains<br/>a choice"] --> W["Agent writes<br/>the record"]
    W --> R["Next agent reads it<br/>before coding"]
    R --> C["Change fits, or a new record<br/>replaces the old one"]
    C --> O
    style W fill:#d44,stroke:#d44,color:#fff
    style R fill:#d44,stroke:#d44,color:#fff
```

- **Important:** a `decisions/` folder with `0000-template`, numbered records (`no-...`, `declined-...`) and a `historical/` folder. The record has a header (number, title, status, date), Context, Decision "with paths to the code", Consequences (trade-offs, what it rules out, when to revisit) and a dashed, optional **Exit criterion**, "a measurable readout that ends it". The agent writes the record, and the next agent reads it before coding.
- **Not important:** the red dots, the dotted corner.

Each record part answers a question the agent would otherwise ask, and my template covers it unevenly:

| The agent no longer asks | Record part | In my template |
|---|---|---|
| Was this already declined? | Status, title | Yes: status `rejected` |
| Is this still in force? | Status | Yes: status and decision log |
| Why is it like this? | Context | Yes: context and requirements |
| What shape must stay? | Decision, with paths to the code | No field for paths to the code |
| What must I leave alone? | Consequences: what it rules out | Partly: "what gets worse", no line for parts that look redundant but are deliberate |
| When does this end? | Exit criterion | Partly: "when to revisit" is a trigger, not a measurable readout |

The three gaps are my analysis of my template against the figure.

## 4. What I changed and why

| Change | Reason | Backed by |
|---|---|---|
| Date prefix `YYMMDD` (`261225` is 25 Dec 2026) | Files sort by time. Two branches cannot pick the same next number. This reason is mine | MADR sets no rule for this |
| FR and NFR section | A decision is judged against requirements, so they come before the options | My own |
| One comparison table | Records the alternatives that were ruled out | Azure: an ADR documents the alternatives ruled out |
| Consequences as the main section | The consequences become the context of the next decision. Lecturer: what gets harder, and revisit-if | Nygard, lecturer |
| Executive summary on top | The key points first, details later | Fowler: "inverted pyramid" |
| Decision log | Updates stay visible without rewriting the decision | Azure: append-only |
| ToC and glossary, optional | Only big ADRs need them | My own |
| Confirmation, required | Decision-makers at the top say who approved the text on a date. They do not say the decision was implemented or still holds. Confirmation names the check, who runs it, when, and when it was last confirmed | MADR template: "how the implementation / compliance of the ADR can/will be confirmed", included in many ADRs |

## 5. Industry check

- **Where:** in the repo of the code, often `doc/adr` (Fowler). MADR says `docs/decisions`. Multi-repo systems cannot keep them next to the code (Red Hat).
- **Size:** "a couple of pages" (Fowler). The lecturer says half a page. My template is longer than both when every part is filled.
- **Change:** never modified when the decision changes. Link a superseding record (Fowler, Azure).
- **Style:** full sentences, not fragments (Nygard).

## Cautions

- My full template can grow past two pages. A long ADR is read less.

## Open questions

- Should the skill add the lecturer's two rules: write after the decision, and skip UI tweaks, library picks the code already shows, and "because a PR shipped"?
- Should there be two tiers: the lecturer's three sections for small decisions, the full template for big ones?
- Should my template get paths to the code in the decision, a line for deliberate-looking redundancy, and a measurable exit criterion beside the revisit trigger?

## Summary

Decisions live in the repo, one file each, dated and never rewritten. The consequences and the revisit-if are the part worth effort. MADR 4.0.0 gives the skeleton, the lecturer's slide gives the discipline of when not to write one.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | ADRs live in the code repo | **Agrees** | [Fowler](https://martinfowler.com/bliki/ArchitectureDecisionRecord.html), [MADR](https://adr.github.io/madr) | 2026-12-13 |
| 2 | An accepted ADR is not edited, it is superseded | **Agrees** | [Fowler](https://martinfowler.com/bliki/ArchitectureDecisionRecord.html), [Azure Well-Architected](https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record) | 2026-12-13 |
| 3 | An ADR is short | **Agrees**: "a couple of pages". The lecturer's half page is stricter | [Fowler](https://martinfowler.com/bliki/ArchitectureDecisionRecord.html) | 2026-12-13 |
| 4 | Record the alternatives ruled out | **Agrees** | [Azure Well-Architected](https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record) | 2026-12-13 |
| 5 | Consequences feed later decisions | **Agrees** | [Nygard](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) | 2026-12-13 |
| 6 | Date prefix instead of a number | **Lecture-specific, my choice**. MADR names files with a number | [MADR](https://adr.github.io/madr) | 2026-12-13 |
| 8 | A dated exit criterion, paths to the code and a `historical/` folder in a record | **Lecture-specific**. MADR 4.0.0 has a Confirmation part for checking compliance, which is a different purpose | `img/decision-record-what-the-agent-no-longer-asks.png`, [MADR 4.0.0 template](https://github.com/adr/madr/tree/4.0.0/template) | 2026-12-13 |
| 7 | The `architecture/`, `runbooks/` split | **Unverified**. No source read for it. Verify before presenting | none | 2026-12-13 |

## Sources

- [MADR 4.0.0 release](https://github.com/adr/madr/releases/tag/4.0.0) and its [template](https://github.com/adr/madr/tree/4.0.0/template), read
- [Nygard, Documenting architecture decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions), [Fowler](https://martinfowler.com/bliki/ArchitectureDecisionRecord.html), [Azure Well-Architected](https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record), read in part
- [Red Hat](https://www.redhat.com/architect/architecture-decision-records), search summary
- The lecturer's slides, copied to `img/adr-template-slide.png` and `img/decision-record-what-the-agent-no-longer-asks.png`. Sections 2 and 4 are my own reasoning.
