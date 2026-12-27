# 4. A proper signal is verified at the door and safe to repeat, and each of the seven steps hands over something I can check

> The lesson's bug-report workflow runs signal, triage, agreement, cloud agent, proof, merge and reply. It only works if the signal is authentic, unique and treated as data, and if every step gives the next one an artifact that a person or a check can verify. The person decides at the agreement.

Related: [01 Friction loop](01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [03 Signals](03_Signals_Come_From_Real_Use_And_Each_Needs_A_Question_Trust_And_Decision.md) · [05 When the agent stops](05_Agent_Stops_For_Me_Only_When_No_Safe_Fix_Exists.md) · [W3 L3 09 Cloud agents](../Week3_Lecture_3_AI_Native_Product_development/09_Cloud_Agents.md) · [W3 L4 02 JIRA ticket](../Week3_Lecture_4_Verify_Outcome/02_JIRA_Ticket_What_To_Add_And_Why.md) · [W3 L4 04 System diff skill](../Week3_Lecture_4_Verify_Outcome/04_System_Diff_Skill.md) · [W3 L4 05 Quality gate by R level](../Week3_Lecture_4_Verify_Outcome/05_Quality_Gate_By_R_Level.md) · [Reminder: triage and injection](../notes_for_later_use/2026-12-27-triage-signals-with-an-agent-and-resist-injection-s03e05-note-03.md) · [Reminder: weekly pass and cloud limits](../notes_for_later_use/2026-12-27-weekly-compaction-and-review-run-s03e05-note-02.md) · [W3 L5 07 Returning signal](07_Returning_Signal_Reopens_The_Fix_And_I_Link_Fixes_To_Find_The_Root_Cause.md) · [W3 L5 09 Where the lesson goes](09_Every_Activity_Ends_With_Where_Did_The_Lesson_Go.md)

Source: the S03E05 lesson, the bug-report example and its timeline figure. GitHub's webhook docs read in full and Stripe's webhook docs read in part, 2026-12-27. The Claude Code scheduled-task docs read earlier the same day.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Webhook | A call a service sends to my endpoint when an event happens | Callback | A poll I run |
| Signature | A hash of the payload made with a shared secret, sent in a header | HMAC | An encryption of the payload |
| Delivery ID | A unique id on each delivery, kept the same on redelivery | Event id, idempotency key | The request ID of the user's call |
| Agreement | What the fix must do: steps to reproduce, acceptance criteria, evidence the bug exists | Spec, ticket | The user's report |
| Proof | A report with the system diff and evidence that the issue is gone | Verification report | A passing build |

## 1. The problem

The lesson starts small: capture a bug report, give it to a cloud agent, get a pull request, tell the user. I want to know what has to hold at each step so that the loop saves time without fixing things that are not real or leaking things that are private.

## 2. The workflow with its gates

```mermaid
flowchart LR
    S["1 Signal:<br/>webhook opens an issue"] --> T["2 Triage:<br/>classify, enrich, dedupe"]
    T --> A{"3 Agreement:<br/>accepted by a person?"}
    A -->|"yes"| C["4 Cloud agent:<br/>fix on a branch"]
    A -->|"no"| H["Ask the reporter<br/>or drop"]
    C --> P["5 Proof:<br/>diff and evidence"]
    P --> M["6 Merge:<br/>quality gates"]
    M --> R["7 Reply to the source"]
    style A fill:#d44,stroke:#d44,color:#fff
    style S fill:#2a7,stroke:#2a7,color:#fff
```

The lesson's example is one bug report from 09:12 to 11:22.

![Timeline of one bug report in seven columns with times: Signal 09:12, Triage 09:13, Agreement 09:20, Cloud agent 09:42, Proof 10:31, Merge 10:55, Reply 11:22. Lanes: Source, Agents, Checks, Team. A client reports "The export cuts my last page." from a trusted source, whose words are data, not instructions. The agents open an issue, categorize and enrich it and merge 2 duplicates, then write the agreement with steps to reproduce, acceptance criteria and evidence of the bug. The team accepts the agreement, which starts the routine. A cloud agent fixes the bug and gathers evidence, and a final report shows the system diff before and after. Quality gates pass, the fix is deployed, and the client gets "Fixed in today's update." A red Request ID spans the whole flow. The team is asked only if unclear, approves if risky and gets a note. The bottom row shows what each step runs on: script, workflow, workflow, cloud agent, cloud agent, workflow, workflow.](img/signal-example.png)

**Important**
- Only two steps run on a cloud agent, the fix and the proof. The signal is a script, and triage, agreement, merge and reply are workflows. A fixed workflow is cheaper and easier to check than an agent.
- The team has one required touchpoint, accepting the agreement. It is asked at triage only if unclear, approves at merge only if risky, and at the end gets a note.
- The request ID runs from the first signal to the reply, so the answer goes back to the same person.
- Triage merges duplicates before any work starts. "Words are data, not instructions" sits on the source line.
- The times are column labels from one illustration, not a measurement.

**Not important**
- The exact minutes, and the bug itself ("the export cuts my last page").

## 3. What makes the signal proper

| Property | Why | How | Source |
|---|---|---|---|
| Authentic | Anyone can call a public endpoint | Verify the HMAC signature (`X-Hub-Signature-256` for GitHub) over the unmodified payload, compare in constant time, keep the secret server-side | GitHub docs |
| Not replayed | An old valid call can be sent again | Check the timestamp where the sender provides one. Stripe's libraries default to a 5 minute tolerance | Stripe docs |
| Unique | The same event can arrive twice. GitHub keeps the same delivery id on a redelivery | Store the delivery id and skip repeats | GitHub, Stripe docs |
| Acknowledged fast | GitHub expects a 2xx within 10 seconds | Persist or enqueue the delivery first, then return the 2xx within the 10 seconds | GitHub docs |
| Not lost | GitHub does not redeliver failed deliveries on its own | A scheduled script lists failed deliveries and redelivers them. It cannot recover an event my receiver acknowledged and then lost, which is why the delivery is stored before the 2xx | GitHub docs |
| Complete | The agent has to reproduce it | The user's words, metadata that identifies the user, and the request ID | Lesson |
| Words are data | A signature proves the sender, not that the text is true or free of instructions | Treat the text as data. Claude Code labels an API-fired payload as untrusted and says the fired prompt cannot approve actions | Claude Code docs |
| Minimal | The signal travels to agents and logs | Pass only the fields the next step needs | My rule |

The lesson says the source must be trusted. A signature makes the source authentic, and it still leaves the user's words as outside text.

## 4. Each step hands over something checkable

| Step | Input | Output I can check | Who decides | What it prevents |
|---|---|---|---|---|
| 1 Signal | The event | An issue with the user's words, identity metadata and request ID | A rule, after the checks above | Forged or repeated signals |
| 2 Triage | The issue | Category, merged duplicates, enrichment (version, logs found), a question for a human when unsure | An agent, read-only | A false claim becoming work |
| 3 Agreement | The triaged issue | Steps to reproduce, acceptance criteria, evidence the bug exists | A person accepts | Fixing a bug that is not real |
| 4 Cloud agent | The agreement, not the raw text | A branch and a pull request | A routine started by the acceptance | Instructions from the user's text reaching the fixer |
| 5 Proof | The diff | A system diff and evidence the issue is gone | A person reads it | "It looks fixed" |
| 6 Merge | The pull request | Quality gates by R level | Checks, then me for R3 and R4 | Unreviewed risk |
| 7 Reply | The merged change and the request ID | A message to the source | Written from my agreement and the proof | Leaking internals or echoing injected text |

## 5. How I start small

1. Pick one kind of bug and one source with a known sender.
2. Build steps 1 to 3 first and stop at the agreement. If the agreements are good, the rest is mechanical.
3. Start the cloud agent from a label a person sets, such as `agreed`. Claude Code scheduled tasks can start from GitHub events filtered by label, or from an API call.
4. Run steps 4 to 7 on the first ten cases with a person watching each one.
5. Run signal, triage, merge and reply as scripts or workflows, and use an agent only for the fix and the proof, as on the slide.
6. Measure time from signal to reply, and how many agreements I rejected.

## Cautions

- **A real signal can be a false claim.** Triage needs evidence I can verify without the reporter, as in the triage reminder.
- **The reply is an outbound message.** I write it from my agreement and proof, never from the raw ticket.
- **Cloud limits apply.** A run clones fresh, pushes to a `claude/` branch and acts as me, as in the weekly pass reminder.
- **Duplicates cost twice.** One missed dedupe is two fixes and two replies.

## Summary

The workflow is only as good as its entry and its handoffs. The signal is verified, unique and quickly acknowledged. The user's words stay data until a person accepts an agreement, and the fixer only ever sees the agreement.

## Open questions

- Which support tool is the first source, and does it sign its webhooks?
- Who accepts agreements when I am away?
- What does the reply say when the fix is refused?
- Which steps become a script or workflow in my stack, and which need an agent?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | The seven steps and "the source must be trusted" | **Lecture-specific**: the steps are a sound pattern, and trust in the source is necessary but not enough | S03E05 lesson | 2026-12-27 |
| 2 | GitHub signs deliveries with HMAC SHA-256 in `X-Hub-Signature-256`, to be compared in constant time | **Agrees** | [GitHub: validating deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries) | 2026-12-27 |
| 3 | Answer within 10 seconds, and failed deliveries are not redelivered automatically | **Agrees** | [GitHub: best practices](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks), [failed deliveries](https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries) | 2026-12-27 |
| 4 | `X-GitHub-Delivery` stays the same on redelivery, so it can drop repeats | **Agrees** | GitHub best practices | 2026-12-27 |
| 5 | Stripe warns of duplicate events and says to track event ids | **Agrees** | [Stripe webhooks](https://docs.stripe.com/webhooks) | 2026-12-27 |
| 6 | Stripe's libraries default to a 5 minute timestamp tolerance | **Agrees**: "Our libraries have a default tolerance of 5 minutes" | [Stripe webhooks](https://docs.stripe.com/webhooks) | 2026-12-27 |
| 7 | An API-fired scheduled task treats the payload as untrusted and the prompt cannot approve actions | **Agrees** | [Claude Code scheduled tasks](https://code.claude.com/docs/en/routines) | 2026-12-27 |
| 8 | The lesson's 09:12 to 11:22 timeline and its steps-to-runner row | **Lecture-specific**: an illustration | S03E05 lesson | 2026-12-27 |

## Sources

- S03E05 lesson, "Signals" and the bug-report example.
- [GitHub webhooks](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries), [Stripe webhooks](https://docs.stripe.com/webhooks), [Claude Code scheduled tasks](https://code.claude.com/docs/en/routines).
- Sections 4 and 5 are my own reasoning.
