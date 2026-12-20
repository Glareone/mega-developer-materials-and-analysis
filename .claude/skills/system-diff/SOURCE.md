# Source of this copy

Skill: `system-diff` version 0.3.0 by overment. Licence: MIT (see `LICENSE`).
Origin: https://github.com/overment/skills/tree/main/skills/system-diff, commit `8c6ea24` (2026-10-27), copied 2026-12-20.

## What is here

`SKILL.md`, `scripts/check.mjs` and `scripts/check.test.mjs`, unchanged. `LICENSE` is the repository's licence file.

## Status

Enabled as a project skill since 2026-12-20. I read `SKILL.md` and `scripts/check.mjs` in full: the checker reads one HTML file and a list of paths and prints findings, with no network calls, no subprocesses and no writes. `check.test.mjs` starts the checker with `node` and writes temporary files, and I did not run it. The skill itself runs `git`, `gh` and a headless browser, and it writes the report outside the repository. I have not run it. Review note: `Week3_Lecture_4_Verify_Outcome/04_System_Diff_Skill.md`.
