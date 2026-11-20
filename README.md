# SNS Research Hub

Instagramを中心としたSNS市場リサーチ体制。Claude Codeのサブエージェント、コマンド、定期実行で動く。

## 使い方
| やりたいこと | コマンド |
|---|---|
| 今朝の短報を見る | `/daily-brief` |
| 週次レポートを作る | `/weekly-report` |
| 新しい案件をリサーチする | `/project-research 冬の新商品を20代女性に認知させたい。12月中旬開始` |
| 予測の答え合わせ | `/check-predictions` |

## 定期実行
- 平日 7:40（日本時間）：`/daily-brief`
- 月曜 7:40（日本時間）：`/daily-brief` の代わりに `/weekly-report`

結果は `reports/` にコミットされ、スマホに通知される。

詳しいルールは [CLAUDE.md](CLAUDE.md) を参照。
