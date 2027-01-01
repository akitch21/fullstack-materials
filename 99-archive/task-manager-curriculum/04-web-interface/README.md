# Stage 04：Web画面の追加

[実践カリキュラム](../README.md) / [共通アプリケーション仕様](../application-spec.md)

> 段階の設計概要。詳細な講義・演習・解答は作成予定。

## 開始条件

[Stage 03：REST APIの実装](../03-rest-api/README.md) の成果物と受入条件を満たしていること。同じリポジトリを使用する。

## 今回の目標

端末ではなくブラウザから同じタスクを操作できるようにする。

Reactの一覧・登録・編集・完了操作を既存APIに接続する。読み込み、空データ、通信エラーを表示する。

## 学習する技術

HTML・CSS・JavaScript・TypeScript・React

- [web-basics](../../../03-frontend/web-basics/README.md)
- [javascript](../../../03-frontend/javascript/README.md)
- [typescript](../../../03-frontend/typescript/README.md)
- [react](../../../03-frontend/react/README.md)

## 実装の流れ

1. 画面構成と操作フローを設計する。
2. 型付きのAPIクライアントを実装する。
3. ReactでCRUD画面と状態・エラー表示を実装する。
4. ブラウザの開発者ツールで通信を確認する。

## 受入条件

画面・API・PostgreSQLのデータが一致し、更新後も正しく表示される。エラー時の状態が分かる。

既存機能に回帰がないか確認し、必要な移行・変更手順を記録する。

## この段階で残す成果物

- 同じアプリ用リポジトリに加えたコード・設計メモ
- 更新された実行手順
- 正常系・異常系の検証結果
- 技術選定の理由と残課題

次へ：[Stage 05：認証・認可](../05-authentication/README.md)
