

# claude-skill-cleaner

Read-only audit CLI for **Claude Code** skills and subagents. It shows what is eating your
skill prompt budget, what is duplicated or outdated, and what you have never actually
invoked — so you can trim with confidence. It **only suggests; it never deletes.**

A Claude Code port of [steipete/agent-scripts](https://github.com/steipete/agent-scripts)'
`skill-cleaner`, which targets Codex/OpenClaw.

## Why

Plugins and skills pile up. On a real machine this tool found **197 `SKILL.md` files on
disk but only 98 actually loaded** — the rest were marketplace catalog copies, old cached
plugin versions, and `upstream/` duplicates. Subagents in `~/.claude/agents` cost *more*
tokens (≈9k) than the loaded skills themselves (≈6k).

## Install

No dependencies. Requires Node 22.6+ (for `--experimental-strip-types`).

```bash
git clone https://github.com/YuzuruS/claude-skill-cleaner.git
cd claude-skill-cleaner
node --experimental-strip-types scripts/skill-cleaner.ts --months 3
```

## Example output

```
# Claude Skill Cleaner Report
skills: 197 discovered, 98 active (loaded)
subagents: 51
active_skill_tokens (approx): 6,142  [rule: ceil(utf8_bytes/4) of "- name: description"]
subagent_tokens (approx): 9,050

## Token Cost Ranking (top 20, active skills)
- ~ 249 tok  modern-web-guidance  (desc 967 chars, personal-link)
- ~ 206 tok  firecrawl:firecrawl-instruct  (desc 789 chars, plugin-cache)
...

## Description Candidates (long descriptions)
- modern-web-guidance  (967 chars, ~249 tok)
  current: Search tool for modern web development best practices. MANDATORY: ...
  shorten → keep 1st sentence: Search tool for modern web development best practices.

## Outdated Plugin Versions (active version exists elsewhere)
- claude-plugins-official/railway/use-railway
  keep:   v1.2.1  .../railway/1.2.1/skills/use-railway/SKILL.md
  delete: v1.1.1  .../railway/1.1.1/skills/use-railway/SKILL.md

## Unused Candidates (no explicit invocation in last 3 months)
- agent-skills:idea-refine  (plugin-cache)  [refs 6]  ...
```

## Sections

| Section | What it tells you |
| --- | --- |
| Token Cost Ranking | heaviest active skills by approximate tokens |
| Description Candidates | long descriptions + a "keep first sentence" suggestion |
| Outdated Plugin Versions | old cached versions safe to delete (active copy stays) |
| Duplicate Names / Bodies | same skill reachable from multiple roots |
| Unused Candidates | no explicit Skill-tool call or slash command; `[refs N]` = weak mentions |
| Subagents | token tally for `~/.claude/agents` |
| Root Summary | where skills come from and how many are active |

## Options

| Option | Default | Description |
| --- | --- | --- |
| `--months <n>` | 3 | log scan window (months) |
| `--no-logs` | — | skip unused detection (faster) |
| `--json` | — | machine-readable output |
| `--root <path>` | — | extra root to scan (repeatable, e.g. a project) |
| `--top <n>` | 20 | ranking length |
| `--include-disabled` | — | include inactive copies in sections |
| `--no-agents` | — | skip subagent tally |
| `--show-budget` | off | print a reference budget (approx, not authoritative) |
| `--context-tokens <n>` | 200000 | reference budget base (`--show-budget` only) |
| `--budget-percent <n>` | 2 | reference budget percent (`--show-budget` only) |
| `--max-log-mb <n>` | 2000 | cap total log bytes read |

## How it works

- **Active vs discovered** — the loaded copy of a skill is the one under an `installPath`
  in `~/.claude/plugins/installed_plugins.json`. Marketplace catalog entries, older cached
  versions, and `upstream/` copies are treated as inactive (and shown as delete candidates).
- **Token cost is relative** — `ceil(utf8_bytes / 4)` of the rendered `- name: description`
  line. Claude Code's real budgeting formula is not public, so the numbers are for relative
  comparison, not an absolute budget verdict.
- **Usage signals** — `~/.claude/projects/**/*.jsonl` is scanned for Skill tool calls and
  `<command-name>` slash commands. Weak mentions are reported as `refs` but never decide
  unused status (the session's own skill list would otherwise pollute the result).

## Safety

Read-only. Every "delete" line is a suggestion — you decide. Cache copies regenerate on
plugin reinstall, so removing an outdated version is low-risk.

## License

MIT — see [LICENSE](LICENSE).
