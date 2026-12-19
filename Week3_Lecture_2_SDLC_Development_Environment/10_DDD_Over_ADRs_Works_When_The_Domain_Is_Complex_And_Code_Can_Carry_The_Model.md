# 10. DDD over ADRs works when the domain is complex and the code can carry the model

> The lecture's second example says Effect Schemas and heavy DDD let the codebase describe the product, so agents need fewer decision records. Microsoft and practitioners say DDD pays off only for complex domains, and none gives a numeric threshold.

Related: [09 Principles and structure](09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) · [01 ADRs keep the why](01_ADRs_Keep_The_Why_In_The_Repo.md) · [02 AGENTS.md is a map](02_AGENTS_md_Is_A_Map_Without_A_Hard_Line_Cap.md) · [05 Enforcement has levels](05_Enforcement_Has_Levels_And_Text_Is_The_Weakest.md) · [08 grill-with-docs](08_Grill_With_Docs_Interviews_The_Plan_And_Writes_The_Docs.md) · [One map with zoom levels, counts and a lens lets agent ](15_One_Map_With_Zoom_Levels_Counts_And_A_Lens_Lets_Me_Move_Between_Levels.md) · [AI Factory & Code Lenses](17_AI_Factory_And_Code_Lenses.md)

Source: the lecture's summary of Joel Hooks, Effect and the CAFE reference app, Microsoft's .NET architecture guide, Fowler, two 2026 practitioner articles. Checked 2026-12-13.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| DDD | Domain-Driven Design: model the business in code, using the business's own words | Model-driven design | A folder layout |
| Domain model | The entities, values and rules of the business, written as code | Business model | A database schema |
| Ubiquitous language | One set of terms used by people and code | Glossary | Naming style |
| Bounded context | A boundary inside which one model and one vocabulary hold | Module, subdomain | A microservice |
| Effect Schema | A TypeScript library feature: describe data once, and get the type, validation and encode and decode from it | Zod-like schema | A database schema |
| CAFE | Cloudflare, Alchemy, Foldkit, Effect, a TypeScript stack | | A framework |
| Agent-first | A repository arranged so agents can work in it by default | | An AI product |
| ADR | Architecture Decision Record, see [note 01](01_ADRs_Keep_The_Why_In_The_Repo.md) | Decision record | A domain model |

## 1. The problem

[Note 09](09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) moved rules into structure. DDD goes further: the code states what the product is. When does that replace decision records, and from what scale is it worth the effort?

## 2. What the sources say

| Claim | Where it holds | Verdict |
|---|---|---|
| Effect Schema defines a type once and gives validation, decode and encode. `Schema.Class` makes a class that is also a schema, and `Schema.brand` makes a branded type such as `UserId` | [Effect docs, v4](https://effect.website/) via Context7 | **Agrees** |
| A shared vocabulary steers an agent. Agents look for the names I give them, and may merge similar entities, so I must say they are separate | [Three Dots Labs](https://threedots.tech/post/ddd-and-ai-coding/), 2026-08-20 | **Practitioner opinion** |
| Each bounded context needs its own vocabulary, kept in `CLAUDE.md`, `AGENT.md` or a `domain-terms.md` | [AWS on DEV](https://dev.to/aws/your-agent-keeps-using-that-word--4g36) | **Practitioner opinion** |
| Bounded contexts exist because one unified model gets harder as the domain grows | [Fowler, Bounded Context](https://martinfowler.com/bliki/BoundedContext.html) | **Agrees** |
| The CAFE reference app is built by agents, test-first, in parallel worktrees, with a preview deployment and a demo video per PR. Its instructions are in `AGENTS.md` | [Effect-TS/cafe README](https://github.com/Effect-TS/cafe) | **Agrees** |
| Joel Hooks says Effect Schemas and heavy DDD describe the shape of the product | the lecture's summary | **Unverified**. I could not read his post. His public repo is [rat-stack](https://github.com/joelhooks/rat-stack), which has a CAFE page (PR 69) |

## 3. Where it is worth starting

No source I read gives a size, such as a number of developers or lines. Each gives signals.

| Source | Signal that DDD is worth it | Signal that it is not |
|---|---|---|
| [Microsoft, DDD-oriented microservice](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice) | Complex microservices with significant business rules | A CRUD service: "managed with simpler approaches" |
| [Three Dots Labs](https://threedots.tech/post/ddd-and-ai-coding/) | Complex projects kept for months or years, where teams struggle | "No reason to use advanced patterns in pet projects or CRUDs" |
| [Fowler](https://martinfowler.com/bliki/BoundedContext.html) | Large models, many teams, a word like "meter" with several meanings | One small model that is still unified |

```mermaid
flowchart TD
    Q["Does the domain have<br/>real business rules?"] -->|no, CRUD| S["Simple layers, no DDD"]
    Q -->|yes| V["Do terms mean different things<br/>to different teams?"]
    V -->|no| L["Light DDD: shared glossary, types, branded values"]
    V -->|yes| B["Bounded contexts, a vocabulary each"]
    L --> E["Encode rules where a tool can check them"]
    B --> E
    E --> A["ADRs only for one-way choices the code cannot show"]
    style S fill:#d44,stroke:#d44,color:#fff
    style A fill:#2a7,stroke:#2a7,color:#fff
```

## 4. DDD, ADRs and principles

| | ADR | Principle | DDD in code |
|---|---|---|---|
| Says | Why one choice was made | How to work | What the product is |
| Checked by | Review, Confirmation | The agent naming it | Compiler, schema, tests |
| Costs | Context if loaded | A short skill | Design effort up front |
| Fails when | Nobody updates it | Agent ignores it | The model is wrong or too heavy |
| Best at | One-way choices, audit | Habits | Rules inside a complex domain |

The model captures what the code is. It does not capture why I rejected another design, so an ADR still holds the rejected options.

## 5. For my setup

My proposals, built on the sources above.

- **This repository is not a DDD case.** It holds notes. My glossary-first notes and the glossary in each note already do the ubiquitous-language job.
- **At work, the question is the domain, not the team size.** I would start light, with a glossary per context and branded or typed values, once one word means two things to two teams.
- **Keep the Confirmation link.** When a decision is encoded as a schema or type, its ADR names that check ([note 01](01_ADRs_Keep_The_Why_In_The_Repo.md)).

## Cautions

- Joel Hooks's own claims are unverified. The CAFE evidence is Effect's reference app, not his.
- Effect and Foldkit are young, and the CAFE page of rat-stack shows a version bump every few days. I treat versions as short-lived.
- A heavy domain model is a cost. An agent can also generate code that breaks domain rules, which one 2026 arXiv paper reports (2605.01160, read through a search summary, verify before presenting).

## Open questions

- Which domain at work has terms that differ between teams, so a bounded context would pay off?
- Can I test it: the same task on a code area with and without the domain model and decision folder?
- Does Effect Schema help my agents more than plain types, or only in a codebase already built on Effect?

## Summary

DDD in code can replace many ADRs where the domain is complex and tools can check the model. Below that, a glossary and a few ADRs are enough. No source gives a number, only signals.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | DDD should be applied only to complex microservices with significant business rules | **Agrees** | Microsoft page above, text read | 2026-12-13 |
| 2 | Effect Schema defines data once and gives type, validation and codec | **Agrees** | Effect docs via Context7 | 2026-12-13 |
| 3 | A glossary and bounded contexts steer coding agents | **Practitioner opinion**, no measurement | Three Dots, AWS | 2026-12-13 |
| 4 | Joel Hooks: Effect Schemas and heavy DDD replace ADRs | **Unverified** | the lecture | 2026-12-13 |
| 5 | A numeric scale where DDD starts | **Not found** | none | 2026-12-13 |

## Sources

- [Effect](https://effect.website/), [Effect-TS/cafe](https://github.com/Effect-TS/cafe), [joelhooks/rat-stack](https://github.com/joelhooks/rat-stack)
- [Microsoft](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice), [Fowler](https://martinfowler.com/bliki/BoundedContext.html), [Three Dots Labs](https://threedots.tech/post/ddd-and-ai-coding/), [AWS on DEV](https://dev.to/aws/your-agent-keeps-using-that-word--4g36)
- Sections 4 and 5 are my own reasoning.
