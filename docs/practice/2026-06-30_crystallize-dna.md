# 2026-06-30 結晶化 — Layer 2 dna.md 作成

## 概要

探索 `zone-split-dna-maturity` を結晶化し、Layer 2 の **dna.md（stable）** を初めて作成した。

## やったこと

- **dna/layer2/dna.md** 作成 — Why、スコープ IN/OUT、4 Zone 構成
- **ADR-001** — Zone 分割の判断理由・却下案
- **dna.draft.md** — stable 済みセクションを除去、追加要件・NFR のみ保持
- 探索ファイル → `_exploration/pending_sync/`（PR マージ待ち）

## stable に昇格したもの

| 内容 | 根拠 |
|------|------|
| Why（3 項目） | v0.8 §1.1 合意済み |
| REQ-GLOBAL-01/02, REQ-SCOPE-*, REQ-OUT-* | v0.8 §1.2 |
| 4 Zone 構成 | 探索確定 + ユーザー確認 |

## stable に昇格しなかったもの

- REQ-GLOBAL-03/04, NFR, 用語集 → draft に残置
- 【要確認】11 件 → backlog

## 次に試すこと

- git commit + PR 作成
- main マージ後、探索を `completed/` へ
- backlog BL-01〜06 の TX 確認

## 関連

- DNA: dna/layer2/dna.md
- ADR: _decisions/001_zone-split-four-zones.md
- スライド: docs/slides/2026-06-30_crystallize-dna.slides.md
