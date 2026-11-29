# Connectors and the path to a live app

How the skill gets the rebuilt app from Claude to the person's GitHub and a live URL, with as few
clicks and pasted secrets as possible. Read on 2026-11-29. Nothing here is tested live yet;
items I could not confirm are marked **unconfirmed**.

## What each Claude surface can do

| | claude.ai web and desktop | Mobile | Claude Code (CLI or desktop) | Claude Code on the web |
|---|---|---|---|---|
| Install the skill | Upload a zip in Customize > Skills. All plans, code execution on | **unconfirmed** | `.claude/skills/`, a plugin, or skills synced from claude.ai | Repo `.claude/skills/` or synced skills. Pro and up |
| Build the app (`npm`, `vite`) | Sandbox can reach the npm registry. 30 MB per file. Zip output **unconfirmed** | Same sandbox, limits **unconfirmed** | Your own machine, no limits | Ubuntu VM, npm allowed, commands up to 10 min |
| Use connectors (GitHub, Vercel, Supabase...) | Yes, as Claude tool calls. Skill scripts in the sandbox cannot reach them | Yes, once added on web or desktop | Yes, claude.ai connectors plus local MCP | Yes, claude.ai connectors |
| Read the Claude app's code | Same chat: yes. Otherwise copy and paste | View only | Yes, from its link, saved to a local file | Yes |
| Push to GitHub | Built-in GitHub integration is read-only | No | `gh` and `git` | Existing repos only: create the repo first |

Sources: [Skills in Claude](https://support.claude.com/en/articles/12512180),
[Skills how-to](https://claude.com/docs/skills/how-to),
[Code execution](https://support.claude.com/en/articles/12111783),
[Connectors](https://support.claude.com/en/articles/11176164),
[Claude Code skills](https://code.claude.com/docs/en/skills),
[Claude Code artifacts](https://code.claude.com/docs/en/artifacts),
[Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web),
[Cloud environments](https://code.claude.com/docs/en/cloud-environments),
[Artifacts export](https://support.claude.com/en/articles/17153992).

What I take from this: **Claude Code is the smoothest place to run the skill.** It reads the app
from its link, builds it, uses the person's connectors and pushes to GitHub in one session.
claude.ai chat can do part of it, so it gets its own path below.

## GitHub

- **Claude's built-in GitHub integration is read-only.** It adds repo files to a chat or project.
  It cannot create repos or commit. ([docs](https://claude.com/docs/connectors/github))
- **GitHub's official MCP server** (`https://api.githubcopilot.com/mcp/`) can write:
  `create_repository`, `push_files` (many files in one commit, works on an empty repo),
  `create_or_update_file`, `create_branch`.
  ([README](https://github.com/github/github-mcp-server))
  - Adding it to claude.ai as a custom connector needs a personal access token or a self
    registered OAuth app. GitHub's own guide says remote OAuth in Claude Desktop is not supported
    yet. Too much friction for a non-technical person.
  - Free claude.ai plans get one custom connector, so this would use it up.
  - File contents are sent as text. PNG icons will probably not survive (inferred from the
    code). Use SVG icons, or make PNGs during the build.
- **Rate limits:** 80 content-creating requests a minute, 500 an hour. One `push_files` call per
  batch keeps well under that.
  ([docs](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api))
- **Browser upload** in GitHub takes up to 100 files and 25 MiB per file, and folders can be
  dragged in. That is a no-token way to get code in from claude.ai.
  ([docs](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository))
- **Templates:** `gh repo create NAME --template OWNER/TPL --private` copies a template in one
  command. In the browser, "Use this template" is a short form.

## Vercel

- **Deploy Button** (`vercel.com/new/clone?repository-url=...`): copies a public repo into the
  person's GitHub and deploys it in one flow. Parameters include `project-name`,
  `repository-name`, `env` (names only, values are typed by the person), `envDescription`,
  `envLink`, `stores` (for Supabase) and `redirect-url`. It clones; it does not fork.
  ([docs](https://vercel.com/docs/deploy-button/source))
- **Git import:** Vercel sees a repo only after the person installs the Vercel GitHub App with
  access to it. ([docs](https://vercel.com/docs/git/vercel-for-github))
- **Vercel MCP** (the Claude connector): `create_git_project` links an existing GitHub repo and
  deploys it, `create_project_env` sets environment variables, `deploy_to_vercel` deploys small
  apps from inline files (300 files, 4 MiB total).
  ([projects](https://vercel.com/docs/agent-resources/vercel-mcp/tools/projects),
  [env](https://vercel.com/docs/agent-resources/vercel-mcp/tools/environment-variables))
- **CLI:** `vercel link`, `vercel git connect <repo-url>`, `vercel env add <name>`.

## Supabase

- **Through the Vercel Marketplace**, Supabase is created from the Vercel dashboard and its keys
  are synced into the Vercel project. Nothing to paste. Billing goes through Vercel.
  ([docs](https://supabase.com/docs/guides/integrations/vercel-marketplace))
- It can be triggered from the Deploy Button with
  `stores=[{"type":"integration","integrationSlug":"supabase","productSlug":"supabase"}]`.
- **Vite gotcha:** only variables with the allowed prefix reach the browser. Set
  `envPrefix: ['VITE_', 'NEXT_PUBLIC_']` so the URL and publishable key reach the browser and
  `SUPABASE_SECRET_KEY` never does.

## Composio

- Needs `COMPOSIO_API_KEY` on the server. A static app cannot hold it, so the app gets one small
  server function (`api/` on Vercel) that creates sessions and runs tools.
  ([quickstart](https://docs.composio.dev/docs/quickstart))
- **No Google Cloud setup.** Composio's managed auth covers Google Calendar. The person clicks a
  Connect Link, then Google's consent screen. Google shows Composio's name there.
  ([auth](https://docs.composio.dev/docs/authentication))
- A Composio listing exists on the Vercel Marketplace, marked as an unreviewed community
  integration. **Unconfirmed** that it sets the key. Not relied on.
- That one server function is the only part that must be rewritten per host (Vercel Functions,
  Netlify Functions, Cloudflare Workers). Keep it in one file per host.

## Other hosts, for the provider setting

| Host | One-click button | Env vars | Supabase | Notes |
|---|---|---|---|---|
| Vercel | `vercel.com/new/clone?repository-url=` | `env=` names, typed in a form | `stores=` | v1 default |
| Netlify | `app.netlify.com/start/deploy?repository=` | `[template.environment]` in `netlify.toml` | `required-extensions = ["supabase"]` | Clones into the person's Git |
| Cloudflare | `deploy.workers.cloudflare.com/?url=` | Prompted from `.env.example` | No, but KV and D1 can be created | Workers only, not Pages |

All three buttons need a **public** source repo.
([Netlify](https://docs.netlify.com/site-deploys/create-deploys/#deploy-to-netlify-button),
[Cloudflare](https://developers.cloudflare.com/workers/platform/deploy-buttons/))

## The two paths

### Path 1: Claude Code (v1 default)

1. Give the skill the Claude app's link. It saves the code locally.
2. It rebuilds and checks the app on disk.
3. `gh repo create <name> --private --source . --push` (one browser login for `gh` the first
   time).
4. The person installs the Vercel GitHub App for that repo (one time).
5. Vercel connector: `create_git_project`, then `create_project_env` for `COMPOSIO_API_KEY`.
   Or the CLI.
6. Supabase only if chosen: Storage > Create > Supabase in Vercel. Keys arrive on their own.
7. In the live app: Connect Google Calendar, then Google's consent screen.

Estimate: about 20 clicks and **1 secret pasted** (`COMPOSIO_API_KEY`). The repo stays private.

### Path 2: claude.ai chat, no terminal

1. A public **starter repo** lives in this project: the PWA shell, the `platform` module, the
   server function for Composio, settings, and a Deploy Button.
2. The skill builds a Deploy Button link with `stores` for Supabase and `env=COMPOSIO_API_KEY`.
   One flow: the person gets their own repo and a live Vercel project.
3. The skill gives the app's own code as a small set of files for `src/app/`. The person drags
   them into GitHub (Add file > Upload files). Vercel redeploys.

Estimate: about 12 to 15 clicks, 1 secret, one drag and drop.

Design rule that falls out of this: **the starter does everything generic, and the skill only
writes the app's own files into one folder.** That keeps the drag-and-drop small and makes the
same starter work for every app.

## Still open

- Test a real `npm install` and `vite build` in the claude.ai sandbox, and whether it can hand
  back a zip.
- Whether `/new/clone` works when the source repo is private.
- Whether the Vercel connector can add the Supabase store by itself.
- Whether Claude Code on the web can create a new repo now (docs say no).
- Click counts above are estimates. Walk both paths once and count for real.
