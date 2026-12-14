---
creator: {name} # who wrote it and owns the content
reviewer: {name} # who checked it, a different person from the creator
status: draft # draft | reviewed | approved | retired
date: YYMMDD # the day the status last changed
next-review: YYMMDD # an SOP that is never reviewed goes stale
---

# {AI Working Guide: scope, for example "Payments service"}

<!-- File name: kebab-case-scope.md, one guide per scope or team. Copy this template, fill it in, remove the comments. -->

## About this guide

* **Creator:** {name and role}
* **Reviewer:** {name and role}
* **What it is about:** {two or three sentences: which system or team, what kind of AI work, and what the rails are for}
* **Who it is for:** engineers and agents. The rules are the same for both.

### How to read it

| Reader | Read first | Then |
|---|---|---|
| An agent, at the start of a task | [Risks](#2-risks), then the section for the task's risk level | [What agents can use](#1-what-agents-can-use) when it needs a tool |
| An engineer, new to the team | All of it, in order | The decision log at the end |
| An engineer, deciding a task's level | [Risks](#2-risks) | The level's section |

## 1. What agents can use

<!-- Only what is listed here may be used. Anything else needs the owner's yes. Pin versions or commits. -->

| Name | Kind | Source and version | What it does | Highest risk level it may be used at | Owner |
|---|---|---|---|---|---|
| {name} | Project skill | {path in this repo} | {one line} | {R1 to R4} | {name} |
| {name} | Public skill | {repository and commit} | {one line} | {R1 to R4} | {name} |
| {name} | MCP server | {vendor or repository, version} | {one line, and read or write} | {R1 to R4} | {name} |

A public skill or MCP server is listed only after someone has read what it does and what it can reach.

## 2. Risks

<!-- Adapt the definitions to the scope. Keep four levels, and make R4 the one where the agent only advises. -->

| Level | What it covers | Examples | Agent's role | Enforced by |
|---|---|---|---|---|
| R1 | {read-only or local, fully reversible, no sensitive data} | {reading code, listing files} | **Acts** alone | {permissions, sandbox} |
| R2 | {a reversible change on a branch or in a non-production system} | {a refactor on a branch, a draft PR} | **Acts** alone, shows evidence | {branch protection, CI} |
| R3 | {touches shared state, other teams, or is hard to undo} | {a schema change, a dependency upgrade, a shared config} | **Assists**: prepares, a human decides | {required review, approval prompt} |
| R4 | {AUTH, authorization, or PROD is involved} | {login and token flows, roles and permissions, production data or deployments} | **Advises only** | {no credentials, no write access, hooks that deny} |

Where the repository rule requires approval before any execution, running tests, scripts or installs needs that approval at every level. Only read-only checks are exempt.

A task takes the highest level that applies. When unsure, it takes the higher one.

## 3. Responsible persons

| Role | Name | Responsible for | The agent asks them when |
|---|---|---|---|
| Task owner | {name} | The result of the task and its risk level | The level is unclear |
| Reviewer | {name} | Checking R2 evidence and R3 changes | A change is ready for review |
| R3 approver | {name} | Yes or no on an R3 action | An R3 action is ready |
| R4 owner | {name} | Every R4 action, done by a human | The task touches AUTH, authorization or PROD |
| Guide owner | {name} | This guide, its review and its decision log | A rule is missing or wrong |

**Shared responsibility:** the agent is responsible for staying inside its role and for showing evidence. The human is responsible for the level, the decision and the action at R3 and R4.

## 4. R1 and R2: what the agent takes on

* **Procedure:** {numbered steps the agent follows}
* **Evidence it shows:** {tests run, diff, links}
* **Stop conditions:** {when it must stop and move the task up a level}

## 5. R3: how the agent assists

* **What it prepares:** {the change, the analysis, the checklist, the draft}
* **How it asks:** {the question format: what it did, what it proposes, the risk, the options, the exact thing it needs a yes for}
* **Whom it asks:** the R3 approver, in {channel}
* **While it waits:** {what it may continue with, and what it may not}

## 6. R4: AUTH, authorization or PROD: advice only

* **What the agent gives:** {an analysis, the options with risks, a checklist for the human, a draft of the change for review}
* **What it never does:** {sign in, change a role or permission, read or write production data, deploy, run a command against production}
* **Who acts:** the R4 owner, a human, from the agent's advice
* **How it hands over:** {the format of the advice, and where it goes}

## 7. Confirmation

<!-- Required. The reviewer at the top read this text on one date. This section shows that each rail still holds. A permission rule can be deleted, a token widened, a hook switched off. -->

| Rail from section 2 | Check that proves it holds | Run by | How often | Last confirmed |
|---|---|---|---|---|
| {permission rule, hook, token scope, repository rule} | {try the forbidden action and see it refused, or read the setting} | {name or job} | {interval or trigger} | {YYMMDD and evidence link} |

## 8. Decision log

<!-- Every update to this guide: what changed, by whom, why. A changed rule gets a row. -->

| Date | What changed | By | Why |
|---|---|---|---|
| YYMMDD | Created as draft | {name} | {trigger} |
