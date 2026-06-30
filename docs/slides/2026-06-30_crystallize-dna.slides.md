---
marp: true
theme: default
paginate: true
header: "AIDD 実践 — 結晶化"
footer: "Step 3: dna.md 作成"
---

<!-- source: docs/practice/2026-06-30_crystallize-dna.md -->

# Step 3: 結晶化（Crystallize）

**dna.draft → dna.md（stable）**

2026-06-30

---

## 結晶化とは

探索で得た **決め事** を正式な DNA に固定するフェーズ。

```
探索ブランチ上で実行 → DNA 更新 → PR → main マージ
```

---

## 今日 stable 化したもの

**dna/layer2/dna.md**（初版）

| セクション | 内容 |
|-----------|------|
| Why | データドリブン、サイロ解消、AI 基盤 |
| 要件 | REQ-GLOBAL, REQ-SCOPE, REQ-OUT |
| 仕様 | **4 Zone 構成** |

---

## 4 Zone（確定）

| Zone | 責務 |
|------|------|
| content-dashboard | ダッシュボード UI |
| data-mart | BQ パイプライン |
| ai-poc | Gemini PoC |
| access-governance | SSO・監査 |

判断記録: **_decisions/001_zone-split-four-zones.md**

---

## draft に残したもの

**dna/layer2/dna.draft.md**

- REQ-GLOBAL-03/04（ガバナンス・利用ログ）
- 非機能要件（NFR）
- 用語集・ステークホルダー詳細
- 技術スタック

→ 次の探索・確認後に evolving → stable へ

---

## backlog（stable にしない）

**_exploration/backlog/v0.8-open-items.md**

11 件の【要確認】

例: 財務 KPI 更新頻度、配信連携、権限詳細…

**未確定は stable に昇格しない** — これが AIDD の重要ルール

---

## ファイル構成（Layer 2）

```
dna/layer2/
├── dna.md          ★ stable（AI はここを優先参照）
├── dna.evolving.md   アーカイブ（dna.md へ移行済）
└── dna.draft.md      探索中・未確定
```

---

## AIDD サイクル

```
Step 1 DNA draft     ✅
Step 2 探索          ✅
Step 3 結晶化        ★ 今日
Step 4 PR → main     ← 次
Step 5 backlog 解消  ← その次
```

---

## 次の一手

1. **git commit** + **PR 作成**
2. main マージ → 探索を `completed/` へ
3. TX 向け確認質問（BL-01〜06）

---

## 参照

- stable: dna/layer2/dna.md
- draft: dna/layer2/dna.draft.md
- ADR: _decisions/001_zone-split-four-zones.md
