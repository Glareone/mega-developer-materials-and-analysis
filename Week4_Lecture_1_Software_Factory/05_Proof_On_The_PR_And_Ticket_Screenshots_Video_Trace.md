# 05. Proof on the PR and the ticket: screenshots, video and a trace

> I give the agent one recipe: run the app, drive the changed flow, capture a screenshot, a short video and a trace, check them, and attach them to the PR and the Jira ticket. The tools exist. The recipe and the flows are mine.

Related: [W3 L4 01 Evidence matches the risk](../Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md) · [W3 L2 14 Five ways to show a change](../Week3_Lecture_2_SDLC_Development_Environment/14_CodeRabbitExplain_vs_GithubImage_vs_PlaywrightToHaveScreenshot_vs_MermaidDiff_vs_ShowMeSkill.md) · [W3 L2 21 The agent verifies the job](../Week3_Lecture_2_SDLC_Development_Environment/21_Agent_Verifies_Browserbase_AgentComputer.md) · [03 The lab and testing](03_The_Lab_Tests_What_A_User_Sees_And_Is_One_Layer.md)

Source: the S04E01 video transcript (screenshots, video and video critique in the lab) and the pages in [Sources](#sources). Checked 2027-01-02. I ran none of these commands.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Artifact | A file that shows what happened: image, video, trace, report | Evidence | A build package |
| Smoke test | A short run that shows the main flow still works | Sanity check | Full regression |
| Trace | A recorded run with page snapshots, actions, network and console | Playwright trace | A model call trace |
| CLI skill | A command-line tool plus a file telling the agent how to use it | Skill | An MCP server |
| MCP server | A program that offers tools to an agent | Connector | A CLI |

## 1. The problem

A PR with only a diff makes the reviewer guess what the user sees. I want proof on the PR and on the ticket, made the same way every time.

## 2. The flow

```mermaid
flowchart LR
    A["Start the app<br/>from the branch"] --> B["Drive the<br/>changed flow"]
    B --> C["Capture: shots,<br/>video, trace"]
    C --> D["Check: assertions,<br/>console, network"]
    D --> E["Redact and<br/>review"]
    E --> F["PR"]
    E --> G["Jira ticket"]
    style D fill:#2a7,stroke:#2a7,color:#fff
    style E fill:#d44,stroke:#d44,color:#fff
```

| Change | Capture | Why |
|---|---|---|
| UI layout | Before and after screenshot | Seen in one look |
| User flow | Video with chapters | Shows order and feel |
| Bug fix | Video of the failure, then of the fix | Proves the cause was hit |
| Failure to analyse | Trace | Network, console and page state |
| Command-line tool | [VHS](https://github.com/charmbracelet/vhs) recording from a script | Repeatable, and it writes text files to compare |
| API or backend | Test output and logs, no video | A picture adds nothing |

## 3. Capture tools

| Tool | Use it for | Note |
|---|---|---|
| [Playwright CLI](https://github.com/microsoft/playwright-cli) | An agent driving a browser: screenshot, video, chapters, trace | Its authors say it uses fewer tokens than MCP for coding agents |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | The same through MCP | Video and trace are extra capabilities to switch on |
| [Playwright tests](https://playwright.dev/docs/videos) | CI: `video` and `trace` set to `retain-on-failure` | No model involved |
| [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Performance, console and network analysis | Chrome only, usage statistics on by default |
| [toHaveScreenshot](https://playwright.dev/docs/test-snapshots) | Failing a build on visual change | Baselines differ by operating system |

```bash
playwright-cli open http://localhost:3000
playwright-cli video-start evidence.webm
playwright-cli video-chapter "Guest books one night"
playwright-cli screenshot --filename=after.png
playwright-cli video-stop
```

## 4. Attaching

| Target | How | Limits |
|---|---|---|
| GitHub PR or issue | [`gh pr comment 12 --attach after.png`](https://docs.github.com/en/github-cli/github-cli/attaching-files-with-github-cli) | Needs `gh` [2.99.0 or later](https://github.blog/changelog/2026-09-01-github-cli-media-in-issues-pull-requests-and-comments). Images and video. 10 MB images; video 10 MB on free, 100 MB on paid plans. MP4, MOV or WEBM |
| Jira ticket, API | [`POST /rest/api/3/issue/{key}/attachments`](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-attachments/) with header `X-Atlassian-Token: no-check` and form field `file` | Size is set per site: `GET /rest/api/3/attachment/meta` |
| Jira ticket, agent | Atlassian MCP tool [`uploadAttachmentToJiraIssue`](https://developer.atlassian.com/cloud/rovo-mcp/guides/supported-tools/) | Write permission; parameters not documented on that page |
| Large or raw files | [CI artifacts](https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts) such as traces | They expire; link them, do not rely on them forever |

These Jira rows are for Jira Cloud. Files attached in a **public** repository are [open without sign-in](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/attaching-files).

## 5. The recipe as a skill

The skill is the part I build. A sketch:

```markdown
---
name: evidence
description: Use before opening a PR that changes what a user sees or runs.
---
1. Start the app from this branch. Use test data only.
2. Read the ticket's acceptance criteria. Drive each one.
3. Save one screenshot per criterion and one video under 10 MB.
4. Fail if the console or network shows errors.
5. List what was NOT checked.
6. Show me the files. Attach to PR and ticket only after my yes.
```

Claude Code ships [`/run` and `/verify`](https://code.claude.com/docs/en/skills), which launch the app and can record a per-project recipe. That page does not mention screenshots or video, so the capture step is mine to add.

A model can also watch the video: Gemini [accepts video](https://aistudio.google.com/docs/video-understanding) and by default samples one frame a second, so quick flickers can be missed. The lecturer uses this to critique the user experience. I treat it as a second opinion, not a pass.

## Cautions

- Screenshots and videos capture names, emails, tokens and internal URLs. I use test data and look before attaching.
- An agent that records its own proof can record the wrong thing. For risky changes a process it does not control captures the evidence ([W3 L4 01](../Week3_Lecture_4_Verify_Outcome/01_PR_Changes_And_R1-R4_Level_Of_Trust.md)).
- A video shows one path. It does not replace tests.
- Work evidence stays in work systems and approved tools.

## Summary

Adopt the capture tools, build the recipe, attach with `gh --attach` and the Jira API, and keep a person between capture and publishing.

## Open questions

- Is my work Jira Cloud or Data Center, and is the Atlassian MCP server approved there?
- Which three flows are worth a smoke video on every release?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | Screenshots and videos make good artifacts of a lab run (lecturer) | **Agrees** | [Playwright](https://playwright.dev/docs/videos) | 2027-01-02 |
| 2 | Video can be fed to a model to critique the experience (lecturer) | **Agrees** for reading video; critique quality **Unverified** | [Gemini video](https://aistudio.google.com/docs/video-understanding) | 2027-01-02 |
| 3 | `gh` can attach media to PRs | **Agrees** | [GitHub docs](https://docs.github.com/en/github-cli/github-cli/attaching-files-with-github-cli) | 2027-01-02 |
| 4 | Jira accepts attachments by REST | **Agrees** | Atlassian's published API specification | 2027-01-02 |
| 5 | The command block in section 3 works as written | **Unverified**, verify before presenting | [playwright-cli README](https://github.com/microsoft/playwright-cli) | 2027-01-02 |

## Sources

- The links in sections 2 to 5.
- My own reasoning: the capture table by change type, the flow and the skill sketch.
