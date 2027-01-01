# Stage 06：データベース：アプリを永続化

[実践カリキュラム](../README.md) / [共通仕様](../application-spec.md)

> 段階の設計概要。講義・演習・解答は作成予定。

## 開始条件

[前段階：バックエンドフレームワーク：FastAPI](../05-backend-framework/README.md) の成果物と導線が確認できること。

## 今回の目標

メモ管理APIをPostgreSQLへ接続し、再起動後もデータを保持できるようにする。ブログ用のデータモデルも学ぶ。

## 学習技術

SQL・PostgreSQL・DB設計・マイグレーション

- [sql](../../05-database/sql/README.md)
- [database-design](../../05-database/database-design/README.md)
- [postgresql](../../05-database/postgresql/README.md)
- [transaction](../../05-database/transaction/README.md)

## 実践ステップ

1. SQLとリレーショナルDBの仕組みを理解する。
2. メモ用テーブル・制約を設計し、マイグレーションを追加する。
3. データアクセス層と既存APIを接続し、再起動や異常系を確認する。
4. ブログの記事・タグ・制作物モデルの設計案を作る。

## 受入条件

既存API経由でデータを保存・取得できる。制約や保存エラーを検証し、架空データを使って移行を再現できる。

## 残す成果物

- 今回のソースコードと再現手順
- ポートフォリオの制作物カードまたはサイトの機能変更
- 正常系・異常系と以前からある導線の検証結果
- 学んだ内容、選択理由、改善点（学習記事やREADME）

次へ：[Stage 07：ブログ本体：記事・制作物管理](../07-blog-features/README.md)
