# ポコチャクエストの共同開発

Codex と Claude Code は、この `AGENTS.md` を共通ルールの正本として使う。共通ルールを変えるときはここを更新し、`CLAUDE.md` は1行目の `@AGENTS.md` と Claude Code 固有の補足に使う。このリポジトリの手順を個人設定より優先する。

## 作業とレビュー

- 最新の `main` から1タスクにつき1ブランチを作る。Codex は `codex/…`、Claude Code は `claude/…` を使う。並行作業では OneDrive の外に担当ごとの git worktree を作り、相手のブランチと未コミットの変更を保つ。
- 別のPRが先に入ったら、最新の `main` を作業ブランチに merge して再検証する。リベースと強制プッシュは行わない。
- 実装していない側がレビューする。「不具合」「ルール違反」「好み」を区別し、該当行と再現手順などの根拠を添える。好みだけで差し戻さない。指摘を採らない理由は一言残し、2往復で決まらなければユーザーに判断を求める。
- 開発・修正は実装、検証、コミット、プッシュ、PR、マージまで進める。テストが落ちたら原因を直して再検証する。相談・調査・レビューのみ、下書きPR、マージ保留の指定は対象外とする。

## 検証とマージ

- ゲームの編集元は `src/`。公開用 `index.html` の生成とリリース手順は [README](README.md) に従う。
- Node.js 24 で `npm ci --ignore-scripts --no-audit --no-fund`、`npm run build:check`、`npm test` を実行する。スマホの操作に触れたときは [モバイル検証手順](docs/MOBILE_TESTING.md) も参照する。
- `main` 宛てのPRで GitHub の自動マージ（squash）を有効にする。必須チェック `regression`、`mobile`、`focus` の成功とマージを確認し、GitHub Pages でゲームの主要操作を確認する。
- `mobile` は4組のブラウザー検査の合否をまとめる。失敗の詳細は該当する `mobile suite` ジョブのログと `mobile-emulation-<組名>` にある。診断ファイルを一括取得するときは `gh run download <実行ID> -p 'mobile-emulation-*' -D <保存先>` を使う。
- `focus` は2組の検査の合否をまとめる。詳細は `focus suite` ジョブのログと `focus-visibility-<組名>` にある。PRにコミットを追加すると同じPRの途中の旧検査が取り消される。レビュー・マージ前は最新のHEADのチェックを確認し、マージ後は `main` のマージコミットに対する検査を追う。
- ブラウザーCIは公式PlaywrightコンテナのChromiumとOS依存を使う。Playwrightを更新するときは、ロックファイルとワークフローのコンテナの版・ダイジェストを同じ変更で更新する。
