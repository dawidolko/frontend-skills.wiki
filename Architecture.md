# Architecture

The binding design document is [`docs/architecture.md`](https://github.com/dawidolko/frontend-skills/blob/main/docs/architecture.md). This page is a short map.

## Folder structure

```text
frontend-skills/
├── cli/
│   ├── index.mjs              # the bin: argument parsing and dispatch
│   ├── commands/              # audit, doctor, explain, init, learn, list, tokens, uninstall, update
│   └── lib/                   # catalog, detect, profile, install plan, blocks, report, tokens, ...
├── adapters/                  # one file per agent (17) + index.mjs and shared.mjs
├── engine/
│   ├── index.mjs              # audit runner
│   ├── files.mjs, helpers.mjs
│   ├── parse/markup.mjs       # elements of HTML, JSX, Vue, Svelte, Astro, Angular templates
│   ├── parse/css.mjs          # rule blocks of CSS, SCSS, Less
│   └── browser.mjs            # --url: Lighthouse and axe-core, fetched on demand
├── rules/<area>/<name>/       # rule.md, check.mjs (static rules), fixtures/bad.* and good.*
├── skills/<area>/fe-<name>/   # SKILL.md, references/, optional scripts/
├── fixtures/projects/         # monorepo, plain html site, react-vite, scss-helpers
├── test/                      # node:test suites
├── tools/                     # validate, check-headers, check-links, calibrate-tokens
└── docs/                      # architecture, authoring, agents, tokens, skills-plan
```

## Main ideas

- **Dictionary**: a rule (`rules/<area>/<name>/rule.md`) has an id equal to its folder path, a one-sentence title, a severity (`critical`, `serious`, `moderate`, `minor`, the axe-core scale), a check type (`static`, `browser`, `manual`), file kinds it applies to, sources and the skill that owns it. A skill (`SKILL.md`) follows the Agent Skills format with extra `metadata` keys such as `requires`, `globs` and `rules`.
- **Adapters**: a skill is written once; each adapter decides where files go and how they look for one agent. The installer picks the fewest skills folders that every selected agent reads.
- **Audit engine**: parses markup and CSS, runs each static rule's `check.mjs` against a context (`ctx.elements()`, `ctx.css()`, `ctx.report()`), and writes `frontend-report.md` or JSON. Checks report only what the source proves.
- **Budgets**: `npm run check` enforces at most 400 characters per skill description, 1,800 tokens per `SKILL.md` and 250 tokens for the instruction block.

## Flow of `init`

```mermaid
flowchart LR
  A[Project files] --> B[cli/lib/detect.mjs: stack + helpers]
  B --> C[.frontend-skills/profile.json]
  C --> D[Install plan: skills that fit + agents found]
  D --> E[adapters/*.mjs: files per agent]
  E --> F[.claude/skills, .agents/skills, rule files, marked block in AGENTS.md / CLAUDE.md / GEMINI.md]
  C --> G[engine: static audit]
  G --> H[frontend-report.md or audit --json]
```
