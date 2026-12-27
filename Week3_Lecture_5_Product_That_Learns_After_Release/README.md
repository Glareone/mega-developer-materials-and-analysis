# Week 3, Lecture 5: Products that learn after release

> A product that learns after release listens to signals, judges them against the original agreement, and sends each lesson to the place where nobody has to learn it again. I build the parts that make the repository self-driven, and agents do the rest.

Source: the S03E05 lesson text and transcript, kept in `transcript/`. Related: [Week 3, Lecture 4: Verifying product outcomes](../Week3_Lecture_4_Verify_Outcome/README.md) · [Week 3, Lecture 3: AI-native product development](../Week3_Lecture_3_AI_Native_Product_development/README.md) · [root README](../README.md)

## What this lecture covered

```mermaid
flowchart LR
    S["Signals:<br/>logs, support, sales,<br/>webhooks, heartbeats"] --> O["Observation:<br/>result against<br/>the agreement"]
    O --> Y["Synthesis:<br/>root cause,<br/>one question for a person"]
    Y --> D["Decisions:<br/>barriers, agreement,<br/>reversibility, preferences"]
    D --> F["Feedback loops:<br/>where each lesson goes,<br/>and what to delete"]
    F -->|"signal measured again"| S
    style F fill:#d44,stroke:#d44,color:#fff
```

![Slide: three steps, quality in, catch it, contain it, then signals in so that agents do the work and the person makes only product and architecture calls](img/three-steps-then-signals-in.png)

The slide is the lecture map. Steps 1 to 3 are the earlier lectures: agents make good PRs ([W3 L3](../Week3_Lecture_3_AI_Native_Product_development/README.md)), mistakes stop before production ([W3 L4](../Week3_Lecture_4_Verify_Outcome/README.md)), and a mistake that ships stays small. This lecture adds the last step.

- **Important:** the end state. I keep only product and architecture calls, and I make that possible by building the signal path, the agreement, the gates, the limits and the places where lessons go.
- **Not important:** the speaker's picture and the slide styling.

## Notes

| File | Name | What it covers | Keywords |
|---|---|---|---|
| [01](01_Friction_Loop_Turns_Blockers_Into_Fixes.md) | A friction loop turns what blocks an agent into a fix at the contract, and it is closed only when the signal goes quiet | The five-step loop (catch, filter, route, fix, measure), the entry fields, the log or skip gate, Kody's token-cap case, OpenAI and papercuts tools, the loop for three kinds of repo | friction log, papercuts, harness engineering, guardrail, contract, signal, feedback loop |
| [02](02_Weekly_Night_Run_Proposes_What_To_Delete.md) | A weekly night run proposes what to delete, an analyzer finds it, and I decide in the morning | Why code piles up (arXiv, OpenAI, GitClear), three kinds of proposal (tests, logic, reorganize), safety rules from Uber and GitHub, where to run it (Claude Code, Codex, LangSmith, Pi) | deletion run, dead code, cleanup agent, scheduled task, mutation check, Uber AutoClean |
| [03](03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md) | CI evals show what I predicted, so I add signals from real use | The lesson's two slides (signal sources, what each team gives and needs), what each source answers, Anthropic's six methods, traces and opt-in content capture, five rules for choosing a signal, a research scout that proposes sources | signals, traces, logs, evals, feedback, OpenTelemetry, research subagent |
| [04](04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md) | A proper signal is verified at the door and safe to repeat, and each of the seven steps hands over something I can check | The bug-report workflow from signal to reply, webhook signature, delivery id, fast acknowledgement, the agreement as the gate, what each step hands over, the lesson's timeline slide and what each step runs on | webhook, signature, idempotency, agreement, proof, reply, cloud agent |
| [05](05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md) | The agent stops for me only when no safe fix exists | The synthesis slide, my three-test rule for calling a person (evidence, completeness, other features), what the question contains, sources on escalation | synthesis, escalation, decision, safe fix, handoff |

## Review reminders

| File | Name | What to review | Keywords | Note |
|---|---|---|---|---|
| [2026-12-27-compact-my-memory-file-in-the-work-repo-s03e05-note-02.md](../notes_for_later_use/2026-12-27-compact-my-memory-file-in-the-work-repo-s03e05-note-02.md) | Compact the memory and changelog file in my work repository | Archive history, keep state and gaps, add a compaction rule, test it on one task | memory file, compaction, archive | [02](02_Weekly_Night_Run_Proposes_What_To_Delete.md) |
| [2026-12-27-make-my-repos-self-driven-resolve-friction-s03e05-note-01.md](../notes_for_later_use/2026-12-27-make-my-repos-self-driven-resolve-friction-s03e05-note-01.md) | Make my repositories self-driven by resolving friction | The parts a repo must hold, three loops, a test on three real blockers | self-driven repo, friction, loops | [01](01_Friction_Loop_Turns_Blockers_Into_Fixes.md) |
| [2026-12-27-weekly-compaction-and-review-run-s03e05-note-02.md](../notes_for_later_use/2026-12-27-weekly-compaction-and-review-run-s03e05-note-02.md) | Run a weekly compaction and review pass | One scheduled run over problems, knowledge, tests and the codebase | weekly run, compaction, dead code | [02](02_Weekly_Night_Run_Proposes_What_To_Delete.md) |
| [2026-12-27 triage and injection](../notes_for_later_use/2026-12-27-triage-signals-with-an-agent-and-resist-injection-s03e05-note-03.md) | Triage bugs and feedback with an agent and resist injection | Read-only triage, evidence before action, a test with planted signals | triage, injection, corroboration | [01](01_Friction_Loop_Turns_Blockers_Into_Fixes.md) |
| [2026-12-27 LangGraph hooks](../notes_for_later_use/2026-12-27-langgraph-hooks-reuse-one-memory-node-safely-s03e05-note-04.md) | Reuse one memory node from several places in a LangGraph agent | Hook mechanisms, idempotent memory writes, hook order, a retry test | LangGraph, middleware, idempotency | [01](01_Friction_Loop_Turns_Blockers_Into_Fixes.md) |
| [2026-12-27 audit my signals](../notes_for_later_use/2026-12-27-audit-my-signals-evals-cost-logs-and-feedback-s03e05-note-03.md) | Audit my signals | List sources, give each a question, trust level and decision, read real traces, test on ten failures | signals audit, traces, cost report |  [03](03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md) |
| [2026-12-27 review the signals notes](../notes_for_later_use/2026-12-27-review-the-signals-notes-and-plan-implementation-s03e05-note-04.md) | Review the signals notes and plan how to implement them | Check each signals note, seven build stages, first decisions | signals, review, implementation plan | [03](03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md), [04](04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md) |
