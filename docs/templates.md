# Templates

The skill never builds an app from nothing. It starts from a template and adds the app's own
code. Templates live in this repo, and anyone can add one through a pull request.

## Why templates

- A Claude app is small. The plumbing around it (installable app shell, storage, server
  function, login, deploy config) is the same for many apps and is the part that breaks.
- A tested template keeps that plumbing out of the generated code. The skill only writes the
  app's own files into `src/app/` and fills in the settings file.
- Different kinds of apps need different plumbing. A habit tracker needs offline storage and no
  server. A calendar assistant needs a login and a Composio function. One generic template would
  carry everything for everyone, so there are several focused ones.

## Layout

```
templates/
  base/                    # the smallest app: shell, platform module, browser storage
  calendar-assistant/      # login + Composio Google Calendar
  tracker/                 # offline first, optional Supabase sync
  ...
```

Each template folder has:

```
template.yaml   # what it is for and what it supports
README.md       # what the person gets, in plain words
src/app/        # an example app, replaced by the skill
src/platform/   # the adapters it ships with
...             # the rest of a working Vite app
```

## template.yaml

```yaml
name: calendar-assistant
title: Calendar assistant
summary: Reads your schedule and adds events for you.
use_when: The Claude app shows or changes calendar events.
maintainers: [github-handle]
status: stable            # experimental | stable | deprecated
providers:
  hosting: [vercel]       # tested hosts
  storage: [browser, supabase]
  auth: [supabase, passcode]
  tools: [composio]
  ai: [none]
toolkits: [googlecalendar]
```

The skill reads every `template.yaml`, picks the best match for the scanned app, and tells the
person which template it picked and why. If nothing fits, it uses `base`.

## Adding a template (pull request)

A template is accepted when:

1. `template.yaml` is complete and the `providers` list only names providers the template was
   tested with.
2. It builds with no warnings and installs as an app (manifest, icons, service worker).
3. Storage keeps data after a reload, with each storage provider it lists.
4. No secret ends up in the browser bundle (checked in CI by grepping the build output).
5. It has an example app in `src/app/` and a README a non-technical person can follow.
6. It follows the same `platform` module shape as `base`, so the skill can drop any app into it.

Maintainers review new templates. Community templates start as `experimental` and become
`stable` once a maintainer has run them end to end.

## Open questions

- Templates could also live in their own repos and be listed here by link, like a registry.
  Starting with one repo is simpler; move to a registry if the folder gets large.
- How to keep templates up to date with dependency updates (Renovate or Dependabot on the
  templates folder is the likely answer).
