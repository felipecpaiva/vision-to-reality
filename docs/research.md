# Research

Everything below was read on 2026-11-29. For each source: what it is, what is good, what is
bad, and what I am taking from it. Where a page did not say something, I say so instead of
guessing.

## Tools that already move Claude apps out of Claude

### artifact-to-pwa

Source: [DEV post by the author](https://dev.to/baaqar_naqi_d8b55ec7077d0/turn-claude-artifacts-into-native-desktop-apps-zero-config-4fbe)

- What it is: one `npx` command that takes a Claude app file or published link and makes an app
  from it. Version 2 makes desktop apps; the installable web app mode is kept for older users.
- Good: takes a published link as input. Handles full HTML, HTML fragments and JSX (Babel plus
  React from a CDN, no bundler).
- Bad: the post does not say how it works or where data ends up. It claims it "wires up"
  localStorage with no code changes, with no detail. No tests or limits shown.
- Taking: accept a published link as input. Detect localStorage use automatically. Always tell
  the person where their data lives.

### claude-artifact-runner

Sources: [GitHub README](https://github.com/claudio-silva/claude-artifact-runner),
[Simon Willison's write-up, 2024-10-23](https://simonwillison.net/2024/Oct/23/claude-artifact-runner/)

- What it is: an MIT template and `npx run-claude-artifact` command with React, Vite, Tailwind
  and shadcn/ui preinstalled, so a Claude app runs on your machine as it did in Claude.
- Good: runs the app unchanged. Builds a single HTML file or a multi-file site. Has hosting
  guides for Netlify, Vercel, GitHub Pages and Cloudflare Pages. Uses hash routing so pages work
  when opened from a file.
- Bad: Simon's `npm run build` failed on TypeScript errors (`npx vite build` worked). His test
  build was 542 KB of JavaScript. The app file has to be copied in by hand. The README says it is
  not the right project for apps that need a database or APIs.
- Taking: no strict type check by default, since generated code often fails it. Ship only the
  libraries the app uses and report the bundle size. No manual file steps. The database and API
  gap it leaves open is where this project starts.

### artifact-server

Source: [GitHub README](https://github.com/plannotator/artifact-server)

- What it is: a self-hosted server to publish, version, review and share files that agents make,
  with an MCP server and an installable skill. MIT or Apache-2.0.
- Good: serves untrusted generated content from a different origin than the app and its login.
  Installs with `npx skills add`. Has a clear table of deploy targets with the data layer for
  each.
- Bad: it solves hosting and review, which is a different job from owning the app. It needs a
  running server. The README is long and the setup path is hard to follow.
- Taking: install with `npx skills add`. A table of hosting targets. Be clear about what the
  person runs and what they own. Keep the README short.

## How Claude apps work

### window.claude.complete

Source: [Simon Willison, 2025-06-25](https://simonwillison.net/2025/Jun/25/ai-powered-apps-with-claude/)

- What it is: a function inside Claude apps. The app sends one text prompt and gets one text
  answer. No chat history (apps put the history inside the prompt as JSON), no model choice.
- Who pays: the person using the app, from their own Claude plan. The maker pays nothing and
  needs no key.
- Good: exact call shape, the billing model, and the prompt tricks Claude is told to use.
- Bad: from June 2025 and partly changed in July 2025. Based on Claude's internal instructions,
  not official docs.
- Taking: the rebuilt app does not need it unless the app has an AI feature. When it does, the
  person picks: a server function with their own key, or drop the feature. Off by default.

### Claude's help page on artifacts

Source: [support.claude.com](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)

- Good: current limits. Storage is 100 MB or 25,000 records per app (20 MB text only for apps
  made before 2026-09-16). Apps that call Claude need no key and bill the viewer's plan. Apps can
  use the viewer's connected apps, such as Google Calendar. Older apps can be copied or
  downloaded; Design apps export as HTML or zip.
- Bad: nothing on running an app outside Claude, and no way to export stored data.
- Taking: intake accepts copied code, downloaded files and HTML or zip exports. Personal storage
  maps to per-user rows, shared storage to shared tables. Warn that unpublishing an older app
  deletes its data, so copy it first.

## The skill format

### Agent Skills specification

Source: [agentskills.io/specification](https://agentskills.io/specification)

- What it is: the open format for skills. A folder with a `SKILL.md` and optional `scripts/`,
  `references/` and `assets/`.
- Good: small and clear. Agents load only the name and description at first, the full
  `SKILL.md` when it is needed, and the other files only when a step asks for them. There is a
  validator, `skills-ref validate`.
- Bad: `allowed-tools` is experimental and may be ignored. Scripts may not run in every agent.
  Nothing on secrets.
- Taking: folder and `name` are `vision-to-reality` (lowercase, must match). `SKILL.md` under
  500 lines; the detail for each provider goes in its own reference file. The starter app goes
  in `assets/`. The validator runs in CI.

## Connections to other apps

### Composio: Google Calendar with Claude Code

Source: [composio.dev](https://composio.dev/toolkits/googlecalendar/framework/claude-code)

- Good: Composio handles the Google login, tokens and refresh. 47 Calendar tools, including list
  events, create event and find free slots. The user id is any string you pick.
- Bad: written for Claude Code on your own machine, not for a hosted app. The example puts the
  API key in a header on the client.
- Taking: in the rebuilt app the key goes only in the host's server environment. One owner means
  one fixed user id.

### Composio TypeScript SDK, connected accounts

Source: [docs.composio.dev](https://docs.composio.dev/reference/sdk-reference/typescript/connected-accounts)
(SDK 0.31.0)

- Good: the preferred path is a session, `composio.create(userId)` then
  `session.execute(toolSlug, args)`; the person connects their account the first time a tool
  needs it. `link(userId, authConfigId, { callbackUrl })` exists for custom setups.
- Bad: `initiate()` is retired in 2026. Composio never hands out the Google tokens, so every
  call goes through Composio.
- Taking: sessions first, `link` when needed, never `initiate`. One secret: `COMPOSIO_API_KEY`.

I also tried Composio's connections dashboard cookbook. The link returned the examples index
instead, so it is not reviewed here.

### Composio pricing

Source: [composio.dev/pricing](https://composio.dev/pricing)

- Good: free plan, no card, 10,000 tool calls a month, up to 10 accounts per app.
- Bad: on the free plan Composio stores the inputs and outputs of tool calls. Not storing them is
  a paid feature.
- Taking: say this clearly in the setup list. Keep a direct OAuth adapter on the roadmap for
  people who do not want a third party in the middle.

## Data and hosting

### Supabase connector for Claude

Source: [Supabase blog, 2026-02-03](https://supabase.com/blog/claude-connector)

- Good: official connector with 32 tools. It can create projects, run SQL, apply migrations,
  generate TypeScript types and deploy edge functions. Works on every Supabase plan.
- Bad: the post lists categories, not tool names. It does not say if the connector can read the
  project's API keys. Needs a paid Claude plan. Creating a project can cost money.
- Taking: schema changes as migrations, not loose SQL. Check the cost and ask before creating a
  project. Fall back to the Supabase CLI or dashboard for keys.

### Vercel connector and Vercel MCP

Sources: [Claude connector listing](https://claude.com/marketplace/connectors/vercel),
[Vercel MCP docs](https://vercel.com/docs/agent-resources/vercel-mcp)

- Good: it can deploy. The listing shows 7 read tools, but Vercel's docs add
  `create_deployment`, `deploy_to_vercel` and `import-claude-design-from-url` (which deploys a
  Claude Design export from its link). OAuth login, build logs and deploy status. All Vercel
  plans.
- Bad: `deploy_to_vercel` is for small apps (300 files, 3 MiB per file, 4 MiB total) and Vercel
  itself says to prefer the CLI for local projects. Which tools show up depends on the
  connection. Setting environment variables through it is not confirmed.
- Taking: the CLI when the project is on disk, the connector for small apps. Wait until the
  deploy reports READY before saying it worked. Ask before a production deploy. Never send
  `.env`, `node_modules` or `.git`.

## Still to check

- The July 2025 change to `window.claude.complete`.
- Supabase connector tool names and whether it can read API keys.
- Vercel MCP environment variable tools.
- Composio's platform pricing for SDK use, and whether the free plan's data storage can be
  avoided.
