# 2026-06-30 DNA draft 作成（Step 1）

## 概要

要件定義書 v0.8 を入力として、AIDD の「決め事」である DNA draft（Layer 2 + Layer 3 初版 Zone）を作成した。

## やったこと

1. **docs/requirements/v0.8.md** を解凍・配置（参照元として固定）
2. **dna/layer2/dna.draft.md** を作成 — プロジェクト全体の Why / 要件 / 用語 / 技術スタック / Zone 一覧
3. **dna/zones/content-dashboard/dna.draft.md** を作成 — ダッシュボード Zone の Why / 要件 / 画面概要
4. Marp スライド **docs/slides/2026-06-30_dna-draft-creation.slides.md** を作成

## AIDD で理解すべきポイント（今日）

| 概念 | 今日の体験 |
|------|-----------|
| 要件定義書 vs DNA | v0.8 = 顧客合意の**ソース**、DNA = 開発の**決め事** |
| Layer 2 vs Layer 3 | Layer 2 = 全体、Layer 3 = Zone（content-dashboard） |
| 要件 vs 仕様 vs 設計 | REQ-DASH-* = 要件、SCR-DASH-* = 仕様、Cloud Run = 設計 |
| draft | 初版は `dna.draft.md`。固まったら evolving → stable へ |
| 全部書かない | 4 Zone うち 1 つだけ詳細化。残りは探索 backlog |

## うまくいったこと / いかなかったこと

| 項目 | 結果 | メモ |
|------|------|------|
| v0.8 → Layer 2 取り込み | ○ | スコープ・NFR・用語を抽出 |
| 最初の Zone 選定 | ○ | content-dashboard（利用者価値が明確） |
| 全画面の詳細仕様 | — | 意図的に保留（探索で追加） |

## 次に試すこと

- 探索: 残り Zone（data-mart, ai-poc, access-governance）の分割確定
- 探索: v0.8 の【要確認】一覧化
- 実装: 1 画面 Prototype（skeleton-first）

## 関連

- DNA: dna/layer2/dna.draft.md, dna/zones/content-dashboard/dna.draft.md
- 要件: docs/requirements/v0.8.md
- スライド: docs/slides/2026-06-30_dna-draft-creation.slides.md
