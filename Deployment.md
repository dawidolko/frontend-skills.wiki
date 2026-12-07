# Deployment

## Distribution

There is no build step and no package to publish. People run the command straight from the GitHub repository with `npx github:dawidolko/frontend-skills <command>`. The `files` field of `package.json` limits the package to `cli`, `engine`, `adapters`, `rules` and `skills`.

## Continuous integration

[`.github/workflows/ci.yml`](https://github.com/dawidolko/frontend-skills/blob/main/.github/workflows/ci.yml), "CI":

| Trigger | What it does |
| --- | --- |
| push to `main` or `develop`, any pull request | `npm ci --no-audit --no-fund` and `npm run check` on Ubuntu, macOS and Windows with Node 22, 24 and 26 (9 jobs, 15-minute timeout) |

It builds and publishes nothing.

## Website

[skills.dawidolko.pl](https://skills.dawidolko.pl) is generated from the rules, skills and adapters of this repository, but the site's source is not part of the public repository (`site/` is listed in `.gitignore`).

## Environment variables

Read only by `audit --url`:

| Name | Purpose |
| --- | --- |
| `FRONTEND_SKILLS_CACHE` | Folder for the on-demand Lighthouse and axe-core install |
| `XDG_CACHE_HOME` | Base of the default cache on macOS and Linux (`~/.cache/frontend-skills/browser-tools` otherwise) |
| `LOCALAPPDATA` | Base of the default cache on Windows |
| `CHROME_PATH` | Chrome binary for Lighthouse, when Chrome is not found automatically |

No secrets are used.
