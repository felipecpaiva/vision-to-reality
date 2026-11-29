# Vision

## The goal

Keep everything a Claude app can do, and drop the parts that tie it to Claude.

A Claude app is quick to make. Owning it is the hard part:

- Its data sits in Claude's storage (100 MB per app on current plans, 20 MB text only for apps
  made before 2026-09-16). Unpublish an old app and the data is gone.
- Its connections to Google Calendar, Slack and the rest go through the connectors of whoever is
  using it.
- Any AI call inside it runs on the user's Claude plan, with that plan's limits.
- It only runs on claude.ai.

Vision to Reality rebuilds the app so none of those are true anymore. The person ends up with a
normal web app they can host anywhere, change freely, and keep using if they cancel Claude.

## Rules the project follows

1. **No runtime lock-in.** The app it produces never needs Claude to run.
2. **No runtime tokens by default.** Tokens are spent once, during the rebuild. AI features in
   the finished app are opt-in and use the owner's own key.
3. **Providers are settings.** Hosting, data, connections and AI each sit behind
   one small interface. v1 ships one or two providers for each. Adding a provider means adding
   one adapter and one reference doc, never touching the rest.
4. **Secrets stay on the server.** API keys live in the host's environment variables, never in
   the code the browser downloads. The skill checks the build for leaked keys before deploying.
5. **Private data gets a login.** If the app can read your calendar, a stranger with the link
   must not be able to. Every deployed app with personal data gets an auth gate.
6. **Say where the data lives.** Every rebuild ends with one sentence stating where the data is
   stored and who can see it.
7. **Plain words for the person, technical words for the agent.** The person sees "your app",
   "your data", "where it is hosted". The skill's internal description keeps the technical
   terms so agents can find it.
8. **Portable skill.** It follows the open Agent Skills format, so it works in Claude Code and
   in other agents that support the format.

## How providers become a setting

The rebuilt app talks to the outside world only through one small module:

```
platform/
  storage   get, set, list, delete
  tools     run a connected-app action (list events, create event, ...)
  ai        complete a prompt (optional)
```

Each part has adapters:

| Part | v1 | Planned |
|---|---|---|
| hosting | vercel | netlify, cloudflare, github-pages, self-hosted |
| storage | browser (IndexedDB), supabase | sqlite (self-hosted), pocketbase |
| tools | composio | direct OAuth per app |
| ai | none | anthropic, openai-compatible, local model |

The choice is written to one settings file in the generated repo, for example:

```yaml
hosting: vercel
storage: browser
auth: passcode
tools: composio
ai: none
```

The full list of providers and their verdicts is in [providers.md](providers.md).

Changing a line and running the skill again swaps the adapter.

## The flow

1. **Take the app in.** Pasted code, a file, an HTML or zip export, or a published link.
2. **Scan it.** List what only works inside Claude: storage, connected apps, AI calls, libraries
   Claude provides for free.
3. **Ask at most two questions.** Where should data live? Which apps should it connect to?
   Everything else has a default.
4. **Rebuild.** Start from a template, move the app's code over, point every Claude-only call at
   the `platform` module.
5. **Check.** It builds. It installs. Data survives a reload. No key is in the browser bundle.
6. **Deploy** to the chosen host, set the environment variables.
7. **Hand over** a short list of what to click to finish: which dashboard, which button, which
   value to paste.

## What it replaces, and with what

| Inside Claude | In the rebuilt app |
|---|---|
| Claude app storage | `platform/storage` (browser or Supabase in v1) |
| Claude connectors used by the app | `platform/tools` (Composio in v1), called from a server function |
| `window.claude.complete` (AI call paid by the viewer's plan) | Removed by default. Optional `platform/ai` with the owner's key |
| Libraries Claude bundles (React, Tailwind, shadcn/ui, lucide, recharts) | Real dependencies, only the ones the app uses |

## Things I am not sure about yet

- How much of the deploy can run through Claude's Vercel connector versus the Vercel CLI. The
  connector's inline deploy has a 300 file and 4 MiB limit.
- Whether Composio sessions or auth links fit a single-owner app better.
- If a no-login "browser only" mode is worth keeping once a Supabase login exists, or if it just
  confuses people.
