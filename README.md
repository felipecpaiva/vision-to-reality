# Vision to Reality

Turn an app you made with Claude into a web app you own.

You describe an app to Claude and it builds a small working version in the chat (Claude calls
these "artifacts"). That version lives inside Claude. It stores its data in Claude, it talks to
your calendar through Claude, and every time it thinks it uses someone's Claude plan.

Vision to Reality is an agent skill that takes that app and rebuilds it as a real web app:

- your own code, in your own repo
- your own data, in your browser or in your own database
- your own connections to other apps (Google Calendar and so on), through Composio
- installable on your phone or desktop like a normal app
- deployed to a host you pick, with a list of exactly what to click to finish setup

After that, the app runs without a Claude subscription and without spending tokens.

## Status

Research and design only. No code yet. Last updated 2026-11-29.

Overview page: https://claude.ai/artifact/CMEfDeoi36NBgiAa3ncNHX

- [docs/vision.md](docs/vision.md): the goal, the rules, and how providers become a setting
- [docs/research.md](docs/research.md): every source I read, what is good and bad in each, and
  what I am taking from it
- [docs/connectors.md](docs/connectors.md): how the app gets from Claude to your GitHub and a live
  URL, from Claude Code or from claude.ai chat, with the fewest clicks
- [docs/providers.md](docs/providers.md): hosting, data, login, app connections and AI providers,
  which ones v1 supports, and what that means for the design
- [docs/mcps.md](docs/mcps.md): which MCP servers (connectors) help at each step, the gaps, and the
  safety rules they set
- [docs/testing.md](docs/testing.md): how v1 is proven end to end with a real app at
  `book.paiva.gg`, every success criterion, and the goal for agents working on this repo
- [docs/templates.md](docs/templates.md): the template catalog, and how to add one by pull request

## What v1 will do

Input: an app made in Claude (pasted code, a downloaded file, an HTML or zip export, or a
published link).

Output: a Vite web app that works offline and can be installed, with:

| Part | v1 default | Later, as a setting |
|---|---|---|
| Where it is hosted | Vercel | Netlify, Cloudflare Pages, GitHub Pages, your own server |
| Where data lives | Your browser (IndexedDB) or Supabase | SQLite, PocketBase, others |
| Connections to other apps | Composio | Direct OAuth with each app |
| AI inside the app | None | Your own API key (Anthropic or another provider), or a local model |

The skill uses tokens once, while it rebuilds the app. The app it gives you uses none, unless
you turn on an AI feature and bring your own key.

## What v1 will not do

- Start from a plain idea. Build the first version in Claude, then bring it here.
- Apps for many users. v1 is one owner per app.
- Move data out of Claude for you. Claude has no export for stored app data that I could find,
  so the skill tells you how to copy it first.

## Open questions

- The Vercel and Supabase connectors in Claude can create and deploy things according to their
  docs. I have not tested how far they go yet (for example, reading Supabase API keys).
- Composio's free plan stores the inputs and outputs of tool calls. For calendar data that
  matters, and I want to check if there is a way around it before v1.

## License

MIT
