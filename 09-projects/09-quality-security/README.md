# Stage 09：テスト・セキュリティ・設計改善

[実践カリキュラム](../README.md) / [共通仕様](../application-spec.md)

> 段階の設計概要。講義・演習・解答は作成予定。

## 開始条件

[前段階：フロントエンドフレームワーク：Next.js](../08-frontend-framework/README.md) の成果物と導線が確認できること。

## 今回の目標

蓄積したデモとブログの品質・安全性を見直し、回帰テストと公開前の検証を整える。

## 学習技術

単体・結合・E2E・脆弱性対策・責務分離

- [testing](../../08-software-engineering/testing/README.md)
- [architecture](../../08-software-engineering/architecture/README.md)
- [web-security](../../07-security/web-security/README.md)
- [secure-development](../../07-security/secure-development/README.md)

## 実践ステップ

1. 要件とテスト観点の対応表を作る。
2. テスト環境でAPI・DB・画面を検証する。
3. 管理権限、入力検証、依存関係、秘密情報の扱いを点検する。
4. 必要なリファクタリングを行い導線の回帰を確認する。

## 受入条件

公開記事と下書きの境界・管理者の権限・入力検証をテストで確認し、主要導線とデモが壊れていないことを検証できる。

## 残す成果物

- 今回のソースコードと再現手順
- ポートフォリオの制作物カードまたはサイトの機能変更
- 正常系・異常系と以前からある導線の検証結果
- 学んだ内容、選択理由、改善点（学習記事やREADME）

次へ：[Stage 10：インフラ構築・公開](../10-deployment/README.md)
