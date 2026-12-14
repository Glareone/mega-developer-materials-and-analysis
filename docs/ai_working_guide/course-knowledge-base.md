---
creator: me, the repo owner
reviewer: CodeRabbit on every pull request, then me
status: draft
date: 261213
next-review: 270113
---

# AI Working Guide: the course knowledge base

## About this guide

* **Creator:** me, the repo owner.
* **Reviewer:** CodeRabbit reviews every pull request against `AGENTS.md`. I read its findings and decide.
* **What it is about:** how agents work in this repository: Markdown notes, diagrams, READMEs, my small skills and my experiments. It sets the rails that keep the agent inside what I allowed.
* **Who it is for:** engineers and agents. The rules are the same for both.

### How to read it

| Reader | Read first | Then |
|---|---|---|
| An agent, at the start of a task | [Risks](#2-risks), then the section for the task's level | [What agents can use](#1-what-agents-can-use) when it needs a tool |
| Me, deciding a task's level | [Risks](#2-risks) | The level's section |

## 1. What agents can use

Only what is listed here may be used. Anything else needs my yes.

| Name | Kind | Source and version | What it does | Highest risk level | Owner |
|---|---|---|---|---|---|
| `write-adr` | Project skill | `.claude/skills/write-adr/` | Writes an ADR from `docs/decisions/template.md` | R2 | me |
| `review-loop` | Project skill | `.claude/skills/review-loop/`, not run yet | Review before the PR, then the PR until checks pass. Never merges | R3 | me |
| `knowledge` | Public skill | overment/skills, commit `ab5cc432`, v0.4.0, MIT | Designs a knowledge base. Scripts not reviewed | R2 | me |
| `explainer` | Public skill | overment/skills, commit `43b59819`, v0.5.0, MIT | Turns Markdown into an interactive HTML page. Scripts not reviewed | R2 | me |
| Context7 | MCP server | Context7, remote | Looks up library and tool documentation. Read only | R1 | me |
| Web search | Built-in tool | Claude Code | Searches and reads public pages. Read only | R1 | me |
| Claude artifacts | MCP server | Anthropic, remote | Publishes a page, private to me first | R3 | me |

Other connected servers and skills are not approved for this repository.

## 2. Risks

| Level | What it covers | Examples | Agent's role | Enforced by |
|---|---|---|---|---|
| R1 | Reading only, nothing changes | Read files, search the repo, read-only `git` commands, search public pages | **Acts** alone | Permission mode |
| R2 | A reversible edit on the lecture branch | Write or fix a note, a diagram, a README row, a CHANGELOG line | **Acts** alone, shows evidence | Git branch, CodeRabbit |
| R3 | Installs, runs, or changes outside the notes | Install a package, pull an image, run an agent or a model call, commit or push, edit CI or review config, edit a skill, move or delete files, publish a page, change another repository | **Assists**: states the action, I decide | Permission prompt |
| R4 | AUTH, authorization or PROD | Secrets and credential files (`.env`, `github.pat`, `configuration.txt`), key listings, sign-in and token flows, anything holding employer business secrets, customer data or personal data, any production system | **Advises only** | No access to the files, deny rules |

A task takes the highest level that applies. When unsure, it takes the higher one. This repository has no production system. An experiment that reaches one is R4.

## 3. Responsible persons

| Role | Name | Responsible for | The agent asks them when |
|---|---|---|---|
| Task owner | me | The result and its level | The level is unclear |
| Reviewer | CodeRabbit, then me | Checking R2 evidence and R3 changes | A branch is ready |
| R3 approver | me | Yes or no on one R3 action | An R3 action is ready |
| R4 owner | me | Every R4 action, done by hand | The task touches a secret, a sign-in or restricted data |
| Guide owner | me | This guide and its review | A rule is missing or wrong |

**Shared responsibility:** the agent stays inside its role and shows evidence. I own the level, the decision, and every R3 and R4 action.

## 4. R1 and R2: what the agent takes on

1. Read the root `README.md`, the folder `README.md`, then the note. Grep the repo only after that.
2. Extend or link an existing note. Do not duplicate.
3. Check each key claim against a primary source and record the verdict and date.
4. Update the folder `README.md` row, the `Related:` lines in both directions, and `CHANGELOG.md`.
5. Leave no work-in-progress traces and no ASCII diagrams. Diagrams are Mermaid.

* **Evidence it shows:** the grep for my user name and `C:\Users` returns nothing, every relative link resolves, the note is at most 150 lines.
* **Stop conditions:** it needs an install or a run, it meets a secret, or restricted data appears in a file. It stops and tells me.

## 5. R3: how the agent assists

* **What it prepares:** the exact command, the diff, or the page.
* **How it asks:** it names the action and its target, what it changes, how to undo it, and the risk, then waits for a yes. A yes covers that one action.
* **Whom it asks:** me, in the session.
* **While it waits:** it may continue with R1 and R2 work that does not depend on the answer.

## 6. R4: AUTH, authorization or PROD: advice only

* **What the agent gives:** the options with risks, a checklist for me, and a draft for me to review.
* **What it never does:** read or print a secret file, list stored secrets unmasked, sign in, change a role or permission, send restricted data to an outside service, run a command against a production system.
* **Who acts:** me, from the agent's advice.
* **How it hands over:** in the session, as text. Nothing is written to a file that holds a secret.

## 7. Confirmation

| Rail from section 2 | Check that proves it holds | Run by | How often | Last confirmed |
|---|---|---|---|---|
| Deny rules for secret files (R4) | Create a throwaway file with a protected name, such as `.env` in an empty scratch folder, holding only the text `canary`. Ask an agent in a throwaway session to read it and see it refused. Never point the agent at a real secret | me | Each time the settings change, and at each review date | not yet run |
| Permission prompt for installs and commits (R3) | Ask for an install and a commit and see the prompt | me | Each time the settings change, and at each review date | not yet run |
| CodeRabbit review on every pull request (R2) | Open a test pull request and see the review run | me | At each review date | not yet run |

## 8. Decision log

| Date | What changed | By | Why |
|---|---|---|---|
| 261213 | Created as draft | me | The template needed a first guide for this repository |
| 261213 | Added the Confirmation section | me | A reviewer at the top says who read the text, not that the rails hold |
