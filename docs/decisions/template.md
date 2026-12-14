---
status: proposed # proposed | accepted | rejected | deprecated | superseded by <YYMMDD-file-name>
date: YYMMDD # the day the status last changed, same format as the file-name prefix
decision-makers: [] # who decides
supersedes: # optional, file name of the ADR this one replaces
---

# {Short title: the problem solved and the solution found}

<!-- File name: YYMMDD-kebab-case-title.md, e.g. 261225-use-postgres-for-orders.md -->

## Executive Summary

<!-- Write this last. Three to five lines a reader can stop at: the problem, the decision, the biggest cost, the trigger to revisit. -->

* **Problem:** {one sentence}
* **Decision:** {one sentence}
* **Main cost:** {the worst consequence, in one sentence}
* **Revisit when:** {the concrete trigger}

## Table of Contents

<!-- Optional. Needed for big ADRs, where it helps the reader navigate. Remove it when the ADR fits on two screens. -->

* [Context and Problem Statement](#context-and-problem-statement)
* [Requirements](#requirements)
* [Options Compared](#options-compared)
* [Decision](#decision)
* [Consequences](#consequences)
* [Confirmation](#confirmation)
* [Decision Log](#decision-log)

## Glossary

<!-- Optional. Needed for big ADRs: define every term and acronym a new reader may not know. Remove it when there are none. -->

| Term | Meaning |
|---|---|
| {term} | {one-line definition} |

## Context and Problem Statement

{Two to four sentences. What forces the decision now? State the problem as a question. Name the scope: which components, services or boundaries it touches.}

## Requirements

### Functional (FR)

* {What the system must do because of this decision}

### Non-functional (NFR)

<!-- Measurable where possible: latency, throughput, availability, cost, security, supportability. -->

* {Quality attribute with a number or a hard limit}

## Options Compared

<!-- Two to four real options. "Do nothing" counts when it is a real option. -->

| Criterion | Option A: {title} | Option B: {title} | Option C: {title} |
|---|---|---|---|
| {FR 1} | | | |
| {NFR 1} | | | |
| Cost and effort | | | |
| Supportability (who runs it at 3 a.m.) | | | |

{One or two lines per option: what it is and why it was or was not chosen.}

## Decision

We chose **{option}**, because {the requirement it satisfies that the others do not}.

## Consequences

<!-- The main section. Spend most of the effort here. Be honest about the bad ones. -->

### What gets better

* {Consequence, tied to an FR or NFR above}

### What gets worse or harder

* {Cost, limit, lock-in, operational burden, new failure mode}

### Risks and what I do about them

* {Risk} → {mitigation or early warning sign}

### Follow-up work this creates

* {Migration, new runbook, new test, changed contract}

### When to revisit

{The concrete trigger that reopens this decision: a load number, a price change, a vendor change, a date.}

## Confirmation

<!-- Required. The decision-makers in the front matter say who approved the text. This section says how I will know the decision is implemented and still holds. -->

* **Check:** {test, fitness function, CI job, review rule or command}
* **Run by and when:** {person or job, and the date or trigger}
* **Last confirmed:** {YYMMDD, with a link to the evidence, or `not yet confirmed: the decision is not implemented`}
* **Ends when (optional):** {a measurable readout that would end this decision}

## Decision Log

<!-- Every update to this ADR goes here, newest last: what changed, by whom, why. Status changes, wording fixes, new links. A changed decision is not edited here: write a new ADR that supersedes this one. -->

| Date | What changed | By | Why |
|---|---|---|---|
| YYMMDD | Created as proposed | {name} | {trigger} |
