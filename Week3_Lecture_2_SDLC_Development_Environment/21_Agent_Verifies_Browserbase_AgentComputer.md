# 21. The agent verifies the job: build the tools first, then pick the environment

> If something stops the agent from checking its own work, I first design and generate the tool that removes the block. Playwright stays my default for my own app. A cloud browser (Browserbase) or a cloud computer (Agent Computer) earns its place only where a local browser or sandbox cannot do the job.

Related: [19 Chain, tree and graph of thoughts](19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) · [20 Arena, swarm and LangGraph](20_Arena_Swarm_ToT_GoT_And_LangGraph.md) · [18 Lab](18_Lab_Interactive_Experiments_Agent-First_Approach.md) · [04 Done is a claim](04_Done_Is_A_Claim_Until_The_Agent_Shows_Evidence.md) · [14 Comparing a change](14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) · [Lecture 1, 03 Agent loop](../Lecture_1_Mechanics_Behind_Generative_AI/03_video_chatml_tools_agent_loop.md) · [W3L3 04 Verification skills](../Week3_Lecture_3_AI_Native_Product_development/04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) · [W3L3 05 Verification skills](../Week3_Lecture_3_AI_Native_Product_development/05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) · [Trial a cloud browser and a cloud computer against Play](../notes_for_later_use/2026-12-13-trial-cloud-browser-and-cloud-computer-against-playwright-s03e02-note-21.md)

Source: the lecture's remark on tools, the sites [agentcomputer.ai](https://www.agentcomputer.ai/) and [browserbase.com](https://www.browserbase.com/) with their docs and pricing pages, and the Playwright docs through Context7. I installed and ran nothing. Checked 2026-12-13.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Verification tool | Something the agent can run to see whether its work is right | Check, harness | A reviewer's opinion |
| Playwright | A library that drives a browser for tests and automation | Browser test framework | A hosted service |
| CDP | Chrome DevTools Protocol, the wire protocol to control Chromium | Remote debugging | The Playwright protocol |
| Cloud browser | A browser run by a vendor that my code drives remotely | Browser-as-a-service | A local headless browser |
| Cloud computer | A whole virtual machine for an agent, with a shell and a browser | Sandbox VM | A browser |
| microVM (Firecracker) | A small, isolated virtual machine that boots fast | Sandbox | A container |
| Session replay | A recording of what the browser did, kept by the vendor | Trace, video | A log |

## 1. The problem

The lecture's rule: when the agent cannot verify its own work, I build the tool first. That can mean a test environment or a separate machine. Two platforms were named. What are they, how do they differ from Playwright, and when do I move?

## 2. What each one is

| | Playwright | Browserbase | Agent Computer |
|---|---|---|---|
| What it is | An open-source browser driver and test runner | Cloud browsers, plus Search, Fetch, identity, and observability, with an open-source Stagehand framework | Cloud computers for agents: Firecracker VMs on bare metal, with a browser, SSH and port publishing |
| Layer | Library in my repo | Hosted browser I drive | Hosted machine the agent works inside |
| Who runs the browser | Me, locally or in CI | The vendor | The vendor, inside a VM |
| How I drive it | Native Playwright protocol | Playwright over CDP, using a session's `connectUrl` | CLI, SSH, VNC, a TypeScript SDK and a REST API |
| What I get back | A trace viewer, video, screenshots | A live view, session replay and logs | A shell, files, a published port |
| Price on 2026-12-13 | Free | Free: 3 concurrent browsers, 1 browser hour, 15 minutes per session. Developer $20 a month: 25 concurrent, 100 browser hours, then $0.12 per hour | $0.07 per CPU-hour, $0.04375 per GB-hour of memory, plus storage |

Playwright's own docs say a CDP connection has "significantly lower fidelity" than its native protocol, so advanced features may not work through Browserbase. The Agent Computer docs describe the installer as the staging one, so I treat the product as young.

```mermaid
flowchart LR
    A["Agent"] --> V{"What blocks verification?"}
    V -->|"My app runs locally"| P["Playwright and local browser"]
    V -->|"No display, many parallel browsers, logins and anti-bot walls on real sites"| B["Browserbase"]
    V -->|"Agent needs a whole machine: services, shell, risky commands"| C["Agent Computer"]
    V -->|"Needs a device or tool I lack"| T["Generate the tool first"]
```

## 3. When it is worth moving

| Situation | My choice | Why |
|---|---|---|
| UI tests of my own app, in CI | Playwright | Free, native protocol, traces. Where the data goes depends on the runner: my machine or a self-hosted runner keeps it, and GitHub-hosted runners are GitHub's machines |
| Agent checks its own change in a worktree | Playwright, plus an app bootable per worktree | Fits the lab of [note 18](18_Lab_Interactive_Experiments_Agent-First_Approach.md) |
| Dozens of parallel browsers, or a machine with no display | Browserbase | Concurrency and no local setup |
| A task on real third-party sites with logins, CAPTCHAs, bot detection | Browserbase | It sells identity and CAPTCHA solving. Local headless browsers get blocked |
| Reviewing what an agent did in a browser | Browserbase replay, or a Playwright trace | Both give a recording |
| Agent must run services, install packages, run risky commands in isolation | Agent Computer, or my own sandbox | A VM boundary instead of my laptop |
| Work code or customer data | Neither, unless the provider is approved | The code and data leave the machine |

My view: a cloud browser or computer solves access, scale and isolation. It does not tell me whether my app is correct. The check still has to be a test or an assertion I wrote.

## 4. Details from the docs

| Topic | Browserbase | Agent Computer |
|---|---|---|
| Start | Create a session with the SDK, then `connectOverCDP(session.connectUrl)` | `computer login`, then `computer create <name>` |
| Options I saw | `api_timeout`, `keepAlive`, browser sizes Regular, Large and X-Large on the Developer plan | Up to 64 GiB RAM and 250 GiB storage, subject to host capacity |
| Watch the work | A live debug URL, a recording at the session page, logs | VNC through `computer open <name> --vnc`, SSH through `computer ssh <name>` |
| Recording works only when | I use the default context and page of the connected browser | Not stated |
| Reach the app | The agent browses a public URL, so my app needs a public address or a tunnel | `computer ports publish <name> 3000`, public by default, `--private` gates it |
| Limits | Free plan: 3 concurrent browsers and 15 minutes per session. Beyond the plan it bills at the plan's rate | Capacity depends on the host. Billed by CPU, memory, hot and cold storage |
| Automation | Stagehand adds AI actions on top of Playwright-style code | A TypeScript SDK and a REST API with an OpenAPI spec |

Two consequences. A cloud browser cannot see `localhost`, so testing a branch needs a deployed preview or a tunnel, and a tunnel exposes the branch. A cloud computer can run the app and the spec on the same machine, which avoids that.

## 5. How I would test them

| Question | Run | Measure | Pass when |
|---|---|---|---|
| Does my spec behave the same? | The same spec locally and through Browserbase | Pass rate over ten runs each, run time | Same pass rate, and a time I can accept |
| Do traces survive CDP? | Turn on a Playwright trace on both | Whether the trace opens and shows the steps | The trace is complete |
| Does parallelism pay? | Twenty copies of the spec, locally and with 3 then 25 browsers | Total time and cost | Faster at a cost I accept |
| Can an agent verify in it? | An agent fixes a seeded bug, then verifies with the spec, in each environment. A matched run uses the same agent, bug and environment with no spec | Did it catch the bug with and without the spec, steps used, tokens | It catches the bug with the spec and misses it without |
| Does a cloud computer hold the whole loop? | App, spec and agent on one Agent Computer machine, port private | Setup time, cost per run | Setup under an hour and a cost I accept |

Controls: the same spec, the same commit, the same model, a seeded bug whose answer I know, and one run with no bug to count false alarms. I record cost and what I had to change.

Each step uses a vendor account and model or machine time, so it needs my explicit yes first. At work, only approved providers.

## Where this note meets the others

| Note | The link |
|---|---|
| [19](19_Chain_Tree_Graph_Of_Thoughts_Self_Reflection_And_Self_Querying.md) and [20](20_Arena_Swarm_ToT_GoT_And_LangGraph.md) | A tree needs an evaluator on every branch. The checks in this note are what that evaluator runs, so a branch that cannot be verified cannot be scored |
| [18](18_Lab_Interactive_Experiments_Agent-First_Approach.md) | The lab needs an environment per try. Playwright in a worktree is the local one, and Browserbase or Agent Computer are the hosted ones |

## Cautions

- Pricing and plans change. Verify before presenting.
- A cloud service receives whatever my agent opens in it. No Restricted Data.
- Agent Computer's installer is a piped `curl | bash`. I read it before running.
- A verification tool the agent wrote can be wrong too. I run it against a known bad case first.

## Open questions

- Which block do I hit first: no display, parallelism or a login wall?
- Does a CDP connection break any Playwright feature I rely on, such as the trace?
- Is an own sandbox enough, so no vendor is needed?

## Summary

First remove what blocks verification, by building or generating the tool. Playwright answers whether my app works. Browserbase gives hosted browsers for scale and the open web. Agent Computer gives the agent a whole isolated machine. I trial them against one trusted spec before any move (section 5).

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Build tools so the agent can verify its work | **Agrees** with OpenAI and Anthropic practice noted in [note 18](18_Lab_Interactive_Experiments_Agent-First_Approach.md) | the lecture | 2026-12-13 |
| 2 | Browserbase offers cloud browsers, Search, Fetch, identity, observability and Stagehand | **Agrees** (vendor claim) | [browserbase.com](https://www.browserbase.com/) | 2026-12-13 |
| 3 | Playwright connects to Browserbase over CDP with `connectOverCDP` | **Agrees** | Context7, [Browserbase quickstart](https://docs.browserbase.com/welcome/quickstarts/playwright) | 2026-12-13 |
| 4 | CDP has lower fidelity than the native Playwright protocol | **Agrees** | Context7, Playwright `BrowserType.connectOverCDP` | 2026-12-13 |
| 5 | Browserbase plan limits and prices | **Agrees** with the pricing page. May change | [pricing](https://www.browserbase.com/pricing) | 2026-12-13 |
| 6 | Agent Computer runs Firecracker VMs on bare metal with a browser, SSH and ports, at the listed prices | **Agrees** (vendor claim) | [docs](https://www.agentcomputer.ai/docs), [pricing](https://www.agentcomputer.ai/pricing) | 2026-12-13 |
| 7 | Either service is better than Playwright for my case | **Unverified**. Needs the trial of section 5 | none | 2026-12-13 |

## Sources

- [agentcomputer.ai](https://www.agentcomputer.ai/) docs and pricing, [browserbase.com](https://www.browserbase.com/) and pricing, Browserbase docs and Playwright docs through Context7
- Sections 3 and 5 are my own reasoning.
