# Providers

Which services the rebuilt app can use, which ones v1 supports, and what that means for the
adapter interface. Checked on 2026-11-29 against each provider's own pricing and docs pages.
Free tiers change month to month (one data provider below is shutting down), so re-check before
building. **(U)** marks something I could not confirm.

Verdicts: **v1** ships first, **v2** next, **later** someday, **skip** not planned.

## Hosting

| Provider | Free tier | Server functions | One-click deploy | Claude connector | Verdict |
|---|---|---|---|---|---|
| Vercel | Hobby: 100 GB transfer, 1M function calls. Non-commercial use **(U)** | Yes | Deploy Button, can add Supabase or Neon and set their keys | Yes (projects, env vars, deploy; tool list varies by connection) | **v1** |
| Cloudflare Workers | 100k requests a day, static files free and unlimited, D1 5 GB | Yes (10 ms CPU per call) | Deploy Button creates D1, KV, R2 on its own | Yes (D1, KV, R2 create and query) | **v2**: best free tier, never pauses |
| Netlify | 300 credits a month (about 15 GB or 20 deploys), pauses at the cap | Yes | Deploy Button | Yes (create, deploy, manage) | **v2** |
| GitHub Pages | 1 GB site | **No** | No | No | **later**, static-only apps |
| Render | Free web service that sleeps, free Postgres | Long-running server | **(U)** | Yes (create site, deploy, env vars) | **later** |
| Coolify | Open source, you pay for the server | Long-running server | No | Not checked | **later**, the "own it fully" path |
| Railway | $5 trial for 30 days, then $1 a month | Server | **(U)** | Yes | **skip**: trial ends |
| Fly.io | Card needed for real use | Server | No | No | **skip** |

## Data

| Provider | Free tier | From the browser? | Realtime / offline | Claude connector | Leave anytime? | Verdict |
|---|---|---|---|---|---|---|
| Browser (IndexedDB) | Browser quota | Yes | Offline, one device | n/a | Data stays on the device | **v1** |
| Supabase | 500 MB, 2 projects, **pauses after 1 week idle** | Yes (public key + row rules) | Realtime | Yes (create project, SQL, publishable keys) | Postgres dump, self-hostable | **v1** |
| Turso | 100 databases, 5 GB | Partly, server by default | Embedded replicas, browser sync | No | libSQL is open source | **v2** |
| Neon | 1 GB per project, sleeps after 5 min | No, server | No | Yes | Postgres dump | **v2**, through Vercel |
| Cloudflare D1 | 5 GB | No, server | No | Yes | SQLite export | **v2**, with Cloudflare hosting |
| PocketBase | Self-host only, pre-1.0 | Yes, to your server | Realtime | No | Full (SQLite) | **later**, with Coolify |
| Appwrite | 2 projects, pauses after 7 days idle | Yes | Realtime | Not checked | Self-hostable | **later** |
| Firebase | 1 GiB, no server functions on the free plan | Yes | Realtime, offline cache | No | Export only | **later**: hard to leave |
| Convex | 1M calls, 0.5 GB | Yes | Realtime | No | Own query model | **later**: hard to leave |
| InstantDB | Cloud signups closed, apps shut down 2027-08-31 | | | | | **skip** |

## Login (auth)

A deployed app with personal data needs a login. Most Claude apps have one owner, so the
smallest working login is a passcode.

| Provider | Free tier | Needs | Verdict |
|---|---|---|---|
| Owner passcode | n/a | A hash in a server env var | **v1** default for one-owner apps |
| Supabase Auth | 50k monthly users | Supabase | **v1**, when data is in Supabase |
| Better Auth | Open source (MIT) | Server and a database | **v2**, with Turso, Neon or D1 |
| Clerk | 50k users, branding stays | 2 keys | **v2** |
| Firebase Auth | 50k monthly users | Firebase | **later** |
| Auth.js | Open source, now maintained by the Better Auth team | Server | **skip**, use Better Auth |

## Connections to other apps (tools)

| Provider | Free tier | Google login without your own Google Cloud app | Self-host | Data kept | Verdict |
|---|---|---|---|---|---|
| Composio | 10k tool calls a month | Yes, Composio's own Google app (Calendar specifically **(U)**) | No | **Free plan keeps tool call inputs and outputs for 1 year** | **v1**, with a clear warning |
| Direct Google OAuth | Free | No: about 10 clicks in Google Cloud | n/a | Yours only | **v2**, the "no middleman" path |
| Nango | 10 connections | No, own Google app for production | Source-available, limited free self-host | Not stated | **v2**, for self-hosting |
| Arcade | 2,000 calls a month | Yes, but their docs say use your own in production | Enterprise | Not stated | **v2** alternative |
| Pipedream Connect | Development only, production $99 a month | Yes | No | Not stated | **later** |
| Zapier MCP | About 50 calls a month **(U)** | Yes, in the person's Zapier account | No | Not checked | **later**, for power users |
| Paragon, Merge | Paid, B2B | | | | **skip** |

Direct Google OAuth notes:
- In "testing" mode, Google expires the login after 7 days. Weekly reconnects are not
  acceptable.
- Google's new **Personal mode** limits an app to its creator's own account, needs no Google
  review, and shows no warning screen. It cannot be shared later. How long its logins last is
  **(U)**. If it holds up, this is the cleanest no-middleman option for a one-owner app.

## AI inside the app

Only when the original Claude app used `window.claude.complete`. Off otherwise.

| Provider | Key on server? | Cost | Free option | Offline | Verdict |
|---|---|---|---|---|---|
| OpenRouter | Yes | Per token, many models | `:free` models, 50 requests a day | No | **v1** default when AI is needed |
| Anthropic API | Yes | Per token | No | No | **v1** option, closest to the original |
| Any OpenAI-compatible URL | Depends | Varies | Varies | Varies | The adapter shape itself |
| Ollama / LM Studio | No | Your own hardware | Yes | Yes | **v2** local option, same machine only |
| Vercel AI Gateway | Yes | List price | $5 every 30 days on some models | No | **v2** on Vercel |
| WebLLM / Transformers.js | No | Big one-time download | Yes | Yes | **later**, needs WebGPU |
| Chrome Prompt API | No | Free | Yes | Yes | **later**, Chrome desktop only, large hardware needs |

## What this means for the interface

1. **The server function is a plain web `fetch(Request) -> Response` handler.** The same file then
   runs on Vercel, Netlify, Cloudflare Workers and Node hosts with a thin wrapper each. It must
   stay inside Cloudflare's 10 ms CPU limit on the free plan.
2. **Hosting adapters declare `hasFunctions`.** Without functions (GitHub Pages) there is no
   Composio, no AI and no server-checked passcode. The skill refuses that mix and says why.
3. **Data adapters declare `mode: browser | server`.** Supabase and IndexedDB work from the
   browser. D1, Neon and Turso go through the server function.
4. **Every data adapter has `export()` to JSON.** That is how "you can leave anytime" stays true.
5. **Every provider lists the env vars it needs and which ones the host can create on its own**
   (Vercel `stores`, Cloudflare bindings). The skill asks the person only for what is left.
6. **Tools adapter:** `connect(app)`, `call(app, action, args)`, `status(app)`. Action names are
   neutral (`calendar.list_events`) and mapped per provider. "Needs reconnect" is its own result,
   never a generic error.
7. **AI adapter:** one OpenAI-style `complete({ messages, model })`, configured by base URL,
   model and key name. Covers OpenRouter, local models and most others.
8. **Warn about free plans that pause** (Supabase and Appwrite after a week idle, Netlify at the
   cap) in the finish-setup list.

## Best starting combos for a non-technical person

| Rank | Combo | Accounts | Secrets pasted |
|---|---|---|---|
| 1 | Vercel + browser storage + passcode | GitHub, Vercel | The passcode you pick |
| 2 | Vercel + Supabase (added from Vercel) + Supabase Auth | GitHub, Vercel | 0 for the database. Pauses after a week idle |
| 3 | Cloudflare + D1 (created by the button) + passcode | GitHub, Cloudflare | The passcode. Never pauses |

Add Composio (1 key) when the app connects to other apps, and an AI key only when it uses AI.

## The settings file, updated

```yaml
hosting: vercel      # cloudflare, netlify (v2)
storage: browser     # supabase (v1); turso, neon, d1 (v2)
auth: passcode       # supabase (v1); better-auth, clerk (v2)
tools: composio      # google-direct, nango, arcade (v2)
ai: none             # openrouter, anthropic (v1); local (v2)
```
