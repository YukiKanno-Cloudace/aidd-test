# AI駆動開発プロジェクト — はじめに

このディレクトリは、**クラウドエース社内でAI駆動開発を始めるためのテンプレート**です。迷わず次のステップに進めるよう、最小限の構成と手順だけをまとめています。

**テンプレートの取得**: このテンプレートは [https://github.com/cloud-ace/int-ca-ai-driven-env-template](https://github.com/cloud-ace/int-ca-ai-driven-env-template) で社内公開されています。GitHub でリポジトリページを開き、**Use this template** → **Create a new repository** から自分用の新規リポジトリを作成してください（公開範囲・所属先は社内ルールに従ってください）。CLI の場合は `gh repo create my-project --template cloud-ace/int-ca-ai-driven-env-template` でも作成できます（`--public` / `--private` は用途に合わせて指定）。`git clone` するとテンプレート側のコミット履歴まで複製されるため、**新規プロジェクトの起点にはテンプレートからの作成を推奨**します。

## 1. 最初に読むもの


| 順番    | 読むもの                                                                   | 内容                                     |
| ----- | ---------------------------------------------------------------------- | -------------------------------------- |
| 1     | **この README**                                                          | テンプレートの使い方と最初の一歩                       |
| 2     | [docs/AI駆動開発_社内のエンジニア向けに説明する資料.md](./docs/AI駆動開発_社内のエンジニア向けに説明する資料.md) | 考え方・手順・Cursor の使い方・SLIR 方式まで一冊で完結するガイド |
| 3（任意） | [docs/DNA.md](./docs/DNA.md)                                           | DNA 三層・要件/仕様/設計・成熟度の昇格・Layer 1 原則の深掘り  |


まず **README と実践ガイド（上表 1〜2）** で開始できます。DNA の構造や昇格フローを深く知りたいときは **docs/DNA.md** を参照してください（テンプレート同梱は Layer 1 と、各層ディレクトリ直下の `*.template.md` のみで、成熟度別の本体はコピーで用意する点に注意）。

## 2. フォルダ構成（このテンプレートで入っているもの）

```
.
├── README.md                    ← 今ここ
├── RELEASE_NOTE.md             ← テンプレートの更新履歴
├── .cursor/
│   ├── rules/
│   │   └── project-rules.mdc   ← AI に「dna/ を守る」と伝えるルール
│   └── skills/                 ← 探索・結晶化・ヘルスチェック等の Agent Skill（任意）
├── dna/                       ← DNA（遺伝子情報）
│   ├── layer1.rules.yaml       ← Layer 1: 不変原則（常に同梱）
│   ├── layer2/                 ← Layer 2（layer2.template.md = 雛形／ほかはコピーで作成）
│   └── zones/                  ← Layer 3（layer3.template.md = Zone 雛形／{zone}/ にDNAを配置）
├── docs/                       ← プロジェクト用ドキュメント
│   ├── AI駆動開発_社内のエンジニア向けに説明する資料.md  ← 実践ガイド
│   └── DNA.md                  ← DNA（三層・成熟度・Layer 1）の深掘り
├── src/                        ← ソースコード
└── tests/                      ← テスト
```

- **dna/** … Layer 1 と、**各層のディレクトリ直下のテンプレート**（`dna/layer2/layer2.template.md`、`dna/zones/layer3.template.md`）が同梱されます。Layer 2/3 の本体は、[docs/DNA.md](./docs/DNA.md) の成熟度に従い、それぞれの雛形をコピーして `dna/layer2/`・`dna/zones/{zone}/` に `dna.md` / `dna.evolving.md` / `dna.draft.md` として用意します。探索で分かったことは draft → evolving → stable の順で昇格させます。
- **.cursor/rules/** … Cursor がこのプロジェクトで常に参照するルール。dna 準拠を促します。
- **.cursor/skills/** … [int-ai-driven-development](https://github.com/cloud-ace/int-ai-driven-development) 由来のスキル（exploration / crystallize / health-check / interpretation-review）。利用環境で Agent Skills が有効なら参照されます。
- **docs/** … 社内資料はここに含まれているので、テンプレートをコピーした時点で最新のガイドが手元にあります。

## 3. 開始手順

1. **社内資料を開く**
  [docs/AI駆動開発_社内のエンジニア向けに説明する資料.md](./docs/AI駆動開発_社内のエンジニア向けに説明する資料.md) を開き、「スライド1」から順に目を通してください。概念編・実践編・SLIR・あるべき姿まで一通り載っています。**Cursor で作業を始める前に、スライド13（Cursorのセットアップと主要機能）まで進み、ライセンス・インストール・初期設定を済ませてください。**
2. **Cursor でこのフォルダを開く**
  セットアップが済んだら、このテンプレートのフォルダを Cursor で開いてください。
3. **Layer 2/3 の DNA を用意する（初回）**
  `dna/layer2/layer2.template.md` を `dna/layer2/dna.draft.md`（必要なら `dna.md` / `dna.evolving.md` も）にコピーし、`dna/zones/{自分のZone名}/` を作成して `dna/zones/layer3.template.md` から同様にコピーしてください。
4. **探索の目標を 1 つ決める**
  「今日／今週、何を発見したいか」を決めて、置いた `dna.draft.md` にメモしましょう。Cursor の Chat で `@dna/` を指定して対話を始められます（手順の詳細は資料のスライド14以降）。

以降の具体的な進め方（探索→決め事に落とす→収束→SLIR）は、すべて **[docs/AI駆動開発_社内のエンジニア向けに説明する資料.md](./docs/AI駆動開発_社内のエンジニア向けに説明する資料.md)** に書いてあります。他ファイルを探さず、この 1 本で進められます。

## 4. テンプレートの更新について

- このテンプレートの**更新履歴**は `RELEASE_NOTE.md` にあります。
- 社内の「AI駆動開発_社内のエンジニア向けに説明する資料」が更新された場合、テンプレートを再度コピーするか、`docs/` 内の該当ファイルを差し替えると、最新の説明を反映できます。

## 5. 困ったとき

- **手順や考え方** … [docs/AI駆動開発_社内のエンジニア向けに説明する資料.md](./docs/AI駆動開発_社内のエンジニア向けに説明する資料.md) の該当スライドに戻る。
- **質問・問い合わせ** … 社内の「[AI駆動開発ポータル](https://sites.google.com/cloud-ace.jp/ai-dev-portal)」の窓口までお願いします。

この README と社内資料で開始し、DNA の詳細は [docs/DNA.md](./docs/DNA.md) で補えます。社内エンジニアが迷わず AI 駆動開発を始められる状態にしています。