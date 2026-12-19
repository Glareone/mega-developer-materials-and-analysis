# MCP

What an MCP server shares with the harness: tools, resources, skills, instructions and events.

## Sub-features

- `resources`: data a host reads by URI.
- `sampling`: the server asks the client to run a model call. The linked note marks it deprecated.
- `server-skills`: skills served next to tools.
- `server-instructions`: text the server asks the harness to show the model.
- `events`: a server lists event types and a client subscribes.

## How to get to it

- Root README, Improvement map, group "MCP". Sign-in problems: [mega-mcp-auth-issues.md](../../mega-mcp-auth-issues.md).
- [MCP skills and tools](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/03_MCP_Skills_And_Tools.md), [Server instructions](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/08_MCP_Server_Instructions_And_Harness_Support.md), [Events](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/13_MCP_Events_And_Lifecycle_Hooks.md).

## Links

- serves → [agent-tools-and-skills](agent-tools-and-skills.md): skills next to tools ([W2L3 03](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/03_MCP_Skills_And_Tools.md)).
- limits → [performance](performance.md): past 30 to 50 tools loading needs layers ([W2L3 09](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/09_MCP_Tools_Loading_And_Code_Mode_With_Many_Servers.md)).

## Keep in mind

- How a client places server instructions is not set by the spec, and limits differ by client. See the note for each client and its check date ([W2L3 08](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/08_MCP_Server_Instructions_And_Harness_Support.md)).
- Events is a Beta extension. How an event reaches the agent is left to the harness ([W2L3 13](../../Week2_Lecture_3_MCP_MCP+Resources_Skills/13_MCP_Events_And_Lifecycle_Hooks.md)).

## How to verify

- After changing a note linked above, open each linked note and confirm the claim above still matches its meaning (the wording may differ). Expected: every claim is supported by the note.
- Then run the link check described in the [README](README.md#how-to-run-the-link-check). Expected: `broken 0`.
