# プロジェクト共通コンテキスト

このファイルは Claude Code がリポジトリ作業時に参照する共通コンテキストです。
各リポジトリの `CLAUDE.md` の冒頭にこのセクションを含めてください。

## プロジェクト概要

BirdsForestHub Organization で進行中の `posture-check-demo` プロジェクトです。
静止画から座り姿勢の良し悪しを判定する Web アプリを、5チーム分担で開発します。

主目的は GitHub Organization と Claude Team プランの運用習得であり、
技術的な新規性ではなく、**チーム開発のプロセスを一通り経験すること**が重要です。

## 全リポジトリ共通ルール

### セキュリティ

- 画像ファイル(`.jpg`, `.png` 等)は samples リポジトリ以外にコミットしない
- `.env` や秘密情報をコミットしない
- 依存ライブラリは requirements.txt / pyproject.toml でバージョン pin する
- 新規依存を追加する際は、ライセンスと直近のメンテナンス状況を確認する

### 倫理

- 判定ロジックやメッセージで、特定の体型・障害・属性を否定的に扱わない
- 「悪い姿勢」と判定する際も、医学的助言ではないことを明示する文脈を保つ
- 実在の第三者が写った画像は扱わない

### Python利用時の規約

#### パッケージ追加について

- ライブラリ・パッケージを勝手に追加することは禁止
- pipコマンドを直接利用することは禁止
- パッケージ追加が必要な場合はユーザーに確認し、承認を得た上で `uv add <package>` を使用する

#### コーディング時の注意点

- コーディング規約（型ヒント・docstringスタイル・命名規則など）は `pyproject.toml` に定義されているため参照すること
- ツールで自動検出できないルールとして、必要な変数には型ヒントを付けること
- uvで仮想環境を構築してあるので、Pythonスクリプトを実行する場合は`uv run`を利用する
- ファイルパスの操作は `os.path` ではなく `pathlib.Path` を使用する

#### コード品質チェック

- Ruff（lint）: `uv run ruff check src/`
- Ruff（format）: `uv run ruff format src/`
- mypy: `uv run mypy src/`
- コード変更後は必ず上記を実行してエラーがないことを確認する

#### テスト

- テストフレームワークは pytest を使用する
- テストファイルは `src/tests/` ディレクトリに配置し、`test_*.py` の命名規則に従う
- 実行: `uv run pytest`

### Git ワークフロー

- `main` ブランチへの直接 push は禁止(branch protection で設定済)
- 作業は feature ブランチを切って行い、PR 経由でマージ
- PR 作成時は説明に「何を」「なぜ」「どう検証したか」を書く
- commit メッセージは Conventional Commits 形式を推奨(feat:, fix:, docs:, chore: 等)

### リポジトリ間の依存

- `posture-check-schema` が全てのデータ構造を定義する唯一の源
- schema の変更は破壊的影響が大きいため、PR で慎重にレビューする
- 他リポジトリは schema を pip 依存として参照する

## チーム構成

| チーム | リポジトリ |
|---|---|
| Andromeda | posture-check-schema |
| Camellia | posture-check-extractor |
| Dogwood | posture-check-samples (Private) |
| ErigeronAnnuus | posture-check-judge |
| FringedGalax | posture-check-ui |

## 現在のフェーズ

Phase 1: 静止画での座り姿勢判定(2026-04-30 完成目標)

次フェーズ以降で動画対応・ラズパイ連携を想定しているため、
インターフェースは拡張を意識して設計する(ただし過剰な抽象化は避ける)。
