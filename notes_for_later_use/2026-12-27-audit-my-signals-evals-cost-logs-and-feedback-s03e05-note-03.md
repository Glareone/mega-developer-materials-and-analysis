# Audit my signals: CI evals, cost reports, logs, transcripts and feedback

Date: 2026-12-27
Topic: which signals I use to judge my application, which ones I am missing, and how each earns its place
Lecture: S03E05 Products that learn after release, the Signals section and its figure

Related: [S03E05 03 Signals](../Week3_Lecture_5_Product_That_Learns_After_Release/03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md) · [Reminder: triage and injection](2026-12-27-triage-signals-with-an-agent-and-resist-injection-s03e05-note-03.md) · [Reminder: make my repos self-driven](2026-12-27-make-my-repos-self-driven-resolve-friction-s03e05-note-01.md) · [W2 L5 04 Local eval stack](../Week2_Lecture_5_Agent_Reliability/04_Local_Eval_Stack_With_Only_The_Judge_Endpoint_Exposed.md)

I run evals in CI and I keep two reports: how well the agent works and what its calls cost. I want to see what else counts as a signal, and treat logs as a signal on a par with user feedback.

## What I have and what I am checking

| Signal | State | What I want to find out |
|---|---|---|
| CI evals | Have | Which real failure did they miss in the last month? |
| Quality report, cost report | Have | Do both show per-run detail, so a jump can be traced to a run? |
| Logs and traces of real runs | Check | Are agent, model and tool steps recorded, and is content captured or only structure? |
| Transcripts of real runs | Check | Does anyone read a sample each week? Anthropic says graders cannot be trusted until transcripts are read |
| Webhooks and heartbeats | Check | Is any scan checking a shipped feature against its agreement? |
| Support and sales text | Check | Where does it land, and who owns reading it? |
| Implicit behavior | Check | Retries, abandoned runs, edited answers. I found little research on these |

## First steps

1. Take the last ten failures I know about and note where each was first seen: an eval, a log, a user, or by accident.
2. For each source I use, write the question, the trust level, the decision it changes and the owner.
3. Drop or fix any source with no decision.
4. Read twenty real traces and write down what the evals did not cover. Turn the top failure into an eval case.
5. Decide what content a trace may store, before turning on more tracing.
6. Ask a research subagent or a separate scout agent for candidate sources, with the team's tool list and notes as input and the table columns as the output format. Open every link it cites.

## Small test

Pass: for at least three of the ten failures I can name the signal that should have caught them, one new eval case exists from a real trace, and every source on my list has a decision attached, and every source the scout proposed has a link I opened.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [S03E05 03 Signals](../Week3_Lecture_5_Product_That_Learns_After_Release/03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md) | Signal sources, the question each answers, its trust and the decision it changes |
| [W2 L5 04 Local eval stack](../Week2_Lecture_5_Agent_Reliability/04_Local_Eval_Stack_With_Only_The_Judge_Endpoint_Exposed.md) | Running evals locally with only the judge endpoint exposed |
| [Reminder: triage and injection](2026-12-27-triage-signals-with-an-agent-and-resist-injection-s03e05-note-03.md) | A read-only triage run and the planted-signal test |
| [Reminder: make my repos self-driven](2026-12-27-make-my-repos-self-driven-resolve-friction-s03e05-note-01.md) | The parts a repository must hold |

## Open questions

- Does the cost report separate prompt, completion and tool time?
- Should an agent read the transcripts first and I read only its flags?
- Which trust level applies to an agent's own summary of a trace?
- Which sources count as trusted for the scout, and which outside research tool may see my prompts?
