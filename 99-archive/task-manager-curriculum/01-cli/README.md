# Stage 01：CLIタスク管理

[実践カリキュラム](../README.md) / [共通アプリケーション仕様](../application-spec.md)

> 段階の設計概要。詳細な講義・演習・解答は作成予定。

## 開始条件

エディタ、Python、Gitを準備し、学習者自身のアプリ用リポジトリを作る。

## 今回の目標

タスクの追加・一覧・完了・削除を端末から行えるようにする。

タスクID、タイトル、状態を持つメモリ上のモデルを作成し、入力が不正なら理由を表示する。

## 学習する技術

Python・基本文法・データ構造・Git

- [programming](../../../02-fundamentals/programming/README.md)
- [data-structures](../../../02-fundamentals/data-structures/README.md)
- [python](../../../04-backend/python/README.md)
- [git](../../../08-software-engineering/git/README.md)

## 実装の流れ

1. リポジトリを作成し、初期要件と実行手順を書く。
2. タスクモデルと操作関数を作成する。
3. コマンド入力と例外処理を追加し、正常・異常入力を確認する。

## 受入条件

端末操作でCRUD相当の処理が動き、関数単位の検証ができる。終了時のデータ消失はこの段階では仕様。



## この段階で残す成果物

- 同じアプリ用リポジトリに加えたコード・設計メモ
- 更新された実行手順
- 正常系・異常系の検証結果
- 技術選定の理由と残課題

次へ：[Stage 02：データの永続化](../02-persistence/README.md)
