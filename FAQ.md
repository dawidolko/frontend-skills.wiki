# FAQ

**Which Node.js version do I need?**
Node 20 or newer to run the command (`engines` in `package.json`). The README asks for Node 22 or newer to develop on the repository, and CI tests Node 22, 24 and 26.

**Does it send my code anywhere?**
No telemetry. The only network use is `npx` fetching the command and `audit --url`, which asks before it downloads Lighthouse and axe-core into a cache outside your project.

**`audit --url` says Chrome was not found.**
Lighthouse needs Google Chrome. Install it or set `CHROME_PATH` to its binary.

**Why does my CI job fail after `audit`?**
`audit` exits with `1` when anything is at or above `--fail-on` (default `serious`). Lower the threshold with `--fail-on`, fix the findings, or silence a specific one.

**How do I silence a finding?**
Write `fs-ignore <rule id>` in a comment on the line or the line above, or list the id under `audit.ignore` in `.frontend-skills/profile.json` (paths under `audit.exclude`).

**Will it overwrite my AGENTS.md or CLAUDE.md?**
No. It writes one block between `<!-- frontend-skills:start -->` and `<!-- frontend-skills:end -->`. `update` skips files you changed and `uninstall` keeps files you edited.

**An agent lists a skill twice.**
Some agents read several skills folders (Cursor reads `.agents/skills/` and `.claude/skills/`, for example). Use fewer `--agents` or `--format rules`; `doctor` reports duplicates.

**A helper such as my px-to-rem function was not detected.**
Edit `profile.helpers` in `.frontend-skills/profile.json` and set `"source": "person"`; your entry survives later runs.

**Does a clean audit mean the site meets WCAG?**
No. Static checks cover only what the source proves. Contrast, focus order and similar issues need `audit --url`, and some checks need a person; the report lists them.

**The README links `tools/record.mjs`, but it is not in the repository.**
The recording tool and the website source are kept outside the public repository (see `.gitignore`). The recordings themselves are linked from skills.dawidolko.pl.
