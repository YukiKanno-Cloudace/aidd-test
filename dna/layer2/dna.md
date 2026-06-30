# Layer 2 DNA - コンテンツ収支ダッシュボード（TX）

## 継承

- [Layer 1: 不変原則](../layer1.rules.yaml)

## 概要

プロジェクト全体に影響する決め事（stable）。Zone 固有の詳細は `dna/zones/{zone}/` を参照。

**参照元（要件定義書）**: [docs/requirements/v0.8.md](../../docs/requirements/v0.8.md)

**探索中・未確定**: [dna.draft.md](./dna.draft.md) / [_exploration/backlog/v0.8-open-items.md](../../_exploration/backlog/v0.8-open-items.md)

---

## 業務価値（Why）

### データドリブンな意思決定の実現

テレビ東京の全社 DX 方針（VISION2035）に基づき、散在する業務データを GCP 上に統合し、経営層・現場管理者が状況把握と意思決定を迅速に行える環境をつくる。

### サイロ解消とガバナンス確立

ASNA・営放等に分断されたデータを横断分析可能にし、指標定義・命名規則を統一して解釈のぶれと属人化を減らす。

### AI 活用基盤への第一歩

第一弾としてダッシュボードとデータ基盤を構築し、将来の Gemini 連携（PoC）を見据えた AI Ready な土台を整える。

---

## 要件（What）

### プロジェクト目的

| ID            | 要件 |
| ------------- | ---- |
| REQ-GLOBAL-01 | 主要データソース（ASNA、営放等）のデータを BigQuery 上で統合し、コンテンツ収支の分析が可能であること |
| REQ-GLOBAL-02 | 経営層およびコンテンツ収支に係る現場管理者（M1/M2 級想定）が、ダッシュボード上で KPI を多角的に把握できること |

### スコープ（STEP0/1・弊社対応範囲）

| ID            | 要件 |
| ------------- | ---- |
| REQ-SCOPE-01  | データ加工・処理パイプライン、データマート、ダッシュボードアプリ、GCP IaC（Terraform）を構築すること |
| REQ-SCOPE-02  | Gemini 連携および AI 分析・レコメンド（PoC）の要件は Zone `ai-poc` で管理すること |
| REQ-SCOPE-03  | 各データソースから BigQuery までの転送（Reckoner 運用）は顧客（TX）対応とし、本プロジェクトの実装スコープ外とすること |

### 非目的（スコープ外）

| ID            | 要件 |
| ------------- | ---- |
| REQ-OUT-01    | AI/ML の本格実装（PoC 対象外の高度な予測モデル・自動化）は対象外とすること |
| REQ-OUT-02    | Reckoner の導入・設定・運用、Salesforce 連携、本番リリース後の継続運用保守は対象外とすること |

---

## 仕様（Spec）

### Zone 構成（2026-06-30 結晶化確定）

探索 `zone-split-dna-maturity` において 4 Zone 構成を確定。詳細は [ADR-001](../../_decisions/001_zone-split-four-zones.md)。

| Zone               | 責務 | Layer 3 |
| ------------------ | ---- | ------- |
| `content-dashboard` | ダッシュボード Web アプリ（Cloud Run） | [zones/content-dashboard/dna.draft.md](../zones/content-dashboard/dna.draft.md) |
| `data-mart`        | BQ DTS、Raw→DWH→Mart、データ品質 | [zones/data-mart/dna.draft.md](../zones/data-mart/dna.draft.md) |
| `ai-poc`           | Gemini / 4 象限 / AI コンシェルジュ | [zones/ai-poc/dna.draft.md](../zones/ai-poc/dna.draft.md) |
| `access-governance` | SSO、RBAC、利用ログ、監査 | [zones/access-governance/dna.draft.md](../zones/access-governance/dna.draft.md) |

---

## 関連ドキュメント

- [要件定義書 v0.8](../../docs/requirements/v0.8.md)
- [docs/DNA.md](../../docs/DNA.md)
- Layer 2 draft（探索中）: [dna.draft.md](./dna.draft.md)

---

## 更新履歴

- 2026-06-30: 結晶化（exploration/zone-split-dna-maturity）。Why・スコープ・Zone 構成を stable 化
