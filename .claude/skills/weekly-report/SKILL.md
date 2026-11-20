---
name: weekly-report
description: 週次のInstagram市場レポートを作る。伸びているもの、衰えているもの、市場の変化、次に来るものの予測、企画案5本をまとめ reports/weekly に保存する。「週次レポート」「今週のまとめ」で使う。
---

# /weekly-report — 週次の深掘りレポート

目的：月曜の朝に読んで、その週の企画会議と投稿計画にそのまま使える。

## 手順
1. ISO週番号（例：2026-W47）を確認する。`reports/weekly/<週>.md` が既にあれば終了する。
2. 先週分の `reports/daily/` と `knowledge/trend-ledger.md`、`knowledge/predictions.md` を読む。
3. まず `/check-predictions` の手順を実行して、期限が来た予測の答え合わせをする。
4. **並列で**サブエージェントを呼ぶ：
   - `trend-scout`：直近7日のトレンドを最大10件（段階の変化に注目）
   - `market-analyst`：直近7日の市場、プラットフォームの変化
   - `competitor-analyst`：`knowledge/projects/` に進行中の案件があれば、その競合の最近の動き（なければ「企業アカウントの好事例」を3件）
5. 結果をまとめて `forecaster` に渡し、**次に来るもの3件**を予測させる（predictions.md に記録される）。
6. すべてを `content-planner` に渡し、**今週の企画5本**と週間の投稿カレンダー案を作らせる。
7. `templates/weekly-report.md` の型でレポートにまとめる。
8. `fact-checker` で全体をチェックする。
9. トレンド台帳の段階を更新する（7日以上言及がない「ピーク」は「衰退」候補にする）。
10. `reports/weekly/<週>.md` に保存し、定期実行の場合はコミットしてpushする（`report: weekly <週>`）。

## 最後の返答（通知に出る）
```
📊 <週> 週次レポート
📈 伸びている：<1行>
📉 衰えている：<1行>
🔮 次に来る：<1行>
🎬 今週の一押し企画：<1行>
🎯 予測の答え合わせ：<N件中M件的中>
```
