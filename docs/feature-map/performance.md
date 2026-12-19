# Performance

Keeping runs fast, cheap and able to finish: context, cache, model choice and cost.

## Sub-features

- `context`: loading on demand, compaction, durable instructions in files.
- `cache`: stable prefix first, volatile data last.
- `cost`: cost per solved task, not token price.

## How to get to it

- Root README, Improvement map, group "Performance".
- [Context window and compaction](../../Week2_Lecture_1_Agent_Primitives/06_Context_Window_And_Compaction.md), [Cache hit rate and P90](../../Week2_Lecture_2_Building_an_Agent/09_Cache_Hit_Rate_And_P90_Latency.md), [Cost per task](../../Lecture_4_Harness/17_Cost_Per_Task.md).

## Links

- limited by ← [agent-tools-and-skills](agent-tools-and-skills.md): tool catalogs cost context ([W2L1 08](../../Week2_Lecture_1_Agent_Primitives/08_Tool_Search_Instead_Of_Many_Tools.md)).
- limited by ← [mcp](mcp.md): many servers need an allowlist and deferred loading ([W2L3 09](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/09_MCP_Tools_Loading_And_Code_Mode_With_Many_Servers.md)).

## Keep in mind

- A cache hit does nothing for reasoning time, decode speed, tool time or the number of steps ([W2L2 09](../../Week2_Lecture_2_Building_an_Agent/09_Cache_Hit_Rate_And_P90_Latency.md)).
- Token price is not task cost. Models spend different numbers of tokens on the same task ([L4 17](../../Lecture_4_Harness/17_Cost_Per_Task.md)).
- Compaction summarizes older messages and can drop details. Keep what matters in durable files ([W2L1 06](../../Week2_Lecture_1_Agent_Primitives/06_Context_Window_And_Compaction.md)).

## How to verify

- After changing a note linked above, open each linked note and confirm the claim above still matches its meaning (the wording may differ). Expected: every claim is supported by the note.
- Then run the link check described in the [README](README.md#how-to-run-the-link-check). Expected: `broken 0`.
