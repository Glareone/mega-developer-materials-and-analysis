---
name: create-verification-skill
description: Generate a project-local verification skill that launches the app, drives it like a user, captures evidence and cleans up, plus a seeded feature map. Use for "create a verification skill", "make a verify skill for this repo", or when a project has no scripted way to prove behaviour.
disable-model-invocation: true
---

# Create a verification skill

Write `.claude/skills/verify-<app>/SKILL.md` for the repo in front of you. The next agent reads it cold, mid-task, having never seen the app. Ask the user before installing anything and before every launch of the app.

## 1. Interview the repo, not the user

Answer from the code and ask only what you cannot observe:

- **Surface:** what does a user touch (web UI, CLI, desktop, API, mobile, library)? List every client, not only the human one: API keys, hooks, webhooks, other programs.
- **Run:** the repo's own documented start command, ports, env vars, seed data, auth.
- **Drive:** an existing harness first (Playwright or Cypress specs, scripts, curl-able endpoints). Then a generic recipe: browser for web, a terminal session for CLI, HTTP for services.
- **Observe:** screenshots, transcripts, response bodies, logs, exit codes, stored state.
- **Isolate:** can two instances run side by side? If not, say so in the skill.
- **Existing tests:** list what they actually assert and where they use mocks. The skill reuses that coverage and drives the real app only for what the tests leave open.

If the checkout does not build or start, fix that first or report it. A skill written against a broken base teaches wrong steps.

## 2. Write the skill

Frontmatter with `name: verify-<app>` and a `description` naming the app, the surface and when to use it. Sections, each filled from the interview with no placeholders:

- **Launch:** the exact command and how to tell it is usable. Ready means usable from an empty data dir with migrations and seed data done, not "a process answers". Include teardown.
- **Doctor:** one read-only check: process up, right build, port owned by this run, auth valid.
- **Drive:** real selectors and commands from this repo. Prefer stable handles (ARIA labels, data attributes, route paths) over coordinates.
- **Evidence:** what to capture and where. Exercise the real user path, not internal setters or test endpoints. Capture the action and the resulting state, and verify side effects. When a dry run exists, observe what it skips. Write evidence to a named run folder and do not rewrite it afterwards.
- **Cleanup:** stop only what this run started, never by process name. Remove instances and scratch state, never the evidence.
- **Helpers:** every script is executable and its call is shown in the skill.

## 3. Seed the feature map

Follow the `feature-map` skill. Create `features/` inside the verification skill with an index and one file per feature, 3 to 5 to start, each with its `How to verify` recipe. A journey that cannot pass on the seed data reports a failure, and the reason goes in `Keep in mind`. Never weaken a journey to make it pass.

## 4. Prove it, and prove it can fail

1. Run the skill once: launch, doctor, drive one mapped feature, capture evidence, clean up, and confirm the evidence is still there. Each launch and each live drive needs the user's yes, and the request states the command, what it changes, how to undo it and the risk. Read-only checks (reading files, grep) need none.
2. Break that feature on purpose in a scratch copy or revert it afterwards. Run the journey, with the user's yes for that run and the same four points stated. It must fail at the check that names that behaviour. If it passes, tighten the check and repeat. Record the break and the failing check in the feature file.
3. If you proved it in a stand-in (a container for a VM), list the setup steps the stand-in did that the target will not. Those stay unverified.

A skill never run is a draft. A skill never seen failing is not proven.

## 5. Hand over

Say what was driven, what the evidence is and where, which break was caught, what was not covered, and point to `maintain-verification-skill`.

Adapted from `create-verification-skill` in the pstack plugin by Lauren Tan, https://github.com/cursor/plugins (MIT, Copyright (c) 2026 Lauren Tan). Added here: the break check, reuse of existing tests, all clients as surfaces, a named run folder, and the user's yes before first launch.
