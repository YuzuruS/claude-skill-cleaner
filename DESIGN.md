# claude-skill-cleaner 設計ドキュメント

steipete/agent-scripts の `skill-cleaner`（Codex/OpenClaw 専用）を **Claude Code 向けに移植**した監査 CLI。
スキルとサブエージェントを棚卸しし、重複・旧バージョン・未使用候補・説明文のトークンコストを可視化する。

- ステータス: 設計（実装前）
- 移植元: `https://github.com/steipete/agent-scripts/blob/main/skills/skill-cleaner/`
- 検証環境: 本マシン（`~/.claude` 配下に SKILL.md 計 194 個を確認）

---

## 1. 目的

Claude Code 環境にインストール済みのスキル群が肥大化したとき、以下を一覧化して「どれを消す／縮めると軽くなるか」を判断できるようにする。

- **トークンコスト**（相対比較）— どのスキルの説明文が重いか
- **重複・旧バージョン** — 同名スキルが複数ルート／複数バージョンに存在
- **未使用候補** — 最近のセッションログに使用痕跡がないスキル
- **説明文の短縮候補** — 長い description
- **ロード元の一覧** — どのルートから何個ロードされているか

## 2. 元ツールとの違い（Codex → Claude Code）

| 項目 | Codex 版 | Claude Code 版（本ツール） |
|------|---------|------------------------|
| 探索ルート | `~/.codex/skills`, `~/.codex/plugins/cache`, `Projects/*/.agents/skills` | `~/.claude/skills`, `~/.claude/plugins/cache`, `~/.claude/plugins/marketplaces`, `~/.claude/.agents/skills`, プロジェクト `.claude/skills` |
| 有効性判定 | `~/.codex/config.toml` の `enabled=false` | `~/.claude/plugins/installed_plugins.json` の `installPath`（実ロード版）|
| 予算モデル | GPT-5.5 `context_window` で 2% 予算を厳密再現 | **相対比較のみ**（トークン概算でランキング。絶対予算判定は出さない）|
| 使用ログ | `~/.codex/sessions`, `history.jsonl`, `$skill` 記法 | `~/.claude/projects/**/*.jsonl` の Skill 呼び出し／コマンド／SKILL.md 読み込み |
| レンダリング行 | `- name: description (file: path)` | 同形式を踏襲（相対比較用） |

## 3. スキャン対象（探索ルート）

本マシンで確認した実構造（SKILL.md 計 194）。

- **個人スキル**: `~/.claude/skills/<name>/SKILL.md`（シンボリックリンク → `~/.claude/.agents/skills/` を含む）
- **マーケットプレイス定義**: `~/.claude/plugins/marketplaces/<mp>/skills/...`、`.../plugins/<plugin>/skills/...`、`.../external_plugins/<plugin>/skills/...`
- **キャッシュ（実ロード元）**: `~/.claude/plugins/cache/<mp>/<plugin>/<version>/skills/<name>/SKILL.md`、`.../<version>/.claude/skills/...`、`.../<name>/upstream/SKILL.md`
- **プロジェクト**: `<project>/.claude/skills/`（`--root` で追加）
- **サブエージェント**: `~/.claude/agents/**/*.md`（別集計、§8）

## 4.「ディスク上」vs「実ロード」の区別（最重要）

194 個の SKILL.md の大半は重複。同一プラグインが `marketplaces/` と `cache/` の両方に存在し、さらに複数バージョン・`upstream/` サブコピーがある。

- **実ロード元 = `installed_plugins.json` の各プラグインの `installPath` 配下**。
- 例: `railway` は `1.2.1` が有効 → `cache/.../railway/1.1.1/` は**旧版（削除候補）**。
- 例: `omc-reference` は `~/.claude/skills/`・`marketplaces/omc/`・`cache/omc/.../` の 3 箇所に存在。
- レポートは **discovered（全 SKILL.md）** と **active（実ロード）** を分けて表示し、予算・重複・未使用は **active 基準**で判定する。

## 5. トークンコスト（相対比較方針）

- `tokenCost(text) = ceil(utf8_bytes / 4)` で各スキルのレンダリング行 `- name: description` を概算（元ツールと同じ式）。
- 出力: 各スキルのトークン概算・合計・**重い順ランキング Top N**。
- **絶対的な「2% 予算」「omitted skills」判定は出さない**（Claude Code の実予算式は非公開のため、誤解を招く絶対値を避ける）。
- `--show-budget` 指定時のみ、参考値として `context-tokens × percent` の概算を補助表示（既定 off）。

## 6. 重複検出

- **name 重複**: `baseName`（小文字）が複数ルートに存在
- **body hash 重複**: 本文の FNV-1a ハッシュが一致（ほぼ同一コピー）
- **類似度**: description / body の Jaccard 類似度でコピー度を判定
- **keep 優先順位**（Claude Code 版）:
  1. 個人スキル `~/.claude/skills/`
  2. active な cache（`installPath` 配下）
  3. `marketplaces/`
  4. 旧バージョンの cache
  5. `upstream/` サブコピー
- 削除候補は「active 版が別に存在する旧バージョン／重複」を優先提示。**active 版の所在を明示してから**提示する。

## 7. 未使用検出（ログシグナル）

- ソース: `~/.claude/projects/**/*.jsonl`（mtime が `--months` 以内）
- 使用とみなすシグナル（いずれか > 0）:
  1. **Skill ツール呼び出し**: tool_use の `"name":"Skill"` と input の skill 名
  2. **スラッシュ/スキルコマンド**: `<command-name>` タグ、`/name`
  3. **SKILL.md 読み込み**: Read ツールで `skills/<name>/SKILL.md`
  4. **テキストメンション**: スキル名の直接言及（弱シグナル）
- 注意: `~/.claude/history.jsonl` には Skill 呼び出しが残らない（シェル履歴用）ことを確認済み。**projects ログが正**。
- 実装時に「実際にスキルを使ったセッションログ」で検出パターンを較正する（誤検出＝未使用と誤判定 を避けるため複数シグナルの OR）。

## 8. サブエージェント集計

- `~/.claude/agents/**/*.md` の frontmatter（name/description）をパースし、トークン概算と一覧を**別セクション**で表示。
- スキルとは別概念のため「参考情報」として分離（`--no-agents` で無効化可）。

## 9. 出力レポート（セクション順）

1. **Summary** — discovered / active 数、合計トークン概算、ログ走査ファイル数
2. **Token Cost Ranking** — 重い順 Top N（相対比較）
3. **Description Candidates** — 長い説明文 ＋ 短縮案
4. **Duplicates** — name / body hash / 旧バージョン
5. **Unused Candidates** — ログに痕跡なし
6. **Subagents** — 参考、トークン概算一覧
7. **Root Summary** — ルート別スキル数（disabled 数も）

## 10. CLI オプション

| オプション | 既定 | 説明 |
|-----------|------|------|
| `--months <n>` | 3 | ログ走査範囲（月） |
| `--no-logs` | — | 未使用検出をスキップ |
| `--json` | — | 機械可読出力 |
| `--root <path>` | — | 追加探索ルート（プロジェクト等、複数可） |
| `--top <n>` | 20 | ランキング件数 |
| `--include-disabled` | — | 無効プラグインも含める |
| `--no-agents` | — | サブエージェント集計を無効化 |
| `--show-budget` | off | 参考予算（context × percent）を補助表示 |
| `--context-tokens <n>` | 200000 | 参考予算用（`--show-budget` 時のみ） |
| `--budget-percent <n>` | 2 | 参考予算用（`--show-budget` 時のみ） |

## 11. ファイル構成（公開用）

```
claude-skill-cleaner/
  README.md            # 使い方・スクショ
  SKILL.md             # Claude Code / lobehub 用スキル定義（frontmatter: name + description）
  scripts/
    skill-cleaner.ts   # 本体。node --experimental-strip-types で実行（依存ゼロ）
  DESIGN.md            # 本ドキュメント
  LICENSE              # MIT 想定
```

実行例:
```bash
node --experimental-strip-types scripts/skill-cleaner.ts --months 3
node --experimental-strip-types scripts/skill-cleaner.ts --top 30 --no-logs
node --experimental-strip-types scripts/skill-cleaner.ts --root ~/dev/private/ruby/ai_sensei --json
```

## 12. 安全性ポリシー

- **提案のみ。自動削除はしない**（元ツールと同じ "suggest first"）。
- 削除候補は active 版の所在を明示してから提示。
- `~/.claude/plugins/cache` の旧バージョンは Claude Code の再インストールで再生成されうるため、削除判断はユーザーに委ねる。
- `--json` 以外で破壊的操作は行わない（読み取り専用 CLI）。

## 13. 検証（完了条件）

- 本マシン（194 SKILL.md）でスキャンが完走し、全セクションが出力される。
- 既知の重複が検出される: `railway 1.1.1 vs 1.2.1`、`omc`（marketplaces vs cache）、`omc-reference`（3 箇所）、vercel の `upstream/` 二重。
- active / discovered の数が `installed_plugins.json` と整合する。
- `--json` が妥当な JSON を返す。

## 14. lobehub 公開

- lobehub.com/skills は GitHub 公開リポジトリの SKILL.md を掲載・配布する Agent Skills Marketplace。
- 公開手順: 本リポジトリを GitHub public にし、`SKILL.md`（frontmatter `name` + `description`）を整備 → lobehub に掲載（`lh skill install <owner>/<repo>` で直接インストール可能になる）。
- スラッグは `<owner>-<repo>-<skill>` 形式。
