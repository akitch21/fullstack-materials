# Stage 05：認証・認可

[実践カリキュラム](../README.md) / [共通アプリケーション仕様](../application-spec.md)

> 段階の設計概要。詳細な講義・演習・解答は作成予定。

## 開始条件

[Stage 04：Web画面の追加](../04-web-interface/README.md) の成果物と受入条件を満たしていること。同じリポジトリを使用する。

## 今回の目標

単一ユーザー向けのアプリを、個人ごとのタスク管理へ発展させる。

ユーザー、ログイン状態、タスク所有者を追加する。既存データには所有者を割り当てる移行方針を用意する。

## 学習する技術

セッションまたはトークン・パスワードハッシュ・権限管理

- [authentication](../../07-security/authentication/README.md)
- [web-security](../../07-security/web-security/README.md)
- [secure-development](../../07-security/secure-development/README.md)
- [database-design](../../05-database/database-design/README.md)

## 実装の流れ

1. 認証方式と信頼境界、DB変更を設計する。
2. 信頼できるライブラリを利用して認証を実装する。
3. API側で所有者の権限を検証する。
4. 架空の複数アカウントで異常系・越権アクセスを検証する。

## 受入条件

ログイン・ログアウトができ、他ユーザーのタスクへ閲覧・更新・削除でアクセスできない。平文パスワードを保存しない。

既存機能に回帰がないか確認し、必要な移行・変更手順を記録する。

## この段階で残す成果物

- 同じアプリ用リポジトリに加えたコード・設計メモ
- 更新された実行手順
- 正常系・異常系の検証結果
- 技術選定の理由と残課題

次へ：[Stage 06：プロジェクト・チーム管理と設計改善](../06-project-management/README.md)
