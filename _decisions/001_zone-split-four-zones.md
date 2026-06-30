# ADR-001: Layer 3 を 4 Zone に分割する

## ステータス

Accepted（2026-06-30）

## 背景

コンテンツ収支ダッシュボード PJ は DWH・ダッシュボード・AI PoC・認証/監査など複数の責務を含む。Layer 3 DNA をどう分割するか探索が必要だった。

## 決定

以下 **4 Zone** で Bounded Context を分ける。

| Zone | 責務 |
|------|------|
| content-dashboard | ダッシュボード Web アプリ |
| data-mart | BigQuery パイプライン・データマート |
| ai-poc | Gemini 連携 PoC（v0.8 §4） |
| access-governance | SSO、RBAC、利用ログ |

## 理由

- v0.8 の章構成（§3.2 処理レイヤ、§3.4 権限、§4 AI PoC）と責務境界が一致する
- CA/TX 分担（Reckoner vs BQ DTS）が data-mart に閉じる
- ダッシュボード UI と認可の関心を分離できる（案 B を見送った理由）

## 却下した代替案

| 案 | 内容 | 却下理由 |
|----|------|---------|
| B | dashboard+access を統合 | 認可・監査の変更が UI リリースと結合しやすい |
| C | Terraform を独立 Zone | 初版は過分割。IaC は Layer 2 で横断管理で足りる |

## 影響

- 各 Zone に `dna/zones/{name}/dna.draft.md` を配置（content-dashboard は詳細、他は骨格）
- 【要確認】項目は Zone ごとに `_exploration/backlog/` で管理

## 関連

- 探索: `_exploration/pending_sync/2026-06-30_zone-split-dna-maturity.md`
- DNA: `dna/layer2/dna.md` Zone 構成セクション
