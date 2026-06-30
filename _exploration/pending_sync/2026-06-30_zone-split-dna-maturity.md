# 探索: Zone 分割と DNA 成熟度（draft → stable）

## ブランチ
exploration/zone-split-dna-maturity

## 日付
2026-06-30

## 背景・きっかけ
- Layer 2 / Layer 3（content-dashboard）の `dna.draft.md` を作成済み
- ユーザー目標: **探索を経て `dna.draft.md` → `dna.md`（stable）まで進めたい**
- v0.8 には【要確認】・方針（案）が残っており、全部を stable に昇格できない

## 目的
1. **Zone 分割案**を比較し、4 Zone 構成を確定（または修正）する
2. v0.8 の **未確定項目**を探索 backlog として一覧化する
3. **DNA 成熟度の昇格計画**を作り、何をいつ `dna.md` に移すか合意する
4. 確定した Zone について Layer 3 `dna.draft.md` の骨格を用意する

## 仮説
- 仮説1: Layer 2 の **Why / スコープ / 非目的** は v0.8 合意済みのため、最初に `dna.md` へ昇格可能
- 仮説2: 4 Zone（dashboard / data-mart / ai-poc / access-governance）分割は v0.8 の責務境界と整合する
- 仮説3: 【要確認】項目は stable に昇格せず、draft または `_exploration/backlog` に残す

## 戦略
1. Zone 分割 3 案を比較表にまとめる
2. v0.8 から未確定項目を抽出 → `_exploration/backlog/`
3. 昇格計画表を Layer 2 DNA に追記
4. 確定 Zone の Layer 3 draft 骨格を作成
5. 結晶化（/crystallize）で stable 部分を `dna.md` へ移行

## 成功条件
- Zone 一覧と各 Zone の scope が DNA で説明可能
- 未確定項目が backlog にあり、stable 昇格対象と非対象が区別されている
- 昇格計画（draft → evolving → stable）が文書化されている

## 非目的
- 実装・Prototype（次探索）
- v0.8 自体の改訂（顧客合意は別プロセス）

## 次のアクション
- [x] Zone 比較結果を DNA に反映
- [x] backlog ファイル作成
- [x] 残り 3 Zone の dna.draft.md 骨格作成
- [x] 結晶化で Layer 2 の stable 部分を `dna.md` へ（2026-06-30）
- [ ] PR 作成 → main マージ → 探索ファイルを `completed/` へ
