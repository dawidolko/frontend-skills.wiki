# Frontend Skills

![Frontend Skills: a picture of the project above a band with its logo, its name and skills.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/frontend-skills/images/banner.jpg)

Frontend Skills is an open-source dictionary of **skills** (instructions a coding agent loads when it needs them) and **rules** (one sentence each, with a stable id, a severity and a public source) for HTML, CSS, JavaScript and the frameworks built on them, plus a command that fits the dictionary to one project.

The command reads the project's stack, installs only the skills that apply in the format each coding agent reads, and audits the source against the rules. It works towards WCAG 2.2 AA, good Lighthouse results and layouts that hold from 320 px up, and says plainly which problems automated checks cannot find.

Website: [skills.dawidolko.pl](https://skills.dawidolko.pl) (rule dictionary, skills, guide). README in [English](https://github.com/dawidolko/frontend-skills/blob/main/README.md) and [Polish](https://github.com/dawidolko/frontend-skills/blob/main/README.pl.md).

## Features

- One command, run straight from GitHub: `npx github:dawidolko/frontend-skills init`
- Stack detection (frameworks and versions, TypeScript, styling, test, build and lint tools, workspaces, plain HTML sites) written to `.frontend-skills/profile.json`
- Detection of project helpers (a px-to-rem function, an icon font or sprite, design tokens) so fixes use the project's own tools
- Adapters for 17 coding agents, including Claude Code, OpenAI Codex, Cursor, GitHub Copilot and Gemini CLI, with glob-scoped rule files where an agent supports them
- 275 rules in 23 areas (195 checked in the source, 19 in a browser, 61 reviewed by a person or the agent) and 50 skills in 7 areas
- Static audit of HTML, JSX/TSX, Vue, Svelte, Astro and Angular templates, CSS, SCSS and Less, with a Markdown report, compact JSON and exit codes by severity
- `audit --url` runs Lighthouse and axe-core on a running page, fetched only after you agree
- Safe install: one marked block in shared files, every written file recorded with its hash, `uninstall` removes only what still matches

![Terminal: frontend-skills audit reads 3 files with 131 rules and reports a11y/img-alt and a11y/input-label as critical, a11y/focus-visible and a11y/no-click-on-static as serious, js/asset-import as moderate, each with its first file and line.](https://skills.dawidolko.pl/media/audit.svg)

## Tech stack

- Node.js 20 or newer, ES modules, standard library only (no runtime dependencies)
- Dev tools: Biome 2.6.6 and `gpt-tokenizer` 4.1.2 (token calibration)
- Tests: `node:test`
- On demand, into a cache outside the project: Lighthouse 13.6.0 and axe-core 4.14.0

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

Licence: [MIT](https://github.com/dawidolko/frontend-skills/blob/main/LICENSE).
