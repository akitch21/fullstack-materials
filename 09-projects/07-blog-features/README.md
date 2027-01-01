# Stage 07：ブログ本体：記事・制作物管理

[実践カリキュラム](../README.md) / [共通仕様](../application-spec.md)

> 段階の設計概要。講義・演習・解答は作成予定。

## 開始条件

[前段階：データベース：アプリを永続化](../06-database/README.md) の成果物と導線が確認できること。

## 今回の目標

静的だったブログとポートフォリオをデータベースから表示できるようにし、管理者による記事・制作物の登録・編集機能を追加する。

## 学習技術

CRUD・データ連携・認証・認可

- [fastapi](../../04-backend/fastapi/README.md)
- [database-design](../../05-database/database-design/README.md)
- [authentication](../../07-security/authentication/README.md)
- [web-security](../../07-security/web-security/README.md)

## 実践ステップ

1. 記事・タグ・制作物と公開状態を設計する。
2. 一覧・詳細APIと管理用CRUDを実装する。
3. 管理者認証・認可と入力検証を追加する。
4. 既存の制作物カードへのリンクを保ちながらブログとポートフォリオを動的表示する。

## 受入条件

公開記事の一覧・詳細が動き、非公開記事と管理機能は無権限で参照・更新できない。既存のデモへの導線が維持される。

## 残す成果物

- 今回のソースコードと再現手順
- ポートフォリオの制作物カードまたはサイトの機能変更
- 正常系・異常系と以前からある導線の検証結果
- 学んだ内容、選択理由、改善点（学習記事やREADME）

次へ：[Stage 08：フロントエンドフレームワーク：Next.js](../08-frontend-framework/README.md)
