# biome-ruby-rails — Ruby (Rails) 実装

biome 共通仕様の Ruby + Rails による実装リポジトリです。

多言語比較プロジェクト [biome](../biome/) の仕様に基づき、Ruby on Rails で同一仕様を実装します。

---

## 技術スタック

| 項目 | 技術 | バージョン |
|------|------|-----------|
| 言語 | Ruby | 3.3+ |
| フレームワーク | Rails (API mode) | 8.x |
| ORM | Active Record | Rails 標準 |
| データベース | PostgreSQL | — |
| コード品質 | RuboCop | — |
| テスト | RSpec | — |
| パッケージ管理 | Bundler | — |

---

## 共通仕様

このリポジトリは `../biome/specs/` を **Single Source of Truth** とします。

| 仕様 | ファイル |
|------|---------|
| ドメインモデル | [domain-model.md](../biome/specs/domain-model.md) |
| DB スキーマ | [db-schema.md](../biome/specs/db-schema.md) |
| 認証フロー | [auth-flow.md](../biome/specs/auth-flow.md) |
| API 定義 (OpenAPI) | [api-openapi.yaml](../biome/specs/api-openapi.yaml) |
| API 規約 | [api-conventions.md](../biome/specs/api-conventions.md) |

---

## ディレクトリ構成

Rails 標準構成に従います。`rails new` で生成後に確定します。

```
biome-ruby-rails/
├── AGENTS.md          # AI エージェント向け作業指示
├── CLAUDE.md          # Claude Code 設定
├── README.md          # このファイル
├── docs/              # プロジェクト固有のドキュメント
└── (Rails 標準構成)    # rails new で生成後に追加
```

---

## セットアップ手順

> TBD: `rails new` によるプロジェクト生成後に記載します。

---

## 開発コマンド

> TBD: プロジェクト生成後に記載します。
