# フルスタック学習ロードマップ

[ロードマップ一覧](README.md) / [学習ガイド](learning-guide.md)

## ゴール

Webアプリの要件を整理し、フロントエンド・API・データベースを設計し、テスト・公開・運用まで一通り自力で行えるようになる。

## 推奨する主ルート

React（TypeScript） + FastAPI（Python） + PostgreSQL + Docker を最初の技術スタックとする。言語やクラウドを増やすより、1つのアプリを最後まで完成させることを優先する。代替ルート（Java/Spring Boot、Node.js/NestJSなど）は主ルートで学んだ概念を別の技術で応用する。

| 段階 | 学習テーマ | 到達基準・成果物 |
| --- | --- | --- |
| 1 基礎 | [プログラミング](../02-fundamentals/programming/README.md)、[Git](../08-software-engineering/git/README.md)、[Linux](../06-infrastructure/linux/README.md) | CLIを作成しGitで管理できる |
| 2 Web | [ネットワーク](../06-infrastructure/networking/README.md)、[Web基礎](../03-frontend/web-basics/README.md)、[JavaScript](../03-frontend/javascript/README.md)、[TypeScript](../03-frontend/typescript/README.md) | HTTP通信を説明しフォームからAPIを呼べる |
| 3 データ | [SQL](../05-database/sql/README.md)、[DB設計](../05-database/database-design/README.md)、[PostgreSQL](../05-database/postgresql/README.md) | ER図と制約を設計しデータを取得・更新できる |
| 4 API | [Python](../04-backend/python/README.md)、[API設計](../04-backend/api-design/README.md)、[FastAPI](../04-backend/fastapi/README.md) | DBを利用するCRUD APIと異常系を実装できる |
| 5 統合 | [React](../03-frontend/react/README.md)、[Docker](../06-infrastructure/docker/README.md) | 画面・API・DBを接続したToDoアプリを再現可能に起動できる |
| 6 品質・安全性 | [認証・認可](../07-security/authentication/README.md)、[Webセキュリティ](../07-security/web-security/README.md)、[テスト](../08-software-engineering/testing/README.md) | アクセス制御と正常・異常系を検証できる |
| 7 公開・運用 | [クラウド](../06-infrastructure/cloud-aws/README.md)、[CI/CD](../06-infrastructure/ci-cd/README.md)、[監視](../06-infrastructure/observability/README.md) | テストを自動化し、権限・費用・ログを考えて公開できる |
| 8 発展 | [設計](../08-software-engineering/architecture/README.md)、[トランザクション](../05-database/transaction/README.md)、[性能](../05-database/performance/README.md) | 要件と制約に応じて既存アプリを改善できる |

## 実践マイルストーン

- [CLIタスク管理](../09-projects/01-task-cli/README.md)
- [ToDo Webアプリ](../09-projects/02-todo-web/README.md)
- [認証付き家計簿](../09-projects/03-expense-tracker/README.md)
- [ECサイト](../09-projects/04-ecommerce/README.md)
- [データ分析基盤](../09-projects/05-data-pipeline/README.md)

すべての専門トピックを終えてから開発する必要はない。段階ごとに成果物を作って、不足した知識を必要に応じて補う。
