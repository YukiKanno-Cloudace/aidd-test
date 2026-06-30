---
marp: true
theme: default
paginate: true
header: "AIDD 実践 — DNA draft 作成"
footer: "コンテンツ収支ダッシュボード / aidd-test"
---

<!-- source: docs/practice/2026-06-30_dna-draft-creation.md -->

# Step 1: DNA draft 作成

**2026-06-30** — AIDD 初回実践

要件定義書 v0.8 → DNA への取り込み

---

## 背景：何から始めたか

- プロジェクト: **コンテンツ収支ダッシュボード**（テレビ東京）
- 入力: **要件定義書 v0.8**（準委任・要件定義フェーズ成果物）
- 疑問: 「AIDD では要件が最初？」→ **Yes（DNA に落とすことが最初の開発作業）**

---

## AIDD の「3 層 DNA」

```
Layer 1  layer1.rules.yaml     … 不変原則（観測・境界・可逆性等）
Layer 2  dna/layer2/dna.draft  … プロジェクト全体の決め事
Layer 3  dna/zones/{zone}/      … Zone（機能域）ごとの決め事
```

**成熟度**: draft → evolving → stable（今は **draft**）

---

## 要件定義書と DNA の関係

|  | 要件定義書 v0.8 | DNA |
|--|----------------|-----|
| 役割 | 顧客合意のソース | 開発中の「決め事」 |
| 場所 | docs/requirements/ | dna/ |
| 更新 | 版管理（v0.8, v0.9…） | 探索のたびに draft 更新 |

**v0.8 を丸コピーしない** — 必要な部分だけ蒸留する

---

## 今日やったこと（1/3）Layer 2 作成

**dna/layer2/dna.draft.md** に書いたもの:

- **Why**: データドリブン意思決定、サイロ解消、AI 基盤
- **REQ-GLOBAL**: 目的・スコープ・非機能（2秒/5秒、200人、SSO）
- **用語集**: DWH、データマート、IP、ASNA、営放
- **Zone 一覧**: 4 分割案（1 つだけ詳細化）

---

## 今日やったこと（2/3）Layer 3 初版 Zone

**なぜ `content-dashboard` を最初？**

- 利用シナリオの多くが「画面で見る」体験
- 利用者（経営層・管理者）への価値が伝わりやすい

**dna/zones/content-dashboard/dna.draft.md**:

- REQ-DASH-01〜05（IP収支、ドリルダウン、表記統一…）
- 画面 SCR-DASH-01〜05（概要のみ）

---

## 今日やったこと（3/3）意図的に書かなかったもの

- 全 10 シナリオの UC 詳細
- 番組編成シミュレータ → `ai-poc` Zone 候補
- BQ テーブル設計 → `data-mart` Zone 候補
- v0.8 の【要確認】→ **探索 backlog**

**AIDD の重力**: 最初から全部決められない → draft で十分

---

## 要件・仕様・設計の分け方（例）

| 区分 | 例 |
|------|-----|
| **要件 What** | 「IP 別収支を確認できる」 |
| **仕様 Spec** | 「SCR-DASH-02 経営レポート画面」 |
| **設計 How** | 「Cloud Run でホスト」 |

---

## Zone 分割案（探索予定）

| Zone | 責務 | DNA |
|------|------|-----|
| content-dashboard | ダッシュボード UI | ✅ 今回作成 |
| data-mart | BQ パイプライン・マート | 未作成 |
| ai-poc | Gemini / AI 分析 | 未作成 |
| access-governance | 認証・利用ログ | 未作成 |

---

## AIDD サイクル上の位置

```
① 要件の発見 ──→ ② 決め事（DNA）──→ ③ 実装 ──→ ④ フィードバック
     v0.8 あり         ★ 今日ここ           未着手
```

次: **探索**（Zone 確定 / 【要確認】）→ **Prototype**

---

## 気づき（3 点）

1. **v0.8 はソース、DNA は living document** — 役割を分けると迷わない
2. **Layer 2 と Layer 3 を分ける** — 全体と Zone で重複を避ける
3. **draft は「全部」じゃない** — 1 Zone + 探索 backlog で OK

---

## 次の一手

1. 残り 3 Zone の DNA draft を作るか、探索で分割確定
2. v0.8 【要確認】を `_exploration/backlog` に一覧化
3. content-dashboard の 1 画面 Prototype（skeleton-first）

---

## 参照

- 要件: docs/requirements/v0.8.md
- Layer 2: dna/layer2/dna.draft.md
- Layer 3: dna/zones/content-dashboard/dna.draft.md
- 実践ログ: docs/practice/2026-06-30_dna-draft-creation.md
