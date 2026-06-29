# テンプレート更新履歴（RELEASE_NOTE）

このファイルは、**AI駆動開発プロジェクトテンプレート**の変更履歴を記録します。テンプレートを取得した日時や、どの版をベースにしているかを確認する際に参照してください。

**社内公開リポジトリ**: https://github.com/cloud-ace/int-ca-ai-driven-env-template

---

## 2026-04-09

### DNA 成熟度別ファイルの扱い（テンプレートは雛形のみ同梱）

- **削除**: `dna/layer2/` および `dna/zones/default/` にあった `dna.md` / `dna.evolving.md` / `dna.draft.md`（テンプレートに同梱していたサンプル実体）。
- **残す**: `dna/layer1.rules.yaml`、`dna/layer2/layer2.template.md`、`dna/zones/layer3.template.md`（`dna/templates/` は廃止し、各層ディレクトリ直下に雛形を配置）。
- **プレースホルダ**: `dna/layer2/.gitkeep`、`dna/zones/.gitkeep` でディレクトリ位置だけ維持。利用時は `docs/DNA.md` および README に従い、各層の `*.template.md` から成熟度別ファイルをコピーして配置する。
- **ドキュメント**: `README.md`、`docs/DNA.md`、社内実践ガイド、`.cursor/rules/project-rules.mdc` を「コピーしてから使う」手順に合わせて更新。

### Cursor Agent Skills

- **追加**: `.cursor/skills/`（`exploration` / `crystallize` / `health-check` / `interpretation-review`）。[int-ai-driven-development](https://github.com/cloud-ace/int-ai-driven-development) の `.cursor/skills` を反映。`crystallize/SKILL.md` 内の Layer 3 例の継承パスを本テンプレートの `dna/` 表記に合わせて修正。

---

## 2026-03-10

### DNA構成の見直し（dna 三層構造へ移行）

- **DNA** を `dna/` から **`dna/`** に移行。三層構造（Layer 1 不変原則・Layer 2 技術構造・Layer 3 業務）と成熟度（stable / evolving / draft）に準拠。
- 追加・変更:
  - `dna/layer1.rules.yaml` — Layer 1（Semantic Lint Spec、YAML）
  - `dna/layer2/dna.md`, `dna.evolving.md`, `dna.draft.md` — Layer 2
  - `dna/zones/default/` — Layer 3 サンプル Zone（同様に dna.md / evolving / draft）
  - `dna/templates/` — layer2.template.md, layer3.template.md
- 内容区分は **要件（Requirements）・仕様（Specification）・設計（Design）** の3区分で各 DNA ファイル内に記載。
- 旧 `dna/`（dna.md, requirements/, specifications/, design/）は削除。参照はすべて `dna/` に統一。
- **README.md** と **project-rules.mdc** を `dna/` 表記に更新。

---

## 2026-03-09

### 初版テンプレート作成

- **project-template/sample** としてテンプレートを構成。
- 次のディレクトリ・ファイルを追加:
  - `.cursor/rules/project-rules.mdc` — DNA 準拠のプロジェクトルール
  - `dna/dna.md` — ソフトウェアDNAの全体定義（のちに dna/ へ移行）
  - `dna/requirements/overview.md`, `dna/specifications/`, `dna/design/architecture.md`
  - `docs/` — 社内説明資料の格納先（push-sample-to-env-template.sh 実行時に最新版を反映）
  - `src/`, `tests/` — ソース・テスト用ディレクトリ
- **README.md** — 社内エンジニアが迷わずAI駆動開発を開始できるよう、最初に読むもの・フォルダ構成・開始手順を記載。
- **RELEASE_NOTE.md** — 本ファイル。テンプレートの更新履歴を管理。
- 社内公開先を **https://github.com/cloud-ace/int-ca-ai-driven-env-template** に設定。

---

今後のテンプレート変更時は、日付と変更内容をこの RELEASE_NOTE に追記してください。
