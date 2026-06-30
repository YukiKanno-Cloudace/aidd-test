# Layer 3 DNA - access-governance

## 継承

- [Layer 1: 不変原則](../../layer1.rules.yaml)
- Layer 2: [dna/layer2/dna.md](../../layer2/dna.md) / [dna.draft.md](../../layer2/dna.draft.md)

## Zone識別

| 項目            | 値 |
| ------------- | --- |
| mode          | directory |
| primary_label | access-governance |
| scope         | 認証（GWS SSO）、認可（RBAC）、利用ログ・監査（v0.8 §3.4, §6.3） |

## 業務価値（Why）

### セキュアなデータアクセス

部門・役職に応じた閲覧制限により、機密性を保ちつつ分析を可能にする。

### 説明責任と監査

「誰が・いつ・何を見たか」を記録し、コンプライアンスと運用トレースを可能にする。

## 要件（What）【draft — 探索で詳細化】

| ID            | 要件 |
| ------------- | ---- |
| REQ-ACC-01    | Google Workspace（OAuth 2.0）による SSO で認証すること |
| REQ-ACC-02    | ロールベースで閲覧範囲を制御すること |
| REQ-ACC-03    | ダッシュボード利用ログ（誰が・いつ・何を）を取得すること |

## 未確定（backlog）

- BL-05, BL-06, BL-09 → [_exploration/backlog/v0.8-open-items.md](../../../_exploration/backlog/v0.8-open-items.md)

## 更新履歴

- 2026-06-30: 探索により Zone 骨格作成（zone-split-dna-maturity）
