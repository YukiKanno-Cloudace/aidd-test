# Layer 3 DNA - data-mart

## 継承

- [Layer 1: 不変原則](../../layer1.rules.yaml)
- Layer 2: [dna/layer2/dna.md](../../layer2/dna.md) / [dna.draft.md](../../layer2/dna.draft.md)

## Zone識別

| 項目            | 値 |
| ------------- | --- |
| mode          | directory |
| primary_label | data-mart |
| scope         | BigQuery 上のデータ加工・DWH・データマート設計・構築（BQ DTS） |

## 業務価値（Why）

### 分析可能なデータの供給

ダッシュボードおよび AI PoC が参照する **整形済み指標データ** を安定供給する。

### データ品質とガバナンス

命名規則・品質基準に沿ったマートを維持し、指標の解釈を統一する。

## 要件（What）【draft — 探索で詳細化】

| ID            | 要件 |
| ------------- | ---- |
| REQ-MART-01   | ASNA・営放等のデータが日次でマートに反映されること |
| REQ-MART-02   | コンテンツ収支・管理会計等のマートが v0.8 §3.2 の定義に沿うこと |
| REQ-MART-03   | 欠損・重複・マスタ不整合が v0.8 §6.5 の方針で処理されること |

## 未確定（backlog）

- BL-01, BL-02, BL-03, BL-10 → [_exploration/backlog/v0.8-open-items.md](../../../_exploration/backlog/v0.8-open-items.md)

## 更新履歴

- 2026-06-30: 探索により Zone 骨格作成（zone-split-dna-maturity）
