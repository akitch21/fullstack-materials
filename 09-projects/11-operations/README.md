# Stage 11：CI/CD・運用・継続改善

[実践カリキュラム](../README.md) / [共通仕様](../application-spec.md)

> 段階の設計概要。講義・演習・解答は作成予定。

## 開始条件

[前段階：インフラ構築・公開](../10-deployment/README.md) の成果物と導線が確認できること。

## 今回の目標

ブログで学習記録を継続公開し、新しい制作物が安全に追加できる更新フローを整備する。

## 学習技術

GitHub Actions・ログ・監視・バックアップ・性能

- [ci-cd](../../06-infrastructure/ci-cd/README.md)
- [observability](../../06-infrastructure/observability/README.md)
- [performance](../../05-database/performance/README.md)
- [team-development](../../08-software-engineering/team-development/README.md)

## 実践ステップ

1. CIでテストとビルドを実行する。
2. 公開手順・ロールバック・リンクチェックを整備する。
3. ログ・監視・バックアップと復元を検証する。
4. ブログで学んだこと・作ったもの・改善理由をまとめる。

## 受入条件

変更を自動テストし、記事・デモを更新できる。ログ・監視で故障を検知し、バックアップ復元を検証できる。

## 残す成果物

- 今回のソースコードと再現手順
- ポートフォリオの制作物カードまたはサイトの機能変更
- 正常系・異常系と以前からある導線の検証結果
- 学んだ内容、選択理由、改善点（学習記事やREADME）

本編完了：共通仕様と公開・運用の到達基準を確認し、今後の制作物追加や改善を続ける。
