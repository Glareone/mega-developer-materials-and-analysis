# Feature map of the course notes

A feature here is a topic area of my notes. Each file says what the area covers, how it links to the others, what to keep in mind before changing it, and how to check that a change left it intact. The format and the three ways to use it (build, impact, record) are in the `feature-map` skill.

## Baseline

- Work from the repository root. Notes are Markdown. Nothing runs.
- Relative links must resolve. Notes from Week 2 on stay within 150 lines, use Mermaid for diagrams and keep the Glossary first.
- A changed note updates its row in the folder README, and its `Related:` line in both directions.

## Conventions

- `label → feature` is an outgoing link. `label ← feature` is the same link seen from the other side.
- Every link names the note that supports it.
- A feature file changes when a note changes the area's facts or links.

## Features

| Feature | What it covers | Root map group |
|---|---|---|
| [agent-tools-and-skills](agent-tools-and-skills.md) | What the agent can call and which procedures it follows | Agent tools and skills |
| [guardrails](guardrails.md) | Code that keeps the agent inside limits, and proof that it did | Guardrails |
| [sdlc-pr-review](sdlc-pr-review.md) | The path from ticket to merge, with evidence and review | SDLC and pull request review |
| [performance](performance.md) | Context, cache, model choice and cost | Performance |
| [mcp](mcp.md) | What an MCP server shares with the harness | MCP |

## How to run the link check

Run from the repository root. It prints each relative link that points to a missing file and ends with the count. Expected last line: `broken 0`.

```bash
python3 -I - <<'PY'
import re,os,glob
bad=0
fence='`'*3
for f in glob.glob('**/*.md',recursive=True):
    d=os.path.dirname(f) or '.'
    txt=re.sub(fence+'.*?'+fence,'',open(f,encoding='utf-8',errors='ignore').read(),flags=re.S)
    for m in re.finditer(r'\]\(([^)#\s][^)#]*)',txt):
        t=m.group(1)
        if not t.startswith(('http','mailto')) and not os.path.exists(os.path.normpath(os.path.join(d,t))):
            print('BROKEN',f,t); bad+=1
print('broken',bad)
PY
```
