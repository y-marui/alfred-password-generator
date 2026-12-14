---
description: "AI entry point for the password-generator Alfred workflow (written in Japanese): reading order of docs, project overview and layout, applied dev-charter principles, project-specific rules, tool assignments, prohibited actions, and development and release commands."
---
# AI_CONTEXT.md — alfred-password-generator

> 開発憲章（`docs/dev-charter/`）をこのプロジェクト向けにまとめたもの。
> AI ツールはセッション開始時に読み、憲章全体を参照せずに方針を把握する。

## Reference Order

AI はタスク開始時に以下の順で参照する:

1. `README.md`（概要・セットアップ）
2. `DEVELOPING.md`（ビルド・実装規約・命名規則）

必要に応じて以下を参照する（順不同）:
- `CONTRIBUTING.md`（PR・Issue ルール）
- `docs/architecture.md`（モジュール・コンポーネント構造）
- `docs/specification.md`（機能仕様・データフロー）
- `docs/ui-design.md`（UI 設計・コンポーネント仕様）
- `docs/alfred-gallery-readiness.md`（Alfred Gallery 提出基準のチェックリストと未対応項目）

## Charter Lookup

作業の着手前に、次のいずれかに該当するか確認する。該当する場合は、編集の前に手順に従う。

- UI・ローカライズ・CI/ワークフロー・リリース・依存関係・ライセンス・PR/ブランチ運用を変更する
- 判断に迷う、または憲章に関係する不明点がある

1. `docs/dev-charter/CHARTER_INDEX.md` を読み、該当トピックのファイルを特定する
2. 特定したファイル（原則 1〜2 件）のみを読む
3. 参照後にユーザーへ提案・確認を行う

## Project Overview

Alfred 5 Script Filter ワークフロー。長さ・文字セットを指定してパスワードを生成する。
Go（サードパーティ依存なし）、`cmd/`+`internal/` レイアウト、CI/CD 完備。
対象: 個人〜3人規模の開発チーム。ライセンス: MIT。

```
cmd/password-generator-alfred/  ← Alfred が実行する唯一のバイナリ
internal/passgen/               ← パスワード生成ロジック（コア、stdlib のみ）
internal/passgencmd/            ← コマンドディスパッチ・引数解析・help
internal/scriptfilter/          ← Alfred Script Filter JSON 型
workflow/                       ← Alfred パッケージ（info.plist / icon.png）
scripts/                        ← build-workflow.sh / extract-changelog.sh
```

詳細アーキテクチャ: `docs/architecture.md`

---

## Applied Charter Principles

各原則の正本は `docs/dev-charter/`（索引: `CHARTER_INDEX.md`）。ここには、このプロジェクトで
守る要点だけを書く。不明点は全ファイルを検索せず、索引で該当ファイル（原則 1〜2 件）を特定して読む。

### Priority and Design (AI_CONTEXT_HIERARCHY / SOFTWARE_DESIGN_PRINCIPLES / PRINCIPLES)

- 優先順位: タスクコンテキスト（Issue / PR）> **このファイル・プロジェクトドキュメント** > 開発憲章 > グローバルコンテキスト
- **ローカルファースト**（オフライン動作）、**インフラ最小化**（サーバーレス・外部依存なし）、**小さく始める**
- 変更範囲は必要最小限（Over-engineering・YAGNI）。DRY は 3 回目の重複で抽象化を検討する
- 既存コードを再利用し、命名・構造に従う。TODO/FIXME は残さず Issue にする（テンプレートの `# TODO:` は例外）

### AI Collaboration (AI_COLLABORATION_RULES)

- Scope 厳守。不明点は作業前に 1 回でまとめて質問し、軽微な不足は仮定を明示して進める
- コーディング前に確認: ゴール、言語・FW・バージョン制約、新規か既存修正か、テストの要否、影響範囲
- エラーは原因分析 → 修正方針 → 実装の順。ログは全文確認し、推測で修正しない
- 大きな変更は方針を説明してから着手する。不要な依存は追加しない
- **ドキュメント同期** — 仕様・ルール・構成を変えたら、同じ作業内で関連ドキュメント（`docs/`、`AI_CONTEXT.md`、`README.md` 等）を更新する
- **`docs/dev-charter/` は直接編集しない**。変更は dev-charter リポジトリへ Issue を立て、`git subtree pull` で取り込む
- Issue を作成するときは、リポジトリオーナーを `assignee` に設定する（`gh issue create ... --assignee @me`）

### Language Policy (LANGUAGE_POLICY)

OSS のため**公開面は英語が主**。**日本語版が編集の起点（正本）**で、英語版は同一コミットで同期する。

| 対象 | 言語 |
|---|---|
| `README.md` | 英語（参照版） |
| `README-jp.md` | 日本語（正本） |
| コミットメッセージ、Issue / PR、公開 API の docstring、examples のコメント、エラーメッセージ・ログ、識別子 | 英語 |
| private 関数・実装詳細のコメント | 日本語 OK |

### Project Lifecycle (PROJECT_LIFECYCLE)

- 機能単位・動作確認 OK 後にコミットする。動作しない WIP はコミットしない
- コミットメッセージは Conventional Commits 形式（feat / fix / refactor / docs / chore）

### Security (SECURITY_POLICY)

- 自動で止まるもの: `.env`（`.env.example` は可）、秘密鍵・クラウドトークン（gitleaks）、絶対パスのハードコード（`.md`・`docs/` は除外）、500 KB 超のファイル
- 手動で守るもの: API キー・パスワードをコードに書かない（Alfred の暗号化キーチェーンを使う）。誤ってコミットしたシークレットは履歴から削除して即ローテーションする。AI に秘密情報を渡さず、AI との会話ログをコミットしない。AI 生成コードはレビューしてからコミットする
- `main` へは PR 経由でレビューする。認証・認可・暗号化・データアクセスの変更はセキュリティレビュー必須
- 詳細: `CONTRIBUTING.md`（Security）

### UI, Monetization, Localization

- **Unicode 絵文字禁止** — Alfred の結果アイテムの `title` / `subtitle` に使わない（代替は ASCII 記号 `>` `*` `[x]` など）。アイコンは `workflow/icon.png`。ライト/ダークは Alfred が制御する（UI_GUIDELINES）
- マネタイズ: Buy Me a Coffee（https://www.buymeacoffee.com/y.marui）と GitHub Sponsors（`.github/FUNDING.yml`）。README.md 末尾にバッジを置く。本格検討時は `MONETIZATION.md` を作る
- ローカライゼーション: 現時点で UI テキストの多言語対応はない。将来は ユーザー設定 > システム言語 > 英語 の順で、日本語・英語・中国語・ヒンディー語・スペイン語・フランス語・ポルトガル語を候補とする（LOCALIZATION_POLICY）

---

## Project-Specific Rules

### Architecture Constraints

- `cmd/password-generator-alfred/main.go` は Alfred が実行する**唯一のバイナリ**。ビジネスロジックを書かない
- `internal/passgencmd/` はディスパッチ・引数解析のみ — 生成ロジックは `internal/passgen/` に置く
- `internal/passgen/` は Alfred 非依存の純粋ロジック — stdlib のみ使用し、単体でテスト可能に保つ
- すべての応答は `internal/scriptfilter.Response.Write()` を経由する
- `main()` は panic を `recover()` でラップする（未捕捉 panic = Alfred が空白表示になる）

### Testing Conventions

- `internal/passgen/`・`internal/passgencmd/` をテスト対象とする（`go test ./...`）。外部 I/O は行わない
- Alfred 環境変数への依存はない（`history` は Alfred のネイティブ Conditional/Clipboard ノードだけが参照する）

開発フロー・命名規則・レビュー手順は `DEVELOPING.md` を参照する。

### Go Development Environment and Alfred Runtime (GO_TOOLCHAIN / RUNTIME)

Go のバージョン・lint/format・テスト・依存関係の方針と、ユニバーサル（amd64+arm64）バイナリの
ビルド方針（`lipo` でマージ）は共通方針のため、
[`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の "Version Policy" / "Toolchain" / "Dependency Policy" / "Alfred Runtime" に従い、二重管理しない。
`workflow/info.plist` の Script Filter ノードの `script` は `./password-generator-alfred "$1"`。

### Configuration Management (CONFIG_BUILDER)

- ユーザーが設定する値はすべて Config Builder（`workflow/info.plist` の `userconfigurationconfig`）に入れる。Alfred の `variables` キーは使わない
- 値は環境変数として渡されるため、スクリプト側では `os.Getenv()` で読める
- 型: `textfield` / `textarea` / `checkbox` / `popupbutton` / `filepicker` / `slider`（詳細は `docs/configuration-builder.md`）

### Code Style and Performance

- コメントは「なぜそうするか」のみ。`gofmt` + `go vet` を CI で強制する
- 命名規則・コミットメッセージ形式・PR チェックリストは `CONTRIBUTING.md` を参照する
- Script Filter のレスポンスタイム目標は 100ms 未満

---

## AI Tool Assignments

- **使用ツール**: Claude Code、GitHub Copilot
- **標準担当の正本**: `docs/dev-charter/AI_COLLABORATION_RULES.md` の「AI Tool Responsibilities」と「Rules for Multi-AI Usage」
- **プロジェクト固有の上書き**: なし

---

## Prohibited Actions

- シークレット・`.env`・AI との会話ログのコミット、AI への秘密情報の受け渡し（Security 参照）
- pre-commit フックのスキップ（`--no-verify` 禁止）
- `cmd/password-generator-alfred/main.go` へのビジネスロジックの追加
- テストでの実際の HTTP 通信
- デバッグ用 `fmt.Print*` 文の本番コードへの残置
- Alfred 結果アイテムへの Unicode 絵文字の使用
- ハードコードされた絶対パス（`$HOME` を使う）
- Config Builder で代替できる設定を Alfred の `variables` キー（environment variable）に直接書くこと

---

## Development Commands and Release Process

開発フロー・コマンド一覧・リリース手順は `CONTRIBUTING.md` を参照する。

憲章が更新された場合（`git subtree pull` 後）は、このファイルも更新する。
