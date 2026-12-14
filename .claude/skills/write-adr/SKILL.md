---
name: write-adr
description: Write an Architecture Decision Record (ADR) in docs/decisions/. Use when the user asks to record, document or write up an architectural or technical decision, or to supersede an earlier one.
---

# Write an ADR

Use `docs/decisions/template.md` as the skeleton. Read it each time. Do not copy it into this skill. It is based on MADR 4.0.0 (Markdown Any Decision Records, adr.github.io/madr) and adjusted: a date-prefixed file name, an explicit FR / NFR section, a comparison table, an expanded Consequences section, an Executive Summary, an optional Table of Contents and Glossary, and a Decision Log in place of More Information.

## Where and how to name

- Folder: `docs/decisions/`. Read `docs/AGENTS.md` and `docs/README.md` first.
- File name: `YYMMDD-kebab-case-title.md`. `261225` means 25 December 2026. Files sort by date.
- Two ADRs on one day sort by title. That is fine.
- Never edit an accepted ADR to change the decision. Write a new one, set `supersedes:` in it, and set the old one's status to `superseded by <file name>`.
- Add the new ADR to the table in `docs/decisions/README.md`.

## What to focus on

1. **Requirements.** List the functional requirements (FR) and non-functional requirements (NFR) the decision must satisfy. Give NFRs a number or a hard limit when possible. If the user gave none, ask. Do not invent them.
2. **Options compared.** Two to four real options in the comparison table, scored against those FR and NFR rows. Do not write a straw-man option to make the winner look good.
3. **Consequences. This is the main section.** Most of the effort goes here:
   - what gets better, tied to a requirement;
   - what gets worse or harder (cost, lock-in, operations, new failure modes);
   - risks, each with a mitigation or an early warning sign;
   - follow-up work the decision creates;
   - the concrete trigger that reopens the decision.

   A Consequences section with only good items is incomplete. Ask the user for the downsides if you cannot find them.

## Other sections

- **Executive Summary:** always present, written last. Problem, decision, main cost, revisit trigger. Three to five lines.
- **Table of Contents and Glossary:** optional. Keep them for big ADRs, where they help navigation. Remove them from small ADRs.
- **Confirmation:** always present. Names the check that shows the decision is implemented and still holds, who or what runs it, when, and the date it was last confirmed with a link to the evidence. Before the decision is implemented, write `not yet confirmed: the decision is not implemented`. A name in the front matter says who approved the text, not that the decision holds.
- **Decision Log:** every update to the ADR (status change, wording fix, new link) gets a row: date, what changed, by whom, why. A changed decision is not a log row. It is a new ADR.

## Rules

- Write from the facts the user gave. Mark anything unverified as "verify before presenting" and cite the source.
- Keep it short: one screen per section. Plain words.
- Remove optional sections that have nothing in them (More Information). Confirmation is never removed. Leave no placeholders.
- No business secrets, customer data or credentials. Abstract them.
- Set `status: proposed` on a new ADR. The user accepts it.
