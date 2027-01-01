# Stage 02：データの永続化

[実践カリキュラム](../README.md) / [共通アプリケーション仕様](../application-spec.md)

> 段階の設計概要。詳細な講義・演習・解答は作成予定。

## 開始条件

[Stage 01：CLIタスク管理](../01-cli/README.md) の成果物と受入条件を満たしていること。同じリポジトリを使用する。

## 今回の目標

既存CLIの操作を保ったまま、終了してもタスクが残るようにする。

まずJSONファイル保存を試し、次にPostgreSQLへ移行する。既存データの移行を考慮し、IDと状態を維持する。

## 学習する技術

ファイル操作・SQL・PostgreSQL・DB設計

- [sql](../../../05-database/sql/README.md)
- [database-design](../../../05-database/database-design/README.md)
- [postgresql](../../../05-database/postgresql/README.md)
- [transaction](../../../05-database/transaction/README.md)

## 実装の流れ

1. データ保存処理を業務ロジックから切り離す。
2. JSON保存を追加し、再起動後の復元を確認する。
3. テーブル・制約・マイグレーションを設計しPostgreSQLへ切り替える。
4. 架空の既存データを移し、件数・ID・内容を検証する。

## 受入条件

再起動後もタスクが残る。DB制約が不正データを拒否し、読み書きエラーが適切に扱われる。

既存機能に回帰がないか確認し、必要な移行・変更手順を記録する。

## この段階で残す成果物

- 同じアプリ用リポジトリに加えたコード・設計メモ
- 更新された実行手順
- 正常系・異常系の検証結果
- 技術選定の理由と残課題

次へ：[Stage 03：REST APIの実装](../03-rest-api/README.md)
