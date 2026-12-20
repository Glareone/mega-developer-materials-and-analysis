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
    S --> F["Feedback: signals from<br/>production, read-only"]
    F --> B["Background agents find edge cases,<br/>the plan holds what and proof"]
    B --> A
    C["Cloud agents carry the<br/>execution beyond one machine"] -.-> A
    style S fill:#d44,stroke:#d44,color:#fff
    style R fill:#d44,stroke:#d44,color:#fff
```

## Notes

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [01](01_PR_Review_Deterministic_Skills.md) | PR review deterministic skills: a script runs the steps and prints the next instruction | What deterministic means for a skill, the three layers (prose, script, hook), a state machine for shipping a pull request, what Stripe, GitHub, Claude Code, Vercel and three papers do, and a script for `review-loop` | deterministic skill, script, state machine, hook, blueprint, safe outputs, skill compilation |
| [02](02_PR_Review_Skill_Blueprint.md) | PR review skill blueprint: fixed steps go into code, the skill stays small, it must actually run, and I measure with and without | Six levers with evidence (focus, code, compilation, invocation, live state, paired evals), the Stripe blueprint, and links to my other skill notes | skill, blueprint, skill compilation, invocation, SkillsBench, paired evaluation |
| [03](03_Several_Reviewers_Find_Different_Things_Up_To_A_Point.md) | Several reviewers find different things, up to a point | Overlap of reviewers, what five studies show, what Anthropic, OpenAI, Cloudflare, Microsoft, Cursor and Devin do, and how I would combine deterministic checks with one or two AI reviewers, the context (principles, sources, boundaries) that keeps a reviewer from pushing too hard or too little | AI reviewer, coordinator, CodeRabbit, Bugbot, Devin, recall, precision, SAST |
| [04](04_Verification_Skills_Generate_The_Driver_And_Keep_Its_Feature_Map_Honest.md) | Verification skills: one generates the skill that drives my app, the other keeps its feature map honest | Cursor's create and maintain verification skills, the rules worth keeping, and what fits this Markdown repo | verification skill, feature map, doctor, drift, evidence, pstack |
| [05](05_Verification_Skills_Evidence_When_They_Help_And_Where_They_Fail.md) | Verification skills: what the author says, what public reports and research show, and where they fail | Guide advice, six public issues and pull requests on the plugin repo, seven papers, and what I change before I try them | verification skill, reward hacking, deliberate break, context file, evidence |
| [06](06_Background_Agents_Find_Edge_Cases_And_I_Keep_The_Plan_Under_Control.md) | Background agents find the edge cases, and I keep the plan under control with evidence, a round cap and my own decisions | The crossfade figure, four sources of an edge case, eleven real cases and how to read them, the controls, and what the plan holds against how involved I stay | background agents, edge case, shared notes, plan, round cap, decision list, trust, feedback loop |
| [07](07_Research_Phase_Go_As_Far_As_I_Can_Verify_Not_As_Far_As_The_Agent_Reaches.md) | Research with AI: I go as far as I can still verify, not as far as the agent can reach | The meta-level role, the research figure and four checks, Lauren Tan's supervision techniques checked against the pstack repo, what Datadog, O'Reilly and others say, and a check per research input | research, verification edge, meta level, restate, teach, recall, spec-driven, skill formation |
| [08](08_Product_Engineer_Position_Within_Organization.md) | Product engineer position within the organization: I organize the system and keep it healthy, and agents rely on it to know what to do and to be able to do it | The organization figure box by box with my notes, before and now, what OpenAI, Datadog and LangChain say, and this repo against the figure | organize, keep healthy, harness, lead agent, evidence loop, friction |
| [09](09_Cloud_Agents.md) | Cloud agents: worktrees first, then delegation to the cloud, and the better the entry, the further it scales | Two steps (worktrees, cloud agents), what Claude Code cloud sessions document, why the entry must name gaps and design flaws, which task goes where | cloud agents, worktrees, delegation, entry, scaling, AI factory |
| [10](10_Feedback_Structures_For_Agents.md) | Feedback structures for agents: let the agent use the app and see what happens, in the sandbox and in production, with production read-only | The signals figure, sandbox against read-only production, why it builds trust, what to build first | feedback, signals, sandbox, proof, session replay, read-only production |

## Review reminders

| File | Name | What to review | Keywords | Note |
|---|---|---|---|---|
| [2026-12-19-try-the-verification-skills-on-a-real-app-s03e03-note-04.md](../notes_for_later_use/2026-12-19-try-the-verification-skills-on-a-real-app-s03e03-note-04.md) | Try the verification skills on a real app, with a deliberate-break check | Re-check issues 1271 and 1245, run create-verification-skill on one app, compare with a hand-written spec, try feature-map impact mode, plan one change with three background agents | verification skill, feature map, break check, background agents | 04, 06 |
