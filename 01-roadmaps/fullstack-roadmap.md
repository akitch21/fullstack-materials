# フルスタック学習ロードマップ

[ロードマップ一覧](README.md) / [学習ガイド](learning-guide.md)

## ゴール

CLIタスク管理ツールを起点に、チームで利用できるプロジェクト管理サービスを1つのアプリとして設計・実装・運用する。

主ルートはPython → PostgreSQL → FastAPI → TypeScript/React → Docker・クラウド。技術を一度に導入せず、各段階で前のアプリに機能を追加する。

| Stage | 追加する技術 | 段階の到達基準 |
| --- | --- | --- |
| [01 CLIタスク管理](../09-projects/01-cli/README.md) | Python・基本文法・データ構造・Git | 端末操作でCRUD相当の処理が動き、関数単位の検証ができる。終了時のデータ消失はこの段階では仕様。 |
| [02 データの永続化](../09-projects/02-persistence/README.md) | ファイル操作・SQL・PostgreSQL・DB設計 | 再起動後もタスクが残る。DB制約が不正データを拒否し、読み書きエラーが適切に扱われる。 |
| [03 REST APIの実装](../09-projects/03-rest-api/README.md) | HTTP・REST・FastAPI・入力検証 | HTTPでCRUDができ、存在しないID・不正入力に適切な応答が返る。APIが既存DBを使用する。 |
| [04 Web画面の追加](../09-projects/04-web-interface/README.md) | HTML・CSS・JavaScript・TypeScript・React | 画面・API・PostgreSQLのデータが一致し、更新後も正しく表示される。エラー時の状態が分かる。 |
| [05 認証・認可](../09-projects/05-authentication/README.md) | セッションまたはトークン・パスワードハッシュ・権限管理 | ログイン・ログアウトができ、他ユーザーのタスクへ閲覧・更新・削除でアクセスできない。平文パスワードを保存しない。 |
| [06 プロジェクト・チーム管理と設計改善](../09-projects/06-project-management/README.md) | 要件定義・関係DB・責務分離・トランザクション | メンバーが権限のあるプロジェクトのタスクだけを操作できる。別プロジェクトへの情報漏えいがなく、既存の操作も維持される。 |
| [07 テストと品質保証](../09-projects/07-testing/README.md) | 単体・結合・E2E・回帰テスト | 主要な正常系・異常系・権限違反を自動検証できる。隔離されたテストデータから何度でも実行できる。 |
| [08 コンテナ化とデプロイ](../09-projects/08-deployment/README.md) | Docker・Compose・クラウド・TLS・秘密情報管理 | READMEに沿って起動できる。テスト・権限・秘密情報・TLS・費用の確認が済んだ環境で公開でき、DBは不要に外部公開しない。 |
| [09 運用・継続改善](../09-projects/09-operations/README.md) | CI/CD・ログ・監視・バックアップ・性能 | 変更を検証してリリースでき、架空の障害を検知し復旧できる。性能改善の効果を計測し説明できる。 |

## 進行方針

- Stage 01のアプリをStage 09まで継承し、毎段階で動作確認できる成果物を保持する。
- テスト・安全性・Gitは最初から必要な範囲で実践し、Stage 07以降で体系的に強化する。
- 技術別リファレンスは理解に必要なものだけ参照する。別言語・フレームワークは本編完了後の発展とする。
- 最終成果物の目標・対象範囲は[共通アプリケーション仕様](../09-projects/application-spec.md)を参照する。
