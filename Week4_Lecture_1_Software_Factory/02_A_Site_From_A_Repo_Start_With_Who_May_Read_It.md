# 02. A site from a repo: start with who may read it

> For public material I use GitHub Pages, for private material a host with a login, and here.now for quick snapshots. The generator and the host are two separate choices, so I can swap either.

Related: [01 Software factory: buy the parts, build the judgment](01_Buy_The_Factory_Parts_Build_Its_Judgment.md) · [W3 L5 01 Friction loop](../Week3_Lecture_5_Product_That_Learns_After_Release/01_Friction_Loop_Turns_Blockers_Into_Fixes.md)

Source: the S04E01 video transcript, where the lecturer names here.now for snapshot pages, and the vendor pages in the fact-check table. Checked 2027-01-02. I created no account and published nothing.

## Glossary

| Term | What it means here | Same thing elsewhere | Not to be confused with |
|---|---|---|---|
| Static site | Ready files served as they are, with no server code | Jamstack site | A web app |
| Generator | The tool that turns a folder of Markdown into a site: Quartz, Starlight | Static site generator (SSG) | The host |
| Host | The service that serves the files on a URL | Static hosting, CDN | The git repository |
| CI publish | A job that builds and uploads the site on every push | Pipeline, GitHub Action | A manual upload |
| Access control | Who can open the URL | Login, password, allow-list | Repository visibility |
| Free tier | The plan with no fee and with limits | Hobby, Starter | Open source |

## 1. The problem

My projects keep knowledge in Markdown across several repositories. I want it easy to read, easy to track and simple to update, ideally at no cost.

## 2. The pipeline

```mermaid
flowchart LR
    R["Repo: Markdown<br/>and images"] --> G["Generator"]
    G --> Q{"Who may<br/>read it?"}
    Q -->|"anyone"| P["GitHub Pages"]
    Q -->|"only me or a list"| L["Host with a login"]
    Q -->|"one-off snapshot"| H["here.now"]
    style Q fill:#d44,stroke:#d44,color:#fff
    style R fill:#2a7,stroke:#2a7,color:#fff
```

The repository stays the single source: git history tracks changes, and a push updates the site. GitHub already renders Markdown and [Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams), so a site is worth it only for search, navigation or readers without repository access.

## 3. Hosts

| Host | Free limits that matter | Private reading on free | Publish from git | Watch out |
|---|---|---|---|---|
| [here.now](https://here.now/pricing.md) | 10 GB, 500 sites, 2,500 files per site | Password, invite-only, owner-only | Upload by API or agent skill, no git sync found | Anonymous sites expire in 24 hours |
| [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) | 1 GB site, 100 GB a month (soft) | No | Built in | Private repo needs a paid plan, and the site is [still public](https://docs.github.com/en/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site) |
| [Cloudflare Workers](https://developers.cloudflare.com/workers/platform/limits/) | 20,000 files, 25 MiB per file | Cloudflare Access, [50 users](https://www.cloudflare.com/plans/zero-trust-services/) (verify the pairing before presenting) | CI | New sites [start on Workers](https://developers.cloudflare.com/pages/), not Pages |
| [GitLab Pages](https://docs.gitlab.com/user/project/pages/pages_access_control/) | 1 GB site | Project members only | GitLab CI | My repos would have to be on GitLab |
| [Netlify](https://www.netlify.com/pricing/) | 300 credits a month, 15 per production deploy | Not checked | Built in | Deploys alone use up the credits at 20 a month |
| [Vercel Hobby](https://vercel.com/docs/plans/hobby) | 100 GB a month | Vercel login | Built in | [Non-commercial only](https://vercel.com/legal/terms), and the terms allow training on my content |

GitHub also says Pages is not meant as free hosting for an online business or commercial service.

## 4. Generators

| Generator | Why pick it | Why not |
|---|---|---|
| [Quartz](https://quartz.jzhao.xyz/features/) | Built for linked notes: Mermaid, wikilinks, search, hidden or encrypted pages | Needs Node 22. My relative `.md` links need a test |
| [Astro Starlight](https://starlight.astro.build/) | Good for product documentation | Beta, Mermaid through a plugin |
| [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) | Mermaid built in | **End of life on 5 May 2027**. Its successor is [Zensical](https://zensical.org/) |
| [VitePress](https://vitepress.dev/) | Small documentation sites | Mermaid support not checked |

I start with Quartz because my notes are already a web of links.

## 5. here.now: what it is good for

The lecturer uses it to share a snapshot page from a side conversation. That fits: one command from an agent, a link, done.

| Good for | Not for |
|---|---|
| Snapshots, prototypes, a page for one review | The long-term home of my knowledge |
| A private link with a password or invite | Anything sensitive: the pages I read name no operating company and show no content terms |

It changes fast: public profiles were retired on 29 December 2026 and the Drives feature is being retired. I keep the source in git so the host stays replaceable.

## 6. What I do for my repos

| Material | Where it goes |
|---|---|
| My own public projects | GitHub Pages, built by CI |
| Private personal notes | Cloudflare with Access, or here.now invite-only |
| Course material: transcripts, lesson text, figures | **Not published.** It belongs to the course authors |
| Anything from work | **Only on company-approved hosting** |

Before the first publish of a repository I check for secrets, personal data, local paths and other people's material. A published page can be copied or cached even if I delete it later.

## Cautions

- "Private repository" does not mean "private site" on GitHub Pages.
- A password page protects reading, not the copy the host holds.
- Limits and prices change. I re-check them before moving a project.

## Summary

Decide the audience first, keep git as the source, and let CI publish. here.now is for sharing quickly, not for keeping knowledge.

## Open questions

- Does Quartz resolve my relative `.md` links and folder `README.md` files without rewriting them?
- Which of my repositories have readers who cannot use GitHub?

## Fact-check

| # | Claim | Verdict | Source | Checked |
|---|---|---|---|---|
| 1 | here.now hosts static sites with a free tier (lecturer) | **Agrees** | [Pricing](https://here.now/pricing.md), [docs](https://here.now/docs.md) | 2027-01-02 |
| 2 | Building a similar service is fairly trivial (lecturer) | **Lecture-specific** | Lecture | 2027-01-02 |
| 3 | A private repo can publish a Pages site on GitHub Free | **Differs**: it needs a paid plan | [GitHub plans](https://docs.github.com/en/get-started/learning-about-github/githubs-plans) | 2027-01-02 |
| 4 | MkDocs Material is a safe default for Markdown sites | **Outdated** | [Project page](https://squidfunk.github.io/mkdocs-material/) | 2027-01-02 |
| 5 | Cloudflare Access can protect a free static site | **Unverified** | Limits pages read, pairing not | 2027-01-02 |
| 6 | GitHub renders Mermaid in Markdown | **Unverified** | Page linked in section 2, not read | 2027-01-02 |

## Sources

- The links in sections 2 to 5 and in the fact-check table.
- My own reasoning: the audience-first rule, the picks in sections 4 and 6, and the publish check.
