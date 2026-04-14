# AGENTS.md — AI エージェント向け作業指示

このファイルは、AI コーディングエージェントがこのリポジトリで作業する際の指示です。

---

## リポジトリの役割

このリポジトリ (`biome-ruby-rails`) は **biome 共通仕様の Ruby (Rails) 実装** です。

- 共通仕様: `../biome/specs/` を **Single Source of Truth** とする
- 共通仕様に定義された API・DB スキーマ・認証フローを Rails で実装する
- 他の言語・FW 実装と比較可能な形で構築する

---

## 技術スタック

| 項目 | 技術 |
|------|------|
| 言語 | Ruby 3.3+ |
| フレームワーク | Rails 8.x (API mode) |
| ORM | Active Record (Rails 標準) |
| データベース | PostgreSQL |
| コード品質 | RuboCop |
| テスト | RSpec |
| パッケージ管理 | Bundler |

---

## 作業時の原則

### 1. 共通仕様への準拠

- `../biome/specs/` の仕様を正とし、実装がそこから乖離しないようにする
- 仕様通りにできない場合は、以下の手順に従う:
  1. `docs/spec-deviations.md` に乖離内容・理由・影響範囲を記録する
  2. 共通仕様側の更新を提案する（biome リポジトリに Issue or PR）

### 2. Rails の慣習に従う

- ディレクトリ構成は `rails new` で生成される **標準構成** に従う
- Rails の Convention over Configuration を活かし、不要なカスタマイズを避ける
- Active Record のマイグレーション・モデル規約に従う

### 3. コード品質

- RuboCop の警告をゼロに保つ
- N+1 クエリを検出・解消する（Bullet gem の活用を推奨）
- テストカバレッジを維持する

### 4. API 実装

- Rails API mode を使用する（`ActionController::API` ベース）
- JSON レスポンスのフォーマットは共通仕様に従う
- エラーレスポンスも共通仕様に準拠する

---

## コミットメッセージ規約

[Conventional Commits](https://www.conventionalcommits.org/) に従う：

```
<type>(<scope>): <description>
```

### type

| type | 用途 |
|------|------|
| `feat` | 新機能の追加 |
| `fix` | バグ修正 |
| `docs` | ドキュメントの追加・更新 |
| `refactor` | リファクタリング（機能変更なし） |
| `test` | テストの追加・修正 |
| `chore` | CI/CD、設定ファイル等の変更 |

### scope

- `model`, `controller`, `service`, `config`, `db`, `docs` など対象を指定

---

## 禁止事項

- **共通仕様からの理由なき乖離** — 仕様と異なる実装をする場合は必ず理由を明記する
- **N+1 クエリの放置** — `includes` / `preload` / `eager_load` で解消する
- **Fat Controller** — ビジネスロジックは Model または Service Object に配置する
- **セキュリティに関わる秘密情報の記載** — API キー、シークレット等をコードやドキュメントに含めない
- **Rails 標準構成からの不要な逸脱** — Convention over Configuration を尊重する
