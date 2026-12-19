# AGENTS.md (docs/)

Rules for reading and writing the documentation in this folder.

## Where things go

- **What the system is now:** `architecture/`. Start at `architecture/overview.md`. Edit in place and keep it true.
- **How to operate or fix something:** `runbooks/`. One procedure per file, with the exact steps and how to check each one.
- **Why a choice was made:** `decisions/`. One Architecture Decision Record (ADR) per file.

- **What the agent may do, and who is responsible:** `ai_working_guide/`. Read the guide for the scope before acting. A task takes the highest risk level that applies (R1 to R4). At R4 (AUTH, authorization or PROD) the agent only advises.

- **What a change touches and how to check it:** `feature-map/`. Read `feature-map/README.md`, match the request to features, follow the links. Use the `feature-map` skill to build, read or update it.

## Writing an ADR

- Use the `write-adr` skill. The template is `decisions/template.md`.
- File name: `YYMMDD-kebab-case-title.md`. `261225` means 25 December 2026.
- Never edit an accepted ADR to change the decision. Write a new ADR with `supersedes:` and set the old status to `superseded by <file name>`.
- Add every new ADR to the table in `decisions/README.md`.

## Before changing the architecture

1. Read `architecture/overview.md` and the accepted ADRs that touch the area.
2. If the change contradicts an accepted ADR, write a superseding ADR first.
3. Update `architecture/overview.md` in the same change.

## Keep it clean

- Docs describe what is true now. History lives in git and in ADRs.
- No secrets, customer data or credentials.
- Links are relative and must not break.
