# Stage 08：コンテナ化とデプロイ

[実践カリキュラム](../README.md) / [共通アプリケーション仕様](../application-spec.md)

> 段階の設計概要。詳細な講義・演習・解答は作成予定。

## 開始条件

[Stage 07：テストと品質保証](../07-testing/README.md) の成果物と受入条件を満たしていること。同じリポジトリを使用する。

## 今回の目標

同じアプリを再現性のある実行環境にまとめ、公開可能な構成にする。

フロントエンド、API、DBの起動を整理し、検証済みのアプリを選定したクラウド環境へ公開する。

## 学習する技術

Docker・Compose・クラウド・TLS・秘密情報管理

- [docker](../../../06-infrastructure/docker/README.md)
- [cloud-aws](../../../06-infrastructure/cloud-aws/README.md)
- [networking](../../../06-infrastructure/networking/README.md)
- [secure-development](../../../07-security/secure-development/README.md)

## 実装の流れ

1. DockerfileとCompose構成を作る。
2. データ永続化・環境変数・ヘルスチェックを確認する。
3. クラウドの構成、費用、権限、バックアップ方針を比較する。
4. テストが通った状態でデプロイし、接続と復旧手順を確認する。

## 受入条件

READMEに沿って起動できる。テスト・権限・秘密情報・TLS・費用の確認が済んだ環境で公開でき、DBは不要に外部公開しない。

既存機能に回帰がないか確認し、必要な移行・変更手順を記録する。

## この段階で残す成果物

- 同じアプリ用リポジトリに加えたコード・設計メモ
- 更新された実行手順
- 正常系・異常系の検証結果
- 技術選定の理由と残課題

次へ：[Stage 09：運用・継続改善](../09-operations/README.md)
