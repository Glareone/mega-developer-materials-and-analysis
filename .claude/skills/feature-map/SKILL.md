---
name: feature-map
description: Build, read or update a feature map, a folder with one Markdown file per feature and labelled links between features. Use to create a map from scratch, to list what a requested change touches before planning it, or to record what a fix taught. Triggers on "feature map", "what does this change touch", "map the features".
---

# Feature map

A feature map is a folder of short files, one per feature, that tells an agent what each feature does, how it links to the others, what to keep in mind and how to check it still works. It lives in the repo and is maintained like code.

## Where and what shape

- Folder: `docs/feature-map/` unless the repo already has one. `README.md` is the index.
- One file per feature, named `<feature>.md` in kebab-case. A feature is something a user or a reader reaches, not a code module.
- Each feature file has an H1, one paragraph in the user's words, then exactly these H2 sections in this order:
  1. `Sub-features`: short ids, one line each.
  2. `How to get to it`: every entry point a user has.
  3. `Links`: one line per link, `label → feature: why` for an outgoing link and `label ← feature: why` for the same link seen from the other file, with the feature name written as a relative Markdown link to its file. Labels are verbs or short phrases such as `feeds`, `rebuilds`, `depends on`, `no preload into`. A link names a source (a code path or a note) for the claim.
  4. `Keep in mind`: facts that make a change to this feature risky. Specific lines only. No repository overview.
  5. `How to verify`: the exact steps or command and the observable result that prove it works.
- `README.md` holds the baseline state a recipe starts from, the driving conventions, and the list of features with one line each.

## Build from scratch

1. Read the existing index files and docs first. Reuse their names for features.
2. List candidate features from entry points (routes, commands, menus, README headings). Start with the top 3 to 5.
3. For each feature, fill the five sections from what exists. Do not invent a link or a fact. If a link has no source, leave it out.
4. Add every feature to the `README.md` index in the same change.
5. Check that every relative link resolves and every link in `Links` has its reverse noted in the other file when the other feature depends on it.

## Impact: what does this change touch?

1. Read `README.md` only. Match the user's words to features.
2. Open those feature files. Follow `Links` one step in both directions.
3. Reply with: features touched, the order (what others depend on goes first), the `Keep in mind` lines that apply, and the `How to verify` recipe for each.
4. Stop and let the user decide. Do not start the plan.

## Record what a fix taught

After a fix, add one line to `Keep in mind` in the feature file where the cause lived, with its source. Add or correct a link if the fix showed a dependency the map lacked. Change only the map, never product code, in this step.

## Rules

- Plain words, short sentences. No secrets, customer data or credentials.
- A map file never states more than the source supports. Unknown stays out.
- Running a recipe that launches an app or installs anything needs the user's yes.
