---
name: maintain-verification-skill
description: Periodic pass that keeps a project's verification skill and its feature map true to the app, ending in clean, changed or blocked. Use for "maintain the verification skill" or "audit the verify skill".
disable-model-invocation: true
---

# Maintain a verification skill

A feature map goes stale as soon as the app changes. This skill is the upkeep loop for a skill made by `create-verification-skill`. Cover every feature file from the source and exercise every feature live.

## Outcomes

Pick one and say which:

- **clean:** every feature has source and live coverage, nothing to ship. No branch, no PR.
- **changed:** one PR of proven corrections to the verification skill.
- **blocked:** coverage could not finish. Say exactly what blocked it.

## Edit scope

Edit only the verification skill's own folder (`SKILL.md`, `features/`, its scripts). Never edit product code. If the map describes something the app no longer does, it is either doc drift (fix the map) or a product regression (report it, do not hide it in the docs).

## Pass

0. **Locate.** Find the skill with launch and drive sections and a `features/` map, usually `.claude/skills/verify-*/`. Several: ask which. None: stop and point to `create-verification-skill`.
1. **Index hygiene.** Read `features/README.md`, list the sibling files, and fix missing, extra, duplicate or dead entries and broken links.
2. **Source read.** For each feature file, read the source and answer "how does this feature work?". Note likely drift with the path and line. One concise live recipe per feature. Spawning one read-only subagent per feature needs the user's yes. Without it, read the features one after another.
3. **Reconcile.** Merge recipes into as few app states as practical. Spot-check cited drift. Look at recent changes for user-facing surfaces missing from the map and name a source path before calling one missing.
4. **Live pass.** Required even when the source looks clean. One coordinator drives every feature at least once. Hold three rules throughout: run the doctor before the first drive and after any failed drive; evidence captured so far survives every cleanup, checked at its location; nothing a drive started outlives it. A feature that cannot be reached is `verified-unreachable` only with the concrete prerequisite and the route tried. A missing prerequisite in the map is drift. Re-drive any harness fix before it ships.
5. **Triage.** Wrong user-point-of-view text: doc drift, fix it. Working behaviour the harness cannot drive: harness gap, fix it. App behaviour that is broken: product gap, record it for the user and keep it out of the PR.
6. **Replay the breaks.** For each journey you changed, replay the recorded deliberate break and confirm the journey still fails at the named check.
7. **Report.** A table with one row per feature: feature, source read, live driven, evidence path, disposition (verified, drift fixed, harness gap fixed, product gap, verified-unreachable). Derive clean, changed or blocked from the table. For changed, re-read every changed file and open one PR. For clean or blocked, open none.

Keep short run notes in a scratch folder and do not commit them. Every start of the app, every live drive or replay, and opening a PR each need the user's yes. State the command, what it changes, how to undo it and the risk first.

Adapted from `maintain-verification-skill` in the pstack plugin by Lauren Tan, https://github.com/cursor/plugins (MIT, Copyright (c) 2026 Lauren Tan). Added here: the per-feature table, replaying recorded breaks, and the user's yes before subagents, launches and PRs.
