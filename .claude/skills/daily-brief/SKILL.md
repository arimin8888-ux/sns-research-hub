---
name: daily-brief
description: 毎朝のInstagramトレンド短報を作る。直近24〜72時間の新しい動きを3分で読める形にまとめ、reports/daily に保存する。「今日の短報」「朝のブリーフ」「デイリー」で使う。
---

# /daily-brief — 毎朝の短報

目的：出勤前の3分で「今日知っておくべきこと」と「今日使えるネタ」がわかる。

## 手順
1. 今日の日付（日本時間）を確認する。`reports/daily/<日付>.md` が既にあれば上書きせずに終了する。
2. `knowledge/trend-ledger.md` と直近の `reports/daily/` を2〜3日分読み、重複を避ける。
3. **並列で**サブエージェントを呼ぶ：
   - `trend-scout`：直近72時間の新しいトレンドを最大5件
   - `market-analyst`：直近72時間のInstagram/Metaの公式発表、仕様変更（なければ「なし」）
4. 結果から重要な3件を選び、`templates/daily-brief.md` の型で書く。
5. `fact-checker` に出典と鮮度だけ確認させる（短報なので軽く）。
6. 新しいトレンドを `knowledge/trend-ledger.md` に追記、または既存項目の段階を更新する。
7. `reports/daily/<日付>.md` に保存する。
8. 定期実行の場合はコミットしてpushする（`report: daily <日付>`）。

## 最後の返答（通知に出る）
```
📱 <日付> Instagram短報
1. <一番重要なこと>
2. <2番目>
3. <3番目>
💡 今日のネタ：<一言>
```
