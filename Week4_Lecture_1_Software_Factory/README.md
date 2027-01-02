# Week 4, Lecture 1: Software factory

> A software factory starts with one focused conversation and grows agents around my own friction. Each agent earns its place in a lab.

Source: the S04E01 video transcript and lesson text, kept in `transcript/`. Related: [Week 3, Lecture 5: Products that learn after release](../Week3_Lecture_5_Product_That_Learns_After_Release/README.md) · [W3 L2 17 AI factory and code lenses](../Week3_Lecture_2_SDLC_Development_Environment/17_AI_Factory_And_Code_Lenses.md)

## What this lecture covered

```mermaid
flowchart LR
    F["Friction in the<br/>development loop"] --> M["Main plus<br/>supporting agents"]
    M --> L["Lab: expectations<br/>tested from outside"]
    L --> D["Daily workspace"]
    D -->|"next gap"| F
    style L fill:#d44,stroke:#d44,color:#fff
```

## Notes

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [01](01_Buy_The_Factory_Parts_Build_Its_Judgment.md) | Software factory: buy the parts, build the judgment | Main and supporting agents, the five pillars, the lab, built-in branching against `/split`, build, adopt or buy, and the "dim" factory | software factory, build vs buy, Herdr, Pi, Claude Code, Critic, lab, expectations, dim factory |
| [02](02_A_Site_From_A_Repo_Start_With_Who_May_Read_It.md) | A site from a repo: start with who may read it | Publishing repo Markdown as a site: here.now and other free hosts, generators, public against private | here.now, static hosting, GitHub Pages, Cloudflare, Quartz, free tier |
| [03](03_The_Lab_Tests_What_A_User_Sees_And_Is_One_Layer.md) | The lab tests what a user sees, and it is one layer of testing | How `/lab` isolates, drives and reports, what it does not cover, and how agent applications are tested | lab, evals, graders, trials, Playwright agents, black-box testing |
| [04](04_Isolation_Options_The_Wall_And_What_I_Let_Through_It.md) | Isolation options: the wall and what I let through it | Isolation ranked by how hard it is to beat and to set up, from worktree to microVM and hosted sandbox, and next steps | isolation, sandbox, container, gVisor, microVM, VM, Codespaces, worktree, egress |
| [05](05_Proof_On_The_PR_And_Ticket_Screenshots_Video_Trace.md) | Proof on the PR and the ticket: screenshots, video and a trace | Capturing screenshots, video and traces, smoke runs, and attaching them to a PR and a Jira ticket | evidence, video, screenshot, Playwright CLI, trace, gh attach, Jira, smoke test |
| [06](06_Herdr_Arranges_Agents_And_The_Lab_Proves_Them.md) | Herdr arranges agents and the lab proves them | A map of Herdr, where agents come from, what the lab separates, a first session and the commands | Herdr, spaces, panes, /split, /agent, /lab, first session |

## Review reminders

| File | Name | What to review | Keywords | Note |
|---|---|---|---|---|
| [2027-01-02-try-my-isolation-options-and-try-to-beat-them-s04e01-note-04.md](../notes_for_later_use/2027-01-02-try-my-isolation-options-and-try-to-beat-them-s04e01-note-04.md) | Try to beat my own isolation | Test what my walls stop and pick a rung per kind of work | isolation, sandbox, orchestrator, worktree | [04](04_Isolation_Options_The_Wall_And_What_I_Let_Through_It.md) |
| [2027-01-02-build-an-evidence-skill-for-pr-and-jira-s04e01-note-05.md](../notes_for_later_use/2027-01-02-build-an-evidence-skill-for-pr-and-jira-s04e01-note-05.md) | Build an evidence skill for PR and Jira | Run the capture commands on one flow and attach the result | evidence, video, Playwright, Jira, gh | [05](05_Proof_On_The_PR_And_Ticket_Screenshots_Video_Trace.md) |
| [2027-01-02-run-my-first-herdr-lab-session-s04e01-note-06.md](../notes_for_later_use/2027-01-02-run-my-first-herdr-lab-session-s04e01-note-06.md) | Run my first Herdr lab session | Follow the first session, count passes and cost | Herdr, lab, Critic, first run | [06](06_Herdr_Arranges_Agents_And_The_Lab_Proves_Them.md) |
