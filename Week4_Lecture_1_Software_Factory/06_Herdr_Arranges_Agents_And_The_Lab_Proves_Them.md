# 06. Herdr arranges agents and the lab proves them

> Herdr is where terminals and agents live. Pi extensions open new panes in it: `/split` for a side conversation, `/agent` for a helper, `/lab` to test a helper in a separate copy.

Related: [01 Software factory](01_Buy_The_Factory_Parts_Build_Its_Judgment.md) · [03 The lab and testing](03_The_Lab_Tests_What_A_User_Sees_And_Is_One_Layer.md) · [04 Isolation options](04_Isolation_Options_The_Wall_And_What_I_Let_Through_It.md) · [L4 13 Herdr vs Orca](../Lecture_4_Harness/13_Herdr_vs_Orca_Agent_Orchestration.md)

Source: the S04E01 video transcript and the READMEs in [Sources](#sources). Checked 2027-01-02. I have Herdr 0.1.21, `hc` 0.1.23, Pi 1.12.0 and the three extensions. No command below is tested by me.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Workspace (lecturer) | The program that hosts all agents: Herdr | Multiplexer | A Herdr space |
| Space, tab, pane | A place for one repository, a piece of work in it, one terminal | Project, tab, split | A git worktree |
| Core (`hc`) | The background program that runs the terminals | Daemon | The window |
| Harness | The program running the agent in a pane: Pi | Agent CLI | Herdr |
| Main | The conversation that carries my task | Primary session | An orchestrator |
| Lab | A second, private Herdr with a copy of my project | Test environment | A security sandbox |
| Tester | The agent that reads the lab screen and gives verdicts | Judge | The tested agent |

## 1. What Herdr is

```mermaid
flowchart TB
    W["Window (herdr-app):<br/>shows and arranges"] --> S["Space: one repository"]
    S --> T["Tab: one piece of work"]
    T --> P1["Pane: Main"]
    T --> P2["Pane: helper"]
    K["Core (hc):<br/>runs the terminals"] -.-> P1
    K -.-> P2
    style K fill:#2a7,stroke:#2a7,color:#fff
```

Closing the **window** keeps agents running. Closing a **pane or tab** ends its programs. The sidebar shows each agent as working, blocked, done or idle.

A space is for finding my work. It is **not isolation**: every pane runs as me.

## 2. Where agents come from

```mermaid
flowchart LR
    M["Main"] -->|"/split"| S["Same conversation,<br/>new direction"]
    M -->|"/agent"| A["Helper with one job,<br/>follows Main"]
    M -->|"/lab"| L["Separate window<br/>that tests it"]
    A -->|"only what I send"| M
    style M fill:#d44,stroke:#d44,color:#fff
```

| Command | What I get | What it sees | What it may do |
|---|---|---|---|
| `/split` | A second Main | History up to the message I pick | Everything Pi can: avoid editing there |
| `/agent critic` | A helper pane | Main's prompts and replies as text, not tool results | Read only, unless `--work` |
| `/lab test critic` | A lab window | A copy of the project without the expectations | Run and judge the helper |

A helper becomes permanent as a folder: `agents/<name>/` with `agent.md` (the job), `expectations.md` (the checks) and `reports/`.

## 3. How `/lab new` grows an agent

```mermaid
flowchart TD
    A["/lab new critic"] --> B["It asks me questions"]
    B --> C["It writes expectations"]
    C --> D{"I approve?"}
    D -->|"no"| C
    D -->|"yes"| E["It writes the job"]
    E --> F["Lab run"]
    F --> G{"All pass?"}
    G -->|"no: change the job"| F
    G -->|"yes"| H["/agent critic in daily work"]
    style D fill:#d44,stroke:#d44,color:#fff
    style H fill:#2a7,stroke:#2a7,color:#fff
```

## 4. What the lab separates

```mermaid
flowchart LR
    subgraph Daily["My Herdr"]
        P["My project"]
    end
    subgraph Lab["Herdr Lab"]
        C["Copy in ~/.lab/project:<br/>tracked files only"]
    end
    P -->|"copy"| C
    X["Shared: my user, network,<br/>files outside the copy,<br/>model logins"]
    X --- Daily
    X --- Lab
    style X fill:#d44,stroke:#d44,color:#fff
```

It protects my settings and project from accidents. For a real wall see [note 04](04_Isolation_Options_The_Wall_And_What_I_Let_Through_It.md).

## 5. My first session

Open Herdr, make a space in the RentAPlace folder, start `pi` in a pane and run `/reload`. Then:

```mermaid
flowchart LR
    A["1. Lab doctor"] --> B["2. Lab check"] --> C["3. Split check"] --> D["4. Grow Critic"] --> E["5. Use Critic"]
    style A fill:#2a7,stroke:#2a7,color:#fff
```

| Step | Type in Pi | Good result |
|---|---|---|
| 1 | `/lab doctor` | `Lab workspace ready · lab harness ready` |
| 2 | `Use the lab to run the first check in lab-scenarios.md` | `4 of 4 steps` passed |
| 3 | `Now use the lab to run the /split check` | The picker and a new pane show up |
| 4 | `/lab new critic` | Expectations wait for my OK |
| 5 | `/agent critic`, then a normal prompt | Numbered findings beside Main |

## 6. Useful moments

| I want to | Type |
|---|---|
| Learn a command | `/lab --help`, `/agent --help`, `/split --help` |
| Run a test again, read the report | `/lab test critic`, `/lab report critic` |
| Get ideas for agents from my friction | `/lab suggest` |
| Send a finding to Main | In the helper pane: ↑, then Enter |
| See notes that arrived | `/agent inbox` |
| Keep the lab behind my windows | Add `--behind` |
| Choose the judge | Add `--tester-model provider/id` |
| See and close labs | `/lab list`, `/lab stop`, `/lab stop all` |

If `/lab` is unknown, `/reload` and check `pi list`. If `hc` is not found, add `~/.local/bin` to `PATH`.

## Cautions

- Every lab run uses model tokens for guest Main, the agent and the Tester.
- The Tester takes the conversation's model, and the extension READMEs were checked on Pi 1.5 while I run 1.12.

## Summary

Herdr holds the panes, Pi runs the agents, and the lab proves a helper before I use it.

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Closing the window leaves terminals running | **Agrees** | [Herdr README](https://github.com/herdrdev/herdr-app) | 2027-01-02 |
| 2 | Harness and workspace work together through the workspace CLI (lecturer) | **Agrees** | [herdr-pi-role](https://github.com/johnlindquist/herdr-pi-role) | 2027-01-02 |
| 3 | The commands behave as listed | **Unverified** until I run them | Extension READMEs | 2027-01-02 |

## Sources

- [Herdr](https://github.com/herdrdev/herdr-app), [herdr-pi-split](https://github.com/johnlindquist/herdr-pi-split), [herdr-pi-lab](https://github.com/johnlindquist/herdr-pi-lab), [herdr-pi-role](https://github.com/johnlindquist/herdr-pi-role): READMEs.
- My own reasoning: the diagrams and the order of the first session.
