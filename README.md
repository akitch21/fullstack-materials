# Fullstack Materials

1つのアプリケーションをゼロから段階的に発展させる、アウトプット中心のフルスタック開発教材です。

最初は小さなCLIタスク管理ツールを作り、データ保存・API・Web画面・認証・チーム管理を順に追加し、最終的に運用可能なプロジェクト管理サービスへ育てます。各段階で前の成果物を引き継ぎ、必要になった技術を学びます。

> 現在はカリキュラム・教材構成を整備中です。各段階の詳細教材・解答は作成予定です。

## はじめに

1. [学習ガイド](01-roadmaps/learning-guide.md) — 教材の使い方と完了基準
2. [全体ロードマップ](01-roadmaps/fullstack-roadmap.md) — 9段階の到達目標
3. [アプリケーション仕様](09-projects/application-spec.md) — 最終成果物と段階間の引き継ぎ
4. [実践カリキュラム](09-projects/README.md) — Stage 01から順に開発

## 実践カリキュラム

| Stage | 機能・学習内容 |
| --- | --- |
| [01 CLIタスク管理](09-projects/01-cli/README.md) | Python・基本文法・データ構造・Git |
| [02 データの永続化](09-projects/02-persistence/README.md) | ファイル操作・SQL・PostgreSQL・DB設計 |
| [03 REST APIの実装](09-projects/03-rest-api/README.md) | HTTP・REST・FastAPI・入力検証 |
| [04 Web画面の追加](09-projects/04-web-interface/README.md) | HTML・CSS・JavaScript・TypeScript・React |
| [05 認証・認可](09-projects/05-authentication/README.md) | セッションまたはトークン・パスワードハッシュ・権限管理 |
| [06 プロジェクト・チーム管理と設計改善](09-projects/06-project-management/README.md) | 要件定義・関係DB・責務分離・トランザクション |
| [07 テストと品質保証](09-projects/07-testing/README.md) | 単体・結合・E2E・回帰テスト |
| [08 コンテナ化とデプロイ](09-projects/08-deployment/README.md) | Docker・Compose・クラウド・TLS・秘密情報管理 |
| [09 運用・継続改善](09-projects/09-operations/README.md) | CI/CD・ログ・監視・バックアップ・性能 |

## 技術別リファレンス

必要な知識を補うための参考教材です。すべて読み終える必要はありません。実践カリキュラムで参照された分野を学び、同じアプリに適用します。

| 分野 | 学習内容 |
| --- | --- |
| [基礎知識](02-fundamentals/README.md) | コンピュータ・基本文法・アルゴリズム |
| [フロントエンド](03-frontend/README.md) | HTML/CSS・TypeScript・Reactなど |
| [バックエンド](04-backend/README.md) | Python・FastAPI・API設計など |
| [データベース](05-database/README.md) | SQL・設計・トランザクション |
| [インフラ](06-infrastructure/README.md) | Linux・ネットワーク・Docker・クラウド |
| [セキュリティ](07-security/README.md) | 認証・認可・脆弱性対策 |
| [ソフトウェアエンジニアリング](08-software-engineering/README.md) | Git・設計・テスト・チーム開発 |

## 教材の管理

Obsidianでこのリポジトリを保管庫として開けます。標準Markdownと相対リンクを使用します。

- [教材テンプレート](90-templates/README.md)
- [AI向け教材作成ルール](AGENTS.md)
- [教材案](00-inbox/README.md) / [素材](91-assets/README.md) / [アーカイブ](99-archive/README.md)

公開リポジトリには個人情報・認証情報・業務上の非公開情報・無断転載資料を登録しないでください。
