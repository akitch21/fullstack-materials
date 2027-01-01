# Stage 04：バックエンド基礎：HTTPとAPI

[実践カリキュラム](../README.md) / [共通仕様](../application-spec.md)

> 段階の設計概要。講義・演習・解答は作成予定。

## 開始条件

[前段階：React：コンポーネント型アプリを追加](../03-react-app/README.md) の成果物と導線が確認できること。

## 今回の目標

メモ管理等を題材に、メモリ上のデータを保持する小さなローカルHTTP APIと、APIを呼ぶブラウザ画面を作る。

## 学習技術

Python・HTTP・JSON・クライアントとサーバー

- [python](../../04-backend/python/README.md)
- [networking](../../06-infrastructure/networking/README.md)
- [api-design](../../04-backend/api-design/README.md)

## 実践ステップ

1. HTTP通信とJSONの流れを開発者ツールで観察する。
2. Pythonの標準ライブラリなどで学習用の小規模なローカルAPIを作る。
3. JavaScriptのfetchで呼び出す画面を追加し、通信エラーも扱う。
4. ポートフォリオにデモと説明を追加する。本段階のサーバーは開発用とし公開しない。

## 受入条件

画面からAPIを呼んでデータを読み書きでき、リクエスト・レスポンスと異常系を説明できる。ポートフォリオからデモの入口へ移動できる。

## 残す成果物

- 今回のソースコードと再現手順
- ポートフォリオの制作物カードまたはサイトの機能変更
- 正常系・異常系と以前からある導線の検証結果
- 学んだ内容、選択理由、改善点（学習記事やREADME）

次へ：[Stage 05：バックエンドフレームワーク：FastAPI](../05-backend-framework/README.md)
