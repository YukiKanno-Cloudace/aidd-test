# 観察記録: Zone 分割と DNA 成熟度

## 2026-06-30

### 観察
- ユーザー目標: 探索を経て `dna.draft.md` → `dna.md`（stable）まで進めたい
- 探索ブランチ `exploration/zone-split-dna-maturity` を作成

### Zone 分割探索
- 3 案比較 → **案 A（4 Zone）採用**
- 理由: v0.8 §3.2（CA/T X 分担）、§4（AI PoC）、§3.4（権限）の章境界と一致

### DNA 成熟度
- **一気に draft → dna.md はしない**（DNA.md: 個別セクションごとに昇格）
- Why・スコープを **dna.evolving.md** へ第一次昇格
- 【要確認】11 件を `_exploration/backlog/v0.8-open-items.md` に隔離（stable 昇格禁止）

### 成果物
- Layer 3 骨格: data-mart, ai-poc, access-governance の dna.draft.md
- Layer 2 昇格計画表を dna.draft.md に追記

### 次のアクション（結晶化後）
1. PR 作成 → main マージ
2. 探索ファイルを `completed/` へ移動
3. backlog 高優先度（BL-01〜06）の TX 確認

### 2026-06-30 結晶化
- **dna/layer2/dna.md** 作成（Why・スコープ・Zone 構成）
- **ADR-001** Zone 4 分割を記録
- dna.draft.md から stable 済みセクションを除去（重複回避）
- 探索ファイルを `pending_sync/` へ（マージ待ち）
