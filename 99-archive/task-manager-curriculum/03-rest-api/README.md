# Stage 03：REST APIの実装

[実践カリキュラム](../README.md) / [共通アプリケーション仕様](../application-spec.md)

> 段階の設計概要。詳細な講義・演習・解答は作成予定。

## 開始条件

[Stage 02：データの永続化](../02-persistence/README.md) の成果物と受入条件を満たしていること。同じリポジトリを使用する。

## 今回の目標

既存のタスク操作をHTTP経由で利用できるようにする。

既存のモデル・保存処理を再利用し、タスクの作成・取得・更新・削除APIを追加する。

## 学習する技術

HTTP・REST・FastAPI・入力検証

- [networking](../../../06-infrastructure/networking/README.md)
- [api-design](../../../04-backend/api-design/README.md)
- [fastapi](../../../04-backend/fastapi/README.md)

## 実装の流れ

1. API仕様とエラー応答を設計する。
2. FastAPIのルーティングと入出力スキーマを実装する。
3. 既存の処理とDBへ接続してAPIテストを実施する。

## 受入条件

HTTPでCRUDができ、存在しないID・不正入力に適切な応答が返る。APIが既存DBを使用する。

既存機能に回帰がないか確認し、必要な移行・変更手順を記録する。

## この段階で残す成果物

- 同じアプリ用リポジトリに加えたコード・設計メモ
- 更新された実行手順
- 正常系・異常系の検証結果
- 技術選定の理由と残課題

次へ：[Stage 04：Web画面の追加](../04-web-interface/README.md)
