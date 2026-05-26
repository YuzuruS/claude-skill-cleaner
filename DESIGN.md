# claude-skill-cleaner — Design

A read-only audit CLI that ports steipete/agent-scripts' `skill-cleaner` (Codex/OpenClaw only)
to **Claude Code**. It inventories skills and subagents and surfaces duplicates, outdated
plugin versions, unused candidates, and description token cost.

- Status: implemented & verified
- Upstream: `https://github.com/steipete/agent-scripts/blob/main/skills/skill-cleaner/`
- Verified on: a real machine (197 `SKILL.md` discovered under `~/.claude`, 98 active)

## 1. Goal

When skills/plugins pile up, list what to remove or shrink:

- **Token cost** (relative) — which skill descriptions are heavy
- **Duplicates / outdated versions** — same skill across multiple roots or versions
- **Unused candidates** — skills with no invocation trace in recent session logs
- **Description shortening** — overly long descriptions
- **Load roots** — how many skills come from each root

## 2. Differences from the original (Codex → Claude Code)

| Aspect | Codex version | Claude Code version (this tool) |
|--------|---------------|--------------------------------|
| Scan roots | `~/.codex/skills`, `~/.codex/plugins/cache`, `Projects/*/.agents/skills` | `~/.claude/skills`, `~/.claude/plugins/cache`, `~/.claude/plugins/marketplaces`, `~/.claude/.agents/skills`, project `.claude/skills` |
| Active detection | `enabled=false` in `~/.codex/config.toml` | `installPath` in `~/.claude/plugins/installed_plugins.json` |
| Budget model | strict 2% of GPT-5.5 `context_window` | **relative comparison only** (token approximation; no absolute verdict) |
| Usage logs | `~/.codex/sessions`, `history.jsonl`, `$skill` syntax | Skill calls / commands / SKILL.md reads in `~/.claude/projects/**/*.jsonl` |
| Rendered line | `- name: description (file: path)` | `- name: description` |

## 3. Scan targets (roots)

Real structure confirmed on this machine (197 `SKILL.md`):

- **Personal**: `~/.claude/skills/<name>/SKILL.md` (incl. symlinks → `~/.claude/.agents/skills/`)
- **Marketplace catalog**: `~/.claude/plugins/marketplaces/<mp>/skills/...`, `.../plugins/<plugin>/skills/...`, `.../external_plugins/<plugin>/skills/...`
- **Cache (actual load source)**: `~/.claude/plugins/cache/<mp>/<plugin>/<version>/skills/<name>/SKILL.md`, `.../<version>/.claude/skills/...`, `.../<name>/upstream/SKILL.md`
- **Project**: `<project>/.claude/skills/` (via `--root`)
- **Subagents**: `~/.claude/agents/**/*.md` (separate tally, §8)

## 4. "On disk" vs "actually loaded" (most important)

Most of the `SKILL.md` files on disk are duplicates: the same plugin exists in both
`marketplaces/` and `cache/`, plus multiple versions and `upstream/` subcopies.

- **Loaded copy = under an `installPath` in `installed_plugins.json`.**
- e.g. `railway` `1.2.1` is active → `cache/.../railway/1.1.1/` is the **old version (delete candidate)**.
- e.g. `omc-reference` exists in `~/.claude/skills/`, `marketplaces/omc/`, and `cache/omc/.../`.
- The report separates **discovered (all SKILL.md)** from **active (loaded)** and judges cost/duplicates/unused on **active**.

## 5. Token cost (relative comparison)

- `tokenCost(text) = ceil(utf8_bytes / 4)` over the rendered `- name: description` line (same formula as upstream).
- Output: per-skill token approximation, total, and a **heaviest-first ranking, top N**.
- **No absolute "2% budget" / "omitted skills" verdict** — Claude Code's real budgeting formula is not public, so misleading absolutes are avoided.
- `--show-budget` prints an optional reference figure (`context-tokens × percent`); off by default.

## 6. Duplicate detection

- **Name duplicates**: same `baseName` (lowercased) across roots.
- **Body-hash duplicates**: FNV-1a hash of the body matches (near-identical copy).
- **Similarity**: Jaccard over description / body words.
- **Keep priority**: personal `~/.claude/skills/` > active cache (under `installPath`) > `marketplaces/` > old cache version > `upstream/` subcopy.
- Delete candidates are shown only when an active copy exists elsewhere, and the active copy's location is shown first.

## 7. Unused detection (log signals)

- Source: `~/.claude/projects/**/*.jsonl` (mtime within `--months`).
- Signals counted:
  1. **Skill tool call**: `"name":"Skill"` with the `skill` value in `input`.
  2. **Slash/skill command**: `<command-name>` tags.
  3. **SKILL.md reads**: `skills/<name>/SKILL.md`.
  4. **Text mention** (weak signal).
- A skill is "used" only if it has an **explicit invocation** (signal 1 or 2). Signals 3–4 are
  reported as `refs` but never decide unused status — the session's own skill list in
  system-reminders would otherwise pollute them.
- Note: `~/.claude/history.jsonl` does not record Skill calls (it is shell history); the
  `projects` logs are authoritative.

## 8. Subagent tally

- Parses frontmatter (name/description) of `~/.claude/agents/**/*.md`, shows a token approximation
  in a **separate section** (reference only; disable with `--no-agents`).

## 9. Report sections (in order)

1. **Summary** — discovered / active counts, total token approx, log files scanned
2. **Token Cost Ranking** — heaviest first, top N
3. **Description Candidates** — long descriptions + first-sentence suggestion
4. **Outdated Plugin Versions** / **Duplicate Names** / **Duplicate Bodies**
5. **Unused Candidates** — no explicit invocation
6. **Subagents** — reference token tally
7. **Root Summary** — skills per root (and active count)

## 10. CLI options

| Option | Default | Description |
|--------|---------|-------------|
| `--months <n>` | 3 | log scan window (months) |
| `--no-logs` | — | skip unused detection |
| `--json` | — | machine-readable output |
| `--root <path>` | — | extra root to scan (repeatable) |
| `--top <n>` | 20 | ranking length |
| `--include-disabled` | — | include inactive copies in sections |
| `--no-agents` | — | skip subagent tally |
| `--show-budget` | off | print a reference budget |
| `--context-tokens <n>` | 200000 | reference budget base (`--show-budget` only) |
| `--budget-percent <n>` | 2 | reference budget percent (`--show-budget` only) |
| `--max-log-mb <n>` | 2000 | cap total log bytes read |

## 11. Layout

```
claude-skill-cleaner/
  README.md            # usage & examples
  SKILL.md             # Claude Code / lobehub skill definition (frontmatter: name + description)
  scripts/
    skill-cleaner.ts   # the tool; run with node --experimental-strip-types (zero deps)
  DESIGN.md            # this document
  LICENSE              # MIT
```

Run:
```bash
node --experimental-strip-types scripts/skill-cleaner.ts --months 3
node --experimental-strip-types scripts/skill-cleaner.ts --top 30 --no-logs
node --experimental-strip-types scripts/skill-cleaner.ts --root ~/code/myapp --json
```

## 12. Safety

- **Suggestions only; never deletes** (same "suggest first" policy as upstream).
- Delete candidates show the active copy's location first.
- Old versions under `~/.claude/plugins/cache` regenerate on plugin reinstall, so removing them is low-risk; the final call is the user's.
- No destructive operation outside stdout/`--json` (read-only CLI).

## 13. Verification (acceptance)

- Scans this machine (197 SKILL.md) to completion with all sections rendered.
- Known duplicates detected: `railway 1.1.1 vs 1.2.1`, `omc` (marketplaces vs cache), `omc-reference` (3 places), vercel `upstream/` doubles.
- active / discovered counts agree with `installed_plugins.json`.
- `--json` emits valid JSON.

## 14. Publishing to lobehub

- lobehub.com/skills is an Agent Skills Marketplace that lists/distributes `SKILL.md` from public GitHub repos.
- Flow: make this repo public, keep `SKILL.md` (frontmatter `name` + `description`) tidy, then publish via `@lobehub/market-cli` (`lhm login` → `lhm github` → `lhm skill publish`). `lh skill install <owner>/<repo>` also installs directly from GitHub.
- Slug format: `<owner>-<repo>-<skill>`.
