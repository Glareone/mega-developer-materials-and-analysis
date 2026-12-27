# 5. Enforcement has levels, and text is the weakest

> A rule in AGENTS.md or a skill only guides. I count how many layers between the agent and the action are out of the agent's reach. For PR creation I move the control down one level at a time: text, agent permissions, hooks, sandbox, the token, then repository rules.

Related: [09 Principles and structure](09_Principles_And_Structure_Keep_Agents_On_Course_ADRs_Stay_For_What_Code_Cannot_Hold.md) · [06 PR template and doors](06_PR_Template_Door_Decides_What_The_PR_Must_Show.md) · [03 Primitive pages or an AI Work Guide](03_Primitive_Pages_Or_An_AI_Work_Guide.md) · [04 "Done" is a claim](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [Week 3, L1: 03 Act, ask or advise](../Week3_Lecture_1_Product_Engineering/03_Risks_Of_Delegating_Work_to_Agent.md) · [my AI Working Guide](../docs/ai_working_guide/course-knowledge-base.md) · [W3L3 01 PR review deterministic skills](../Week3_Lecture_3_AI_Native_Product_development/01_PR_Review_Deterministic_Skills.md) · [CodeRabbit checks the description and rates the risk, a](07_CodeRabbit_Checks_The_Description_And_Rates_The_Risk.md) · [DDD over ADRs works when the domain is complex and the ](10_DDD_Over_ADRs_Works_When_The_Domain_Is_Complex_And_Code_Can_Carry_The_Model.md) · [Arena and swarm as a tree and a graph of thoughts, what](20_Arena_Swarm_ToT_GoT_And_LangGraph.md) · [W3 L4 03 AI Working Guide levels and the confidence curve](../Week3_Lecture_4_Verify_Outcome/03_AI_Working_Guide_And_Trust.md) · [W3 L4 05 The quality gate by R level](../Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) · [W3 L5 10 Repeated misses become enforcement](../Week3_Lecture_5_Product_That_Learns_After_Release/10_Repeated_Misses_Become_Enforcement_And_Only_A_Required_Check_Cannot_Be_Skipped.md)

Source: the Claude Code permissions and hooks docs, the GitHub CLI manual and GitHub docs through Context7. Checked 2026-12-13.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Enforcement level | How far from the agent a control sits, and whether the agent can reach or change it | Control layer | Risk level (R1 to R4), which says how risky a task is |
| Permission rule | A `deny`, `ask` or `allow` entry in Claude Code settings, such as `Read(./.env)` | Allowlist, denylist | A line in AGENTS.md |
| Hook | A script the harness runs at a lifecycle point. A `PreToolUse` hook can block a tool call | Interceptor | A git hook |
| Sandbox | Operating-system limits on files and network for the agent's shell | Container, jail | A permission rule |
| Token scope | What the credential the agent holds is allowed to do on GitHub | Fine-grained permission | A role in the repository |
| Branch protection, ruleset | GitHub rules for a branch: required review, required checks, who can push | Merge gate | A CI job |
| Draft PR | A pull request marked not ready for review | WIP PR | An unmerged PR |
| SDLC | Software development life cycle: plan, code, commit, PR, review, merge, deploy | Delivery pipeline | A single tool |

## 1. The problem

Today the rule "the agent never creates a PR" lives in AGENTS.md and in skills, and `.env` is protected by deny rules in `.claude`. I want to move to `gh` step by step and know how strong each control is.

## 2. Six levels

```mermaid
flowchart TD
    A["Agent wants to act"] --> L0["L0 Text<br/>AGENTS.md, skills<br/>guides only"]
    L0 --> L1["L1 Agent permissions<br/>deny, ask, allow rules"]
    L1 --> L2["L2 Hooks<br/>PreToolUse blocks with my logic"]
    L2 --> L3["L3 Sandbox<br/>files and network limits in the OS"]
    L3 --> L4["L4 Identity<br/>the token's scope"]
    L4 --> L5["L5 Repository rules<br/>required review, checks, no bypass"]
    L5 --> D["Action happens or is refused"]
    style L0 fill:#d44,stroke:#d44,color:#fff
    style L4 fill:#2a7,stroke:#2a7,color:#fff
    style L5 fill:#2a7,stroke:#2a7,color:#fff
```

| Level | Example | Holds against | Weakness |
|---|---|---|---|
| L0 Text | "Never create a PR" in AGENTS.md | An agent that follows it | Claude Code docs: guidance "shapes what Claude tries but doesn't enforce a boundary" |
| L1 Permissions | `Read(./.env)` in `deny`, `Bash(gh pr create *)` in `ask` | The usual call form | A Bash rule "isn't a security boundary around the program". It does not match other forms of the same program. A call no rule matches can still run, depending on the permission mode |
| L2 Hooks | `PreToolUse` hook that denies `gh pr create` without `--draft` | A call my script can parse | Only as good as the script |
| L3 Sandbox | Filesystem and network limits for the shell | Any form of the command | Needs setup. It limits the machine, not GitHub |
| L4 Identity | A token without "Pull requests: write" | Every route, including `gh api` | Cannot say "drafts only". It is per permission, not per flag |
| L5 Repository | Required review, required checks, "do not allow bypassing" | Merge, whoever pushed | Admins can bypass unless I turn that off |

**The rule I take:** a control at L4 or L5 holds when the agent is wrong, careless or hijacked. A control at L0 to L2 holds only while the agent cooperates.

## 3. My `.env` setup, placed on the ladder

- `Read(./.env)` in `deny` is **L1**. The docs say Read and Edit deny rules apply to the built-in file tools, and in Bash commands Claude Code can analyze, also to file commands such as `cat`, `head`, `tail`, `sed` and `tee`. Other forms are not promised.
- For a boundary that does not depend on command text, the docs point to the **sandbox (L3)**.
- The strongest control is **L4**: the file or secret is not in reach at all, for example removed from the agent's environment. A path outside the working directory is not enough, because a process can read it when the operating system allows. That is my reasoning, not a quote.

## 4. Creating a PR: moving the control down

| Step | State | Control | Level |
|---|---|---|---|
| Today | The agent prepares title and body, I create the PR | AGENTS.md and skills | L0 |
| 1 | Add `gh pr create *` to `ask` and see the prompt | Permission rule | L1 |
| 2 | The agent runs `gh pr create --dry-run` and shows the result. `gh` says it "may still push git changes", so the branch must already be pushed, or I approve a push first | Permission rule | L1 |
| 3 | Only `--draft` is allowed. A hook denies a create without it | Hook | L2 |
| 4 | The agent's `gh` uses a fine-grained token. "Create a pull request" needs "Pull requests: write", and nothing else is granted | Token scope | L4 |
| 5 | Merge needs review, required checks and code owners, with bypass off | Repository rules | L5 |

- **`gh pr create` supports the steps:** `--draft`, `--body-file`, `--template`, `--reviewer`, `--label`, `--dry-run` and `--attach` for an image or video.
- **Draft-only cannot be set on a token.** Steps 3 and 5 together cover it: the hook asks for a draft, and a draft cannot merge without a human marking it ready and the required review.
- **A reference design:** GitHub's Copilot coding agent opens draft PRs, cannot mark them ready for review, and cannot approve or merge (search summary, verify before presenting).

## 5. The SDLC view

| Stage | What can go wrong | Strongest control here |
|---|---|---|
| Code, on my machine | Reading a secret, running a command | L1 and L3 |
| Commit, push | A push to a protected branch | L5, restrict who can push |
| PR | An unwanted PR | L4 token scope, L2 hook |
| Review | A PR nobody read | L5 required review and code owners |
| Merge | A failing change merged | L5 required checks, bypass off |

## Cautions

- Admins and apps with admin permission can push to a protected branch unless bypass is turned off.
- A token narrower than needed breaks the agent's other work. I would test each step.
- I have not set any of the steps up. Each step is an install or a settings change, so each needs my yes.

## Open questions

- Which token does the agent's `gh` use today, and what can it do?
- Should the AI Working Guide's "Enforced by" column carry these level names?

## Summary

Text, permissions and hooks guide the agent. The token and the repository rules decide. I move PR creation down the ladder in five steps and keep merge out of the agent's reach.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | CLAUDE.md guidance does not enforce a boundary | **Agrees** | [Claude Code permissions](https://code.claude.com/docs/en/permissions.md) | 2026-12-13 |
| 2 | Rules run deny, then ask, then allow, and an allow cannot override a deny | **Agrees** | same page | 2026-12-13 |
| 3 | A Bash rule is not a security boundary, other forms of the program pass | **Agrees** | same page | 2026-12-13 |
| 4 | Read and Edit deny rules cover built-in tools and some analyzable Bash commands | **Agrees** | same page | 2026-12-13 |
| 5 | `PreToolUse` hooks can block a tool call | **Agrees** | [Claude Code hooks](https://code.claude.com/docs/en/hooks.md) | 2026-12-13 |
| 6 | "Create a pull request" needs "Pull requests: write" on a fine-grained token | **Agrees** | GitHub docs via Context7 | 2026-12-13 |
| 7 | Admins can always push to a protected branch | **Agrees** | [GitHub docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) via Context7 | 2026-12-13 |
| 8 | `gh pr create` has `--draft`, `--dry-run`, `--template`, `--attach` | **Agrees** | [GitHub CLI manual](https://cli.github.com/manual/gh_pr_create) via Context7 | 2026-12-13 |
| 9 | Copilot agent cannot mark ready, approve or merge | **Unverified**. Search summary of GitHub docs. Verify before presenting | [GitHub Copilot docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/review-copilot-prs) | 2026-12-13 |
| 10 | The six levels and the five steps | **My own model**, built on the rows above | none | 2026-12-13 |

## Sources

- [Claude Code permissions](https://code.claude.com/docs/en/permissions.md) and [hooks](https://code.claude.com/docs/en/hooks.md), read in part
- [GitHub CLI manual: gh pr create](https://cli.github.com/manual/gh_pr_create) and GitHub docs, through Context7
- Sections 2, 3 (last bullet), 4 and 5 are my own reasoning.
