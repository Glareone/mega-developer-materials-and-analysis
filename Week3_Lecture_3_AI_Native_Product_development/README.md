# Week 3, Lecture 3: AI-native product development

> The agent proves its own work in a pull request, other agents review it, and fixed code, not prose, drives the steps.

Source: the S03E03 lesson text and transcript. Related: [Week 3, Lecture 2: Translating intent into agent work](../Week3_Lecture_2_SDLC_Development_Environment/README.md) · [root README](../README.md)

## What this lecture covered

```mermaid
flowchart LR
    A["Agent opens a pull request"] --> P["Proof: screenshots,<br/>preview environment, CLI"]
    P --> R["AI reviewers,<br/>different from the implementer"]
    R --> D["Deterministic checks:<br/>one validate command"]
    D --> S["A script walks the steps<br/>to merge and deploy"]
    style S fill:#d44,stroke:#d44,color:#fff
    style R fill:#d44,stroke:#d44,color:#fff
```

## Notes

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [01](01_PR_Review_Deterministic_Skills.md) | PR review deterministic skills: a script runs the steps and prints the next instruction | What deterministic means for a skill, the three layers (prose, script, hook), a state machine for shipping a pull request, what Stripe, GitHub, Claude Code, Vercel and three papers do, and a script for `review-loop` | deterministic skill, script, state machine, hook, blueprint, safe outputs, skill compilation |
| [02](02_Several_Reviewers_Find_Different_Things_Up_To_A_Point.md) | Several reviewers find different things, up to a point | Overlap of reviewers, what five studies show, what Anthropic, OpenAI, Cloudflare, Microsoft, Cursor and Devin do, and how I would combine deterministic checks with one or two AI reviewers | AI reviewer, coordinator, CodeRabbit, Bugbot, Devin, recall, precision, SAST |
| [03](03_Improve_Skills_Code_Focus_Invocation_And_Paired_Evals.md) | Improving a skill: fixed steps go into code, the skill stays small, it must actually run, and I measure with and without | Six levers with evidence (focus, code, compilation, invocation, live state, paired evals), the Stripe blueprint, and links to my other skill notes | skill, blueprint, skill compilation, invocation, SkillsBench, paired evaluation |
