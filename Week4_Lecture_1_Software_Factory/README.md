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
