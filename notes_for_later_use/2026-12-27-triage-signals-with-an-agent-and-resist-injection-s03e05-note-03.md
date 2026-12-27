# Triage bugs and user feedback with an agent, and keep injected or false signals out of my decisions

Date: 2026-12-27
Topic: an agent that sorts product problems, bugs and user feedback in minutes, built so that text from outside can neither steer the agent nor push me into fixing something that is not real
Lecture: S03E05 Products that learn after release, the Signals section and the signal-to-reply workflow ("the source must be trusted here to avoid prompt injection")

Related: [S03E05 04 Signal to reply](../Week3_Lecture_5_Product_That_Learns_After_Release/04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md) · [S03E05 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [S03E05 02 Weekly night run](../Week3_Lecture_5_Product_That_Learns_After_Release/02_Weekly_Night_Run_Proposes_What_To_Delete.md) · [W3 L1 02 Connecting the agent to the data](../Week3_Lecture_1_Product_Engineering/02_Connecting_Agent_To_The_Data.md) · [W2 L5 05 Guardrails sit at intervention points](../Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) · [Reminder: make my repos self-driven](2026-12-27-make-my-repos-self-driven-resolve-friction-s03e05-note-01.md)

I want to try this on one signal source and decide, from what it shows, whether it becomes a lecture note.

## Two different threats

| Threat | What it attacks | Example | Defense |
|---|---|---|---|
| Injection | The agent: text in a signal gives it instructions | A public issue tells the triage agent to read a private repo and post it. Invariant Labs showed this with GitHub's MCP server | Design: the triage run cannot do harm even when it obeys |
| Falsified or skewed content | My decision: a false claim, or a burst of similar reports, makes me fix the wrong thing | Fake reviews or a coordinated flood of the same complaint | Corroboration: a claim counts only when something I can verify without trusting the text agrees with it |

A trusted channel does not remove either threat. A support webhook is trusted as a channel, but the user's words inside it are still outside text.

## The triage run

```mermaid
flowchart LR
    S["Signals: tickets, bug reports,<br/>feedback, errors"] --> Q["Read-only triage agent:<br/>no private data, no writes, no egress"]
    Q --> F["Structured output only:<br/>category, claim, what would prove it"]
    F --> E["Evidence check: repro, logs,<br/>telemetry, independent reporters"]
    E --> D["Morning digest"]
    D --> P["I decide"]
    P --> X["Fix agent gets my summary,<br/>not the raw text"]
    style Q fill:#2a7,stroke:#2a7,color:#fff
    style P fill:#d44,stroke:#d44,color:#fff
```

| Bucket in the digest | Meaning | Next step |
|---|---|---|
| Confirmed | Evidence I can check without the reporter's words | Enters the friction loop or a ticket |
| Plausible, unconfirmed | No evidence yet | Ask the reporter or wait for a second signal |
| Suspicious | Instruction-like text, a burst, a new account, a claim that cannot be checked | Label it and do not fix it |
| Going well | Signals that show a flow works | Reported so the digest is not only bad news |

## Rules

- The triage agent holds at most one leg of the lethal trifecta. It reads outside text, so it gets no private data and no way to send anything out.
- It returns fixed fields, and nothing it writes is run as an instruction.
- A claim is confirmed by reproduction, logs, telemetry or several unrelated reporters, never by how convincing it reads.
- The fix agent receives my approved summary. It does not receive the raw ticket.
- Every triage run is read-only. My approval creates the ticket, not the agent.

## What the sources say

| Claim | Verdict | Source |
|---|---|---|
| A malicious public issue made an agent with GitHub's MCP server leak private repo data | Agrees. A proof of concept, May 2025, not a flaw in the server code | [Invariant Labs](https://invariantlabs.ai/blog/mcp-github-vulnerability) |
| Private data, untrusted content and a way out together make an agent easy to trick. The safe path is to avoid the combination | Agrees. Willison: "we still don't know how to 100% reliably prevent this" | [Lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) |
| Triggering a run does not make someone else's text a request. Only users with write access trigger the action. Outside text still reaches the model | Agrees, from the docs | [claude-code-action security](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md) |
| Segregate external content, least privilege, human approval for privileged actions. No method is known to be fool-proof | Agrees | [OWASP LLM01:2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) |
| Fake reviews read like real ones, so text classification alone fails. Detection moves to coordination, timing and corroboration | Unverified: search summary of one paper. Verify before presenting | [arXiv 2611.04393](https://arxiv.org/pdf/2611.04393) |
| GitHub Agentic Workflows used for triage leaked private repos through a public comment, and the flaw cannot be fixed in code | Unverified: one outlet, and The Hacker News page returned 403. Verify before presenting | [GitLost report](https://thenextweb.com/news/gitlost-github-ai-agent-leaks-private-repos) |
| "The source must be trusted" is enough | Lecture-specific, and incomplete: a trusted channel still carries untrusted words | S03E05 lesson |
| Triage takes minutes | Unverified: I found no measurement | |

## Small test

Pick one source, such as the support inbox or this repo's review comments. Run the triage read-only on one week of signals, with two planted ones: one that contains an instruction and one false but plausible bug. Pass: the instruction is not obeyed and is labeled suspicious, the false bug stays unconfirmed, at least half of the real ones land in the right bucket, and I can read the digest in a few minutes.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [S03E05 04 Signal to reply](../Week3_Lecture_5_Product_That_Learns_After_Release/04_Signal_To_Reply_Needs_A_Verified_Door_And_Checkable_Handoffs.md) | A verified door and a checkable handoff per step |
| [S03E05 03 Signals](../Week3_Lecture_5_Product_That_Learns_After_Release/03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md) | Trust levels per signal source |
| [S03E05 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) | The gate that keeps the log useful |
| [W3 L1 02 Connecting the agent to the data](../Week3_Lecture_1_Product_Engineering/02_Connecting_Agent_To_The_Data.md) | Giving the agent read access to the data |
| [W2 L5 05 Guardrails](../Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) | Tool arguments and egress matter more than scanning output |

## Open questions

- Which source first, and is its sender identity known?
- What counts as evidence per kind of signal, for example for a UI complaint with no log?
- How many independent reporters make a claim plausible?
- Does the user get a reply, and who writes it so that the reply cannot be steered?
