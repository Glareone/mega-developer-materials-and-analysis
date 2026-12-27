# Reuse one memory node from several places in a LangGraph agent, and keep it under control

Date: 2026-12-27
Topic: calling the same node, for example one that writes to Redis, from different places (API requests and agent answers) through hooks, and which LangChain rules keep that predictable
Lecture: S03E05 Products that learn after release, a side idea from my work repository (feedback loops need reliable memory writes)

Related: [S03E05 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) · [W2 L5 05 Guardrails sit at intervention points](../Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) · [Reminder: make my repos self-driven](2026-12-27-make-my-repos-self-driven-resolve-friction-s03e05-note-01.md)

I want to compare my repo with these rules and fix the gaps. I have not seen the repo's code from this session. The first question is which of the three mechanisms below it really uses.

## Three things people call a hook

| Mechanism | Runs where | What the docs say |
|---|---|---|
| Middleware hooks `before_agent`, `before_model`, `after_model`, `after_agent`, and the wrappers `wrap_model_call` and `wrap_tool_call` | Inside the compiled graph, on every run | In LangChain v1 they replace `pre_model_hook` and `post_model_hook`. A node-style hook returns a state update that goes through the graph's reducers |
| A node added to the graph with edges, or routed with `Command(goto=...)` | Inside the graph | A node returns partial updates. `Command` adds dynamic edges, and static edges from the same node still run |
| A node function called directly as a plain function, for example from the API handler | Outside the graph | The docs do not cover this case. Nothing then applies reducers, checkpoints or retries, so the call must be safe on its own (my reading) |

My case, writing API calls and agent answers to the same memory node, probably uses the third mechanism for the API side and the first or second for the answer side.

## The shape I want

```mermaid
flowchart LR
    A["API request"] --> W["One memory writer:<br/>deterministic key, upsert"]
    B["before_agent hook"] --> W
    C["after_agent hook:<br/>the completed answer"] --> W
    W --> R[("Redis store")]
    style W fill:#2a7,stroke:#2a7,color:#fff
```

`after_model` runs after every model response, including one that only asks for a tool, so it would store intermediate entries. `after_agent` runs once, when the agent has finished, so only the completed answer is written.

## Principles from the LangChain docs

| Principle | Why it matters here | Source |
|---|---|---|
| A node re-runs from the start on retry or resume, so side effects must be safe to repeat. Use idempotency keys and an atomic conditional write or an idempotent upsert. A separate read followed by a write still races when the API path and the agent path both see the entry absent | A replayed node would write the same memory twice | [Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api), [fault tolerance](https://docs.langchain.com/oss/python/langgraph/fault-tolerance) |
| The key must be durable before the effect runs, and missing local state is not proof the effect did not happen | Build the key from the request id and the role, not from a random id | fault tolerance |
| Move non-idempotent effects out of retryable nodes, or into a separate node | A write that cannot be repeated does not belong next to a retried model call | fault tolerance, [interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) |
| Keep each middleware focused on one thing, think about order, unit test it alone | Memory writing, PII removal and summarization are three hooks, not one | [Custom middleware](https://docs.langchain.com/oss/python/langchain/middleware/custom) |
| `before_*` hooks run first to last, `after_*` hooks run last to first, `wrap_*` hooks nest | Redaction must run before the memory write on the way in, and the write must come after it on the way out | custom middleware |
| A checkpointer keeps one thread's graph state, a store keeps data across threads. Most apps use both | Cross-session memory in Redis belongs in the store | [Persistence](https://docs.langchain.com/oss/python/langgraph/persistence) |
| Do not mix static edges and `Command` routing for the same step | Both paths can run | Graph API |
| PII middleware redacts input by default and not output or tool results | The agent's answers can reach Redis with personal data unless I turn output on | [Built-in middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in) |

The docs' own memory example writes with a random `uuid7()` key inside a node. Under the replay rule above that would duplicate on a retry. That is my inference, and the docs do not say it.

## Checks on my repository

1. Name the mechanism: middleware, a graph node, or a plain function call.
2. Find every write path to the memory and count the writers. The goal is one.
3. Check the key: deterministic, or random?
4. Check the order of the hooks against redaction.
5. Check what happens when the Redis write fails: the docs say nothing about whether the answer should fail.

## Small test

Force a retry of the node after the Redis write and send one request. Pass: Redis holds one entry per request and role, the hook order matches what I wrote down, and a write failure does what I decided.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [S03E05 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md) | Why feedback loops need reliable, repeatable writes |
| [W2 L5 05 Guardrails](../Week2_Lecture_5_Agent_Reliability/05_Guardrails_Sit_At_Intervention_Points_Tool_Arguments_And_Egress_Matter_More_Than_Scanning_Output.md) | Where checks sit on the path of a call, which is where hook order matters |
| [Reminder: make my repos self-driven](2026-12-27-make-my-repos-self-driven-resolve-friction-s03e05-note-01.md) | The parts a repository must hold |

## Open questions

- Which LangChain and LangGraph versions does the repo pin? The `pre_model_hook` and `post_model_hook` names are replaced by middleware in v1, and `create_react_agent` is replaced by `create_agent` (the migration page does not use the word deprecated).
- Should a failed memory write block the answer, retry, or only log?
- Is writing raw answers to memory acceptable, or only a redacted or summarized form?
