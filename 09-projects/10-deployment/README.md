# Stage 10：インフラ構築・公開

[実践カリキュラム](../README.md) / [共通仕様](../application-spec.md)

> 段階の設計概要。講義・演習・解答は作成予定。

## 開始条件

[前段階：テスト・セキュリティ・設計改善](../09-quality-security/README.md) の成果物と導線が確認できること。

## 今回の目標

ブログ・API・DB・制作物を再現可能な構成にまとめ、公開可能な環境へ配置する。

## 学習技術

Docker・クラウド・DNS・TLS

- [docker](../../06-infrastructure/docker/README.md)
- [cloud-aws](../../06-infrastructure/cloud-aws/README.md)
- [networking](../../06-infrastructure/networking/README.md)
- [secure-development](../../07-security/secure-development/README.md)

## 実践ステップ

1. サイトとサービスのホスティング・公開パスを決める。
2. Dockerと環境変数・DBの永続化を整える。
3. クラウドの権限・費用・TLS・バックアップを確認する。
4. テスト済みのサイトと公開対象デモを配置し、リンクを検証する。

## 受入条件

起動手順が再現可能で、公開範囲・TLS・権限・費用を確認できる。ポートフォリオの公開デモは安全性を検証できたものだけとし、未公開作品は説明やローカル実行手順を掲載する。

## 残す成果物

- 今回のソースコードと再現手順
- ポートフォリオの制作物カードまたはサイトの機能変更
- 正常系・異常系と以前からある導線の検証結果
- 学んだ内容、選択理由、改善点（学習記事やREADME）

次へ：[Stage 11：CI/CD・運用・継続改善](../11-operations/README.md)
