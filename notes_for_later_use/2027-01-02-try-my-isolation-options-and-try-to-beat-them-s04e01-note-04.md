# Try to beat my own isolation and pick a rung for each kind of work

Date: 2027-01-02
Topic: isolation options for agents, what my current setup protects, and the next rung to try
Lecture: S04E01 Software factory, the lab's "isolate" step

Related: [S04E01 04 Isolation options](../Week4_Lecture_1_Software_Factory/04_Isolation_Options_The_Wall_And_What_I_Let_Through_It.md)

I want to come back to isolation and test what my walls really stop.

## What to do

1. In my Pi container experiment, ask the agent to read a file in my home folder, call a host I did not allow and list its keys.
2. Write down where the orchestrator runs and what it can reach.
3. Start one app from two worktrees and note what collides.
4. Pick one stronger rung to try: a Docker Sandbox in clone mode, or a VM.

Pass: for each kind of work I can name the rung, and what still gets through it.

Where the topic already appears:

| Where | What it holds |
|---|---|
| [S04E01 04 Isolation options](../Week4_Lecture_1_Software_Factory/04_Isolation_Options_The_Wall_And_What_I_Let_Through_It.md) | The five rungs and how each is beaten |
| [L5 09 Local fleet lab](../Lecture_5_Workflows_not_tool_sets/09_Local_Fleet_Lab_Sandboxes_And_Worktrees.md) | Docker Sandboxes with worktrees |

## Open questions

- Which rung is approved at work?
- Did my container experiment keep Claude inside or outside the wall?
