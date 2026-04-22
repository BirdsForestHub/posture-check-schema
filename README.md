# posture-check-schema

**担当チーム: Andromeda**

姿勢判定プロジェクト全体で共通利用するデータ構造を定義するリポジトリです。

## 位置付け

このリポジトリは、他の全てのリポジトリが依存する**共通基盤**です。
ここで定義されたスキーマが、extractor / judge / ui 間のデータ受け渡しの契約になります。

依存関係の向き:

```
extractor ─┐
judge   ──┼──> schema
ui    ──┘
samples  ──> schema (ラベル形式の参照)
```

## 提供するもの

- `PoseKeypoints`: 画像から抽出した骨格の関節座標データ
- `PostureJudgement`: 判定結果(良/悪の分類 + 根拠 + 信頼度)
- `JudgementRule`: 判定ルールの定義(judge リポジトリで利用)
- 画像入力の形式定義(ファイル形式、サイズ上限等のバリデーション)

詳細は `src/posture_check_schema/` 配下のコードを参照してください。

## インストール方法

他リポジトリから使う場合:

```bash
pip install git+https://github.com/BirdsForestHub/posture-check-schema.git@v0.1.0
```

将来的に GitHub Packages での配布に切り替える可能性があります。

## 開発

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
ruff check .
pytest
```

## バージョニング方針

セマンティックバージョニングに従います。

- 破壊的変更(既存フィールドの型変更・削除): MAJOR
- 後方互換な機能追加(フィールド追加等): MINOR
- バグ修正のみ: PATCH

Phase 1 期間中は v0.x.y で運用し、Phase 1 完成時に v1.0.0 をリリースします。

**破壊的変更を行う際は、必ず他4リポジトリの担当チームと事前合意してください。**
この合意を省略すると他チームの作業が止まります。

## チーム連絡先

- チーム: Andromeda
- リポジトリ Owner: BirdsForestHub
- Issue で連絡: https://github.com/BirdsForestHub/posture-check-schema/issues

## ライセンス

MIT License. 詳細は [LICENSE](./LICENSE) を参照。
