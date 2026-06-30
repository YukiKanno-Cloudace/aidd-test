# 2026-06-30 探索 — Zone 分割と DNA 成熟度

## 概要

探索ブランチ上で Zone 分割を確定し、DNA を draft → evolving へ第一次昇格。stable（dna.md）への道筋を計画した。

## やったこと

- 探索ブランチ `exploration/zone-split-dna-maturity` 作成
- Zone 3 案比較 → **4 Zone 採用**
- v0.8 未確定 11 件を `_exploration/backlog/v0.8-open-items.md` へ
- **dna/layer2/dna.evolving.md** 作成（Why・スコープを第一次昇格）
- Layer 3 骨格: data-mart, ai-poc, access-governance

## AIDD で理解すべきポイント

| 概念 | 今日の体験 |
|------|-----------|
| 探索 = ブランチ + ファイル | `_exploration/active/` に方針・観察記録 |
| draft → dna.md は一気にしない | evolving を経由、セクション単位 |
| 未確定は stable に昇格しない | backlog に隔離 |
| 結晶化 | 次: evolving → dna.md + PR |

## 次に試すこと

- 人間確認: 4 Zone で OK か
- /crystallize で dna.md へ昇格
- BL-01〜06 の TX 向け確認質問

## 関連

- 探索: `_exploration/active/2026-06-30_zone-split-dna-maturity.md`
- DNA: dna/layer2/dna.evolving.md, dna/layer2/dna.draft.md
- スライド: docs/slides/2026-06-30_exploration-zone-dna.slides.md
