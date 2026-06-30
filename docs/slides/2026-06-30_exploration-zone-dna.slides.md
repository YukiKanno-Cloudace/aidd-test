---
marp: true
theme: default
paginate: true
header: "AIDD 実践 — 探索"
footer: "Step 2: Zone 分割 / DNA 成熟度"
---

<!-- source: docs/practice/2026-06-30_exploration-zone-dna.md -->

# Step 2: 探索

**Zone 分割** と **DNA draft → stable への道筋**

2026-06-30

---

## 今日の目標

1. Zone 分割を **探索で確定**
2. 未確定項目を **backlog** に隔離
3. **dna.draft → dna.evolving** へ第一次昇格
4. **dna.md** への道筋を計画

---

## 探索とは（AIDD）

```
探索 = Git ブランチ + 方針ファイル + 観察記録 + （必要なら）コード変更
```

- ブランチ: `exploration/zone-split-dna-maturity`
- 方針: `_exploration/active/2026-06-30_zone-split-dna-maturity.md`
- 観察: `...log.md`

---

## DNA 成熟度 — draft から dna.md へ

```
探索・結晶化
    ↓
dna.draft.md     … 探索中・未確定を含む
    ↓ セクション単位で昇格
dna.evolving.md  … だいたい固まった ★ 今日ここ（Layer 2 一部）
    ↓ レビュー・PR 後
dna.md           … stable（最終目標）
```

**一気に全部 dna.md にしない**

---

## Zone 分割 — 3 案比較

| 案 | 構成 | 判定 |
|----|------|------|
| **A** | dashboard / data-mart / ai-poc / access | **採用** |
| B | dashboard+access / data-mart / ai-poc | 見送り |
| C | + infra 独立 | 見送り |

**理由**: v0.8 §3.2, §3.4, §4 の章境界と一致

---

## 確定した 4 Zone

| Zone | 責務 |
|------|------|
| content-dashboard | ダッシュボード UI |
| data-mart | BQ パイプライン・マート |
| ai-poc | Gemini / AI 分析 PoC |
| access-governance | SSO・RBAC・利用ログ |

各 Zone に `dna.draft.md`（骨格または詳細）

---

## 未確定は stable に昇格しない

v0.8 の【要確認】11 件 →

`_exploration/backlog/v0.8-open-items.md`

例: 財務会計 KPI 更新頻度、配信連携、権限詳細…

**DNA stable に書くと後で取り消せない → backlog で管理**

---

## 第一次昇格 — dna.evolving.md

**dna/layer2/dna.evolving.md** に移したもの:

- Why（3 項目）
- スコープ IN/OUT（REQ-GLOBAL, REQ-SCOPE, REQ-OUT）

**まだ draft に残すもの**: NFR 詳細、Zone 詳細、技術選定

---

## 昇格計画（Layer 2）

| セクション | 現在地 | 次 |
|-----------|--------|-----|
| Why・スコープ | evolving | **dna.md**（結晶化時） |
| 用語・NFR | draft | evolving（要確認後） |
| 技術スタック | draft | evolving（実装探索後） |

---

## AIDD サイクル上の位置

```
Step 1 DNA draft 作成     ✅
Step 2 探索（Zone・成熟度） ★ 今日
Step 3 結晶化 → dna.md   ← 次
Step 4 実装 Prototype
```

---

## 次の一手

1. **確認**: 4 Zone で問題ないか
2. **/crystallize**: evolving → `dna/layer2/dna.md`
3. backlog 高優先度（BL-01〜06）の TX 確認

---

## 参照

- 探索: `_exploration/active/2026-06-30_zone-split-dna-maturity.md`
- backlog: `_exploration/backlog/v0.8-open-items.md`
- DNA: dna/layer2/dna.evolving.md
