# Getting Started

## Use it in your project

Requires Node.js 20 or newer (`engines` in `package.json`). In the root of a front-end project:

```sh
npx github:dawidolko/frontend-skills init            # detect, plan, install, first audit
npx github:dawidolko/frontend-skills init --dry-run  # show the plan, write nothing
npx github:dawidolko/frontend-skills audit           # write frontend-report.md
npx github:dawidolko/frontend-skills uninstall       # remove what it wrote
```

## Commands

Every command takes `--cwd <dir>` and `--help`.

| Command | What it does |
| --- | --- |
| `init` | Detect the stack and agents, write the profile, install, run the first audit. `--agents a,b`, `--format skills\|rules\|both`, `--dry-run`, `--yes` |
| `audit [path]` | Check the source, write `frontend-report.md`. `--changed`, `--base`, `--json`, `--fail-on <level>`, `--url <address>` |
| `explain <rule id>` | Print one rule: why, fix, examples, sources, owning skill |
| `list` | Skills that fit the project with token cost; `--all`, `--rules` |
| `learn` | Re-detect the stack, or record a lesson with `--lesson "..."` |
| `doctor` | Per agent: missing, stale or duplicate files (exit 1 if any) |
| `update` | Re-install the recorded selection; files you changed are kept |
| `uninstall` | Remove exactly what the install record lists |
| `tokens` | Estimated token cost of what is installed |

`audit` exit codes: `0` nothing at or above `--fail-on` (default `serious`), `1` something is, `2` usage error, `3` a requested tool is not available.

## Develop on the repository

The README asks for Node.js 22 or newer for development.

```sh
git clone https://github.com/dawidolko/frontend-skills.git
cd frontend-skills
npm ci
node cli/index.mjs --help
```

Scripts from [`package.json`](https://github.com/dawidolko/frontend-skills/blob/main/package.json):

```sh
npm run check          # Biome, validator, headers, links, token budget, all tests (what CI runs)
npm test               # node --test on test/*.test.mjs
npm run lint           # biome check .
npm run format         # biome format --write .
npm run validate       # skill and rule validator
npm run headers        # file header check
npm run links          # link check, offline
npm run links:online   # link check, with network
npm run tokens         # token estimator calibration
```

To add a rule or a skill, follow [`docs/authoring.md`](https://github.com/dawidolko/frontend-skills/blob/main/docs/authoring.md).
