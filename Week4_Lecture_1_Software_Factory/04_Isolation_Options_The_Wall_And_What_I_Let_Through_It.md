# 04. Isolation options: the wall and what I let through it

> A stronger wall is harder to break and costs more to set up. What I let through it (folders, network, keys) matters as much as the wall, so I choose both.

Related: [03 The lab and testing](03_The_Lab_Tests_What_A_User_Sees_And_Is_One_Layer.md) · [L5 09 Local fleet lab](../Lecture_5_Workflows_not_tool_sets/09_Local_Fleet_Lab_Sandboxes_And_Worktrees.md) · [W2 L2 12 A sandbox has three layers](../Week2_Lecture_2_Building_an_Agent/12_Sandbox_For_Agent_Code_Pi_And_Search_Execute.md) · [W2 L3 17 Code sandboxes in frameworks](../Week2_Lecture_3_MCP_MCP+Resources_Skills/17_Workspaces_And_Code_Sandboxes_In_Frameworks.md)

Source: the S04E01 video transcript (the lab's "isolate" step) and the pages in [Sources](#sources). Checked 2027-01-02. I ran none of these for this note. The strength and effort ratings are my judgment.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Wall | What separates the agent from the rest of my system | Isolation boundary | A permission prompt |
| Worktree | A second checkout of one repository on its own branch | Linked working tree | A clone, with its own `.git` |
| OS sandbox | Limits the operating system puts on a process | Seatbelt, bubblewrap | A container |
| Container | A process with its own filesystem on the shared host kernel | Docker | A virtual machine |
| User-space kernel | A program that answers system calls in place of the host kernel | gVisor | A VM |
| microVM | A small virtual machine with its own kernel | Firecracker, Kata | A container |
| Egress | Outgoing network traffic | Allow-list | Incoming firewall |
| Credential proxy | Adds a key outside the wall, so the agent never reads it | Brokered secrets | An environment variable |

## 1. The problem

I want an agent to work without disturbing other work, damaging my machine or leaking a secret, and I want to know what each step up costs.

## 2. The ladder

```mermaid
flowchart LR
    A["1. Files only:<br/>worktree, lab dir"] --> B["2. OS sandbox"]
    B --> C["3. Container"]
    C --> D["4. Own kernel:<br/>gVisor, microVM, VM"]
    D --> E["5. Off my machine"]
    style A fill:#888,stroke:#888,color:#fff
    style D fill:#2a7,stroke:#2a7,color:#fff
```

| Rung and option | How hard to beat | Setup | How it gets beaten |
|---|---|---|---|
| 1. Worktree, clone, lab directory | Not a wall | Minimal | The agent simply reads or sends what I can |
| 2. [Command sandbox](https://code.claude.com/docs/en/sandbox-environments) in Claude Code or Codex | Low to medium | Minimal on macOS | File tools, MCP servers and hooks run outside it |
| 2. [sandbox-runtime](https://github.com/anthropic-experimental/sandbox-runtime), wraps the whole agent (beta) | Medium | Low | A loose rule: an open local port or Docker socket |
| 3. [Dev container](https://code.claude.com/docs/en/devcontainer) | Medium | Medium | Anthropic calls it a convention, not an enforcement boundary. A [mounted host folder or exposed Docker API](https://docs.docker.com/engine/security/) reaches the host |
| 4. [gVisor](https://gvisor.dev/docs/) | Medium to high | Medium, Linux | Bugs in it, or in the host calls it still makes |
| 4. [Docker Sandbox](https://docs.docker.com/ai/sandboxes/) microVM | High | Low to medium | A read-write mounted folder, a broad network rule |
| 4. [VM](https://vmpal.com/agent-sandbox) (VMPal), [Kata](https://katacontainers.io/), [Firecracker](https://firecracker-microvm.github.io/) | High | VM medium, Kata and Firecracker high | Hypervisor bugs, shared folders, copied-in keys |
| 5. [Cloud session](https://code.claude.com/docs/en/claude-code-on-the-web), [Codespaces](https://docs.github.com/en/codespaces/reference/security-in-github-codespaces) | My laptop is out of reach | Low | The access I grant: a Codespace allows outbound traffic and its token can write to the repo |
| 5. Hosted sandbox: [E2B](https://e2b.dev/docs), [Daytona](https://www.daytona.io/docs/), [Modal](https://modal.com/docs/guide/sandbox) | High for my machine | Low, through an SDK | Same, plus trust in the provider |

## 3. The wall is half of it

Anthropic states that useful sandboxing needs [both filesystem and network isolation](https://www.anthropic.com/engineering/claude-code-sandboxing): without the network limit a hijacked agent sends keys out, and without the file limit it gets around the network limit.

| What passes through | Loose | Tight |
|---|---|---|
| Files | Read-write mount of my repo | [Clone mode](https://docs.docker.com/sandboxes/workspaces/): repo read-only, private copy |
| Network | Open | [Denied by default](https://docs.docker.com/sandboxes/network-access/), named hosts |
| Keys | Environment variables | [Proxy outside the wall](https://docs.docker.com/sandboxes/credentials/) |
| Git | Push rights to main | Own branch, protected main |
| Orchestrator | Outside the wall, trusting worker text | Inside a wall, worker text treated as data |

A microVM with an open network and my keys inside protects my disk and nothing else. I have experimented with Pi in a GitHub container with Claude as orchestrator: there the place of the orchestrator decides what is protected.

## 4. Worktrees and the lab directory

Worktrees stay for parallel changes. They share [hooks](https://git-scm.com/docs/gitrepository-layout) and config, and do nothing about ports or data, so I give each tree its own ports, database and Compose project name. Submodule support is [incomplete](https://git-scm.com/docs/git-worktree).

The lecturer prefers a second instance in lab directories, and says many people use VMs. A lab directory guards against accidents only. **Herdr arranges panes and is not a wall**: a wall goes inside or under the pane.

## 5. How I choose

| Situation | Choice |
|---|---|
| I watch the agent on my own code | Worktree plus command sandbox |
| Agent runs with fewer prompts | Whole-agent sandbox or dev container, network allow-list |
| Unattended, or code I do not trust | Docker Sandbox in clone mode, credential proxy |
| GUI or desktop app tests | VM |
| Long jobs, or my machine is full | Cloud session or hosted sandbox |
| Many tenants run generated code | gVisor or microVM, see [W2 L3 17](../Week2_Lecture_3_MCP_MCP+Resources_Skills/17_Workspaces_And_Code_Sandboxes_In_Frameworks.md) |

## 6. Where to go next

1. **Try to beat my own wall.** Inside it, ask the agent to read a file in my home folder, call an unlisted host and print its keys.
2. **Move keys out first.** A credential proxy and short-lived tokens help at every rung.
3. **Log outgoing traffic**, so I can see what an agent tried.
4. **Keep the setup in the repository**, so a colleague gets the same wall.

## Cautions

- No rung stops wrong code or prompt injection. Review and tests still apply.
- What the agent sends to its model provider leaves my machine on every rung.
- On work machines I use only approved tools and providers.

## Summary

Start with a sandbox and a tight network, and climb to a microVM when nobody is watching. Check what passes through the wall before I pay for a stronger one.

## Open questions

- Which rung can I run at work without an exception?
- Which of my projects break when two worktrees run at once?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | A second instance in lab directories is isolated enough (lecturer) | **Agrees** for accidents, **Differs** for security | [herdr-pi-lab README](https://github.com/johnlindquist/herdr-pi-lab) | 2027-01-02 |
| 2 | Some type of sandbox is best (lecturer) | **Agrees** | [Choose a sandbox environment](https://code.claude.com/docs/en/sandbox-environments) | 2027-01-02 |
| 3 | Many people use VMs (lecturer) | **Lecture-specific** | Lecture | 2027-01-02 |
| 4 | sandbox-runtime gaps | **Unverified** in full, README read in part | [sandbox-runtime](https://github.com/anthropic-experimental/sandbox-runtime) | 2027-01-02 |
| 5 | Hosted sandbox boundaries and prices | **Unverified**, verify before presenting | Landing and guide pages only | 2027-01-02 |

## Sources

- The links in sections 2 to 4 and in the fact-check table.
- My own reasoning: the rungs, the ratings, the choice table and the next steps.
