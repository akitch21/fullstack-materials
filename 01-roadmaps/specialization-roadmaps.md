# 分野別ロードマップ

[ロードマップ一覧](README.md)

本編は[フルスタックロードマップ](fullstack-roadmap.md)の同じアプリを段階的に開発するカリキュラムです。以下は本編の補助・完了後の発展学習であり、独立した複数アプリの制作を必須とはしません。

| 分野 | 推奨する学習順序 | 成果物の例 |
| --- | --- | --- |
| [フロントエンド](../03-frontend/README.md) | HTML/CSS → JavaScript → TypeScript → React → Next.js → UIテスト・アクセシビリティ | API連携する管理画面 |
| [バックエンド](../04-backend/README.md) | HTTP → SQL → 1つの言語 → REST API → 認証 → テスト → 設計 | 認証付き業務API |
| [インフラ](../06-infrastructure/README.md) | Linux → ネットワーク → Docker → クラウド → CI/CD → 監視 → IaC → 必要に応じてKubernetes | 自動検証とデプロイを備えたアプリ環境 |
| [データベース](../05-database/README.md) | SQL → DB設計 → トランザクション → 実行計画 → キャッシュ | 整合性と性能を検証した業務DB |
| [セキュリティ](../07-security/README.md) | HTTP/TLS → 認証・認可 → Webの脆弱性対策 → 最小権限・秘密情報管理 | 安全な認証付きアプリと検証手順 |

バックエンドの代替スタックはJava + Spring Boot、TypeScript + NestJS、Rust + Axumなどから目的に応じて選ぶ。一度にすべてを学ぶ必要はない。
