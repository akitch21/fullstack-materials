# Stage 06：プロジェクト・チーム管理と設計改善

[実践カリキュラム](../README.md) / [共通アプリケーション仕様](../application-spec.md)

> 段階の設計概要。詳細な講義・演習・解答は作成予定。

## 開始条件

[Stage 05：認証・認可](../05-authentication/README.md) の成果物と受入条件を満たしていること。同じリポジトリを使用する。

## 今回の目標

個人タスク管理から、メンバーで利用するプロジェクト管理サービスへ発展させる。

プロジェクト、所属メンバー、権限、担当者、期限を追加する。既存タスクをプロジェクトへ関連付ける移行を行う。

## 学習する技術

要件定義・関係DB・責務分離・トランザクション

- [requirements-design](../../../08-software-engineering/requirements-design/README.md)
- [architecture](../../../08-software-engineering/architecture/README.md)
- [database-design](../../../05-database/database-design/README.md)
- [transaction](../../../05-database/transaction/README.md)
- [authentication](../../../07-security/authentication/README.md)

## 実装の流れ

1. 機能要件と役割別の権限表を作成する。
2. DBモデルと移行手順を設計する。
3. プロジェクト・メンバー・担当者・期限の機能を追加する。
4. 重複処理の整理と境界の見直しを行い、既存挙動を回帰確認する。

## 受入条件

メンバーが権限のあるプロジェクトのタスクだけを操作できる。別プロジェクトへの情報漏えいがなく、既存の操作も維持される。

既存機能に回帰がないか確認し、必要な移行・変更手順を記録する。

## この段階で残す成果物

- 同じアプリ用リポジトリに加えたコード・設計メモ
- 更新された実行手順
- 正常系・異常系の検証結果
- 技術選定の理由と残課題

次へ：[Stage 07：テストと品質保証](../07-testing/README.md)
