# Layer 3 DNA - ai-poc

## 継承

- [Layer 1: 不変原則](../../layer1.rules.yaml)
- Layer 2: [dna/layer2/dna.md](../../layer2/dna.md) / [dna.draft.md](../../layer2/dna.draft.md)

## Zone識別

| 項目            | 値 |
| ------------- | --- |
| mode          | directory |
| primary_label | ai-poc |
| scope         | Gemini/Vertex AI 連携による分析・レコメンド PoC（v0.8 §4） |

## 業務価値（Why）

### 投資判断の AI 支援

4 象限分析・自然言語コンシェルジュ等で、データに基づく示唆を提供する（本格 ML はスコープ外）。

### 根拠の検証可能性

AI 出力のみを判断根拠とせず、参照データ・算出元と照合可能にする（§4.2）。

## 要件（What）【draft — 探索で詳細化】

| ID            | 要件 |
| ------------- | ---- |
| REQ-AI-01     | 4 象限コンテンツに対し AI 分析コメント・推奨アクションを生成できること |
| REQ-AI-02     | 自然言語で社内データを参照・分析できること（AI コンシェルジュ） |
| REQ-AI-03     | AI 出力は利用者が閲覧可能なデータ範囲に限定されること |

## 未確定（backlog）

- BL-07, BL-08 → [_exploration/backlog/v0.8-open-items.md](../../../_exploration/backlog/v0.8-open-items.md)

## 更新履歴

- 2026-06-30: 探索により Zone 骨格作成（zone-split-dna-maturity）
