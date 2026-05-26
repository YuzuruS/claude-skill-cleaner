---
name: skill-cleaner
identifier: claude-skill-cleaner
description: Audit Claude Code skills and subagents — token cost, duplicates, outdated plugin versions, unused skills, and overly long descriptions. Use when trimming skill prompt budget, finding duplicate or unused skills, auditing plugin versions, or deciding which skills or plugins to remove.
---

# Skill Cleaner (Claude Code)

Read-only audit of the skills and subagents loaded into Claude Code. Surfaces what is
costing prompt budget, what is duplicated or outdated, and what is never invoked — so you
can decide what to trim. **Suggests only; never deletes.**

## Workflow

1. Run the analyzer (no dependencies; needs Node 22.6+ for `--experimental-strip-types`):

```bash
node --experimental-strip-types scripts/skill-cleaner.ts --months 3
```

Useful variants:

```bash
node --experimental-strip-types scripts/skill-cleaner.ts --no-logs            # fast: skip usage scan
node --experimental-strip-types scripts/skill-cleaner.ts --top 40             # longer ranking
node --experimental-strip-types scripts/skill-cleaner.ts --root ~/code/myapp  # also scan a project's .claude/skills
node --experimental-strip-types scripts/skill-cleaner.ts --json               # machine-readable
```

2. Read the report top to bottom:
   - **Summary** — discovered vs active (loaded) counts and approximate token totals.
   - **Token Cost Ranking** — heaviest active skills by approximate tokens.
   - **Description Candidates** — long descriptions, each with a "keep first sentence" suggestion.
   - **Outdated Plugin Versions** — older cached plugin versions when an active one exists.
   - **Duplicate Names / Bodies** — the same skill reachable from multiple roots.
   - **Unused Candidates** — no explicit invocation (Skill tool / slash command) in the window. `[refs N]` are weak mentions; high refs may mean it still auto-triggers.
   - **Subagents** — token tally for `~/.claude/agents` (reference).
   - **Root Summary** — where skills come from and how many are active.

3. Before deleting anything:
   - Prefer removing **outdated cache versions** and `marketplaces/` duplicates — the active copy stays loaded.
   - For unused candidates, check `[refs N]`: low refs = safe to remove; high refs = may auto-trigger, keep.
   - Personal skills in `~/.claude/skills` are hand-placed — confirm before removing.

## How it works

- **Active vs discovered** — many `SKILL.md` files on disk are duplicates (marketplace catalog + cache, multiple versions, `upstream/` copies). The loaded copy is the one under an `installPath` in `~/.claude/plugins/installed_plugins.json`; everything else is treated as inactive.
- **Token cost is relative** — `ceil(utf8_bytes / 4)` of the rendered `- name: description` line. Claude Code's real budgeting formula is not public, so this is for *relative comparison*, not an absolute verdict. `--show-budget` prints an optional reference figure.
- **Usage** — scans `~/.claude/projects/**/*.jsonl` for Skill tool calls (`"name":"Skill"`) and `<command-name>` slash commands. Weak mentions (`skills/X/SKILL.md` reads, "use X") are reported as `refs` but never decide unused status, because the session's own skill list pollutes them.

## Options

| Option | Default | Description |
| --- | --- | --- |
| `--months <n>` | 3 | log scan window (months) |
| `--no-logs` | — | skip unused detection (faster) |
| `--json` | — | machine-readable output |
| `--root <path>` | — | extra root to scan (repeatable) |
| `--top <n>` | 20 | ranking length |
| `--include-disabled` | — | include inactive copies in sections |
| `--no-agents` | — | skip subagent tally |
| `--show-budget` | off | print a reference budget (approx, not authoritative) |
| `--max-log-mb <n>` | 2000 | cap total log bytes read |

## Safety

Read-only. Output is suggestions; you decide what to delete. Cache copies regenerate on plugin reinstall.

---

Port of [steipete/agent-scripts](https://github.com/steipete/agent-scripts) `skill-cleaner` (Codex/OpenClaw) to Claude Code.
