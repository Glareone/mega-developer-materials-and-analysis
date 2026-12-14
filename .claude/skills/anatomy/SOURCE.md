# Source of this copy

Skill: `anatomy` by wheresryan22. Licence: MIT (see `LICENSE`).
Origin: https://github.com/wheresryan22/anatomy, commit `1482e846` (2026-10-18), copied 2026-12-13.
Page: https://skills.wheresryan.sh/anatomy

## What is here

`SKILL.md`, `LICENSE`, `agents/openai.yaml`, `evals/evals.json` and `examples/` (the eight examples that `SKILL.md` names, 25 MB: build scripts, built HTML pages, PDFs), unchanged.

## What is not here, on purpose

`kit/` (about 700 KB of scripts), `scripts/` (headless Chrome and build tools) and `references/` (about 310 KB). The example build scripts import from `kit/`, so this copy is for reading, not for running. The built pages in `examples/` open in a browser as they are.

## Status

Enabled as a project skill since 2026-12-13, scripts not reviewed. Without `kit/`, `scripts/` and `references/` it cannot build a figure, and its build and capture steps would run `node` and headless Chrome. Review note: `Week3_Lecture_2_SDLC_Development_Environment/11_Anatomy_Skill_Draws_An_Idea_As_A_Working_Machine_At_A_High_Cost.md`.
