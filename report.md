# Bot report (generated 2026-12-17 01:26 UTC)

## Settings (read from trader.py)
- trading enabled: True; shorting enabled: True; max open positions: 3
- entry needs 2 of 3 checks (EMA 9/21/50, RSI 45-70; short = mirror) plus Gemini confidence 1-6; model gemini-3.6-flash
- Bitcoin 15m (on): alpaca, 15Min candles, stop 2.0% / target 3.0%, size $45, min confidence 3, min hold 30 min, re-entry pause 120 min, signal exit OFF, time stop 48h, 1Hour trend filter, pause 12h after 3 losses, long only
- USD/JPY (on): oanda, M15 candles, ATR stop 2.0x / target 3.0x, size 10000 units, min confidence 2, min hold 90 min, re-entry pause 180 min, signal exit on, long and short
- GBP/USD (on): oanda, M15 candles, ATR stop 2.0x / target 3.0x, size 10000 units, min confidence 2, min hold 90 min, re-entry pause 180 min, signal exit on, long and short
- EUR/USD (on): oanda, M15 candles, ATR stop 2.0x / target 3.0x, size 10000 units, min confidence 2, min hold 90 min, re-entry pause 180 min, signal exit on, long and short
- EUR/GBP (on): oanda, M15 candles, ATR stop 2.0x / target 3.0x, size 10000 units, min confidence 2, min hold 90 min, re-entry pause 180 min, signal exit on, long and short

## Markets (last 24h unless noted)

| market | last run UTC | runs | entries | errors | closed trades (all time) | win % | total % after fees | open |
|---|---|---|---|---|---|---|---|---|
| Bitcoin 15m | 12-17 01:26 | 1436 | 1 | 0 | 17 | 29 | -19.32 | yes |
| USD/JPY | 12-17 01:26 | 1375 | 3 | 0 | 93 | 30 | -1.59 |  |
| GBP/USD | 12-17 01:26 | 1375 | 4 | 0 | 88 | 38 | +0.74 | yes |
| EUR/USD | 12-17 01:26 | 1375 | 3 | 0 | 87 | 38 | +0.03 |  |
| EUR/GBP | 12-17 01:26 | 1375 | 4 | 1 | 82 | 26 | -1.38 | yes |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1 EUR/GBP: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long +2.67%
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long -2.70%
- Bitcoin 15m: long +0.20%
- USD/JPY: long -0.08%
- USD/JPY: short -0.09%
- USD/JPY: long +0.08%
- USD/JPY: long -0.10%
- USD/JPY: long -0.02%
- USD/JPY totals: long 51 trades -0.82%, short 42 trades -0.77%
- GBP/USD: short -0.09%
- GBP/USD: long -0.08%
- GBP/USD: short +0.14%
- GBP/USD: short +0.20%
- GBP/USD: short +0.20%
- GBP/USD totals: long 39 trades -1.28%, short 49 trades +2.01%
- EUR/USD: long +0.19%
- EUR/USD: short +0.13%
- EUR/USD: short +0.12%
- EUR/USD: short +0.18%
- EUR/USD: short -0.11%
- EUR/USD totals: long 41 trades -0.81%, short 46 trades +0.84%
- EUR/GBP: long +0.13%
- EUR/GBP: long -0.11%
- EUR/GBP: long -0.05%
- EUR/GBP: long +0.07%
- EUR/GBP: long -0.05%
- EUR/GBP totals: long 50 trades -1.05%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-17 00:46 UTC AlpacaCrypto: balance 926.62, equity 971.65, free 926.62
- 2026-12-17 01:22 UTC Oanda: balance 655.9731, equity 664.1796, free 50.5746

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-16 16:20,GBP/USD,cover,broker,,1.27384,,,,,filled,closed by broker stop/TP; P/L 14.5500
- 2026-12-16 17:15,EUR/GBP,short,5509,0.83737,0.83734,-0.0036,10000.0,,10000,filled,conf 4
- 2026-12-16 17:28,USD/JPY,buy,5519,162.165,162.222,0.0351,1250.0,,1250,filled,conf 4
- 2026-12-16 18:58,EUR/USD,short,5527,1.0666,1.06643,-0.0159,2500.0,,2500,filled,conf 2
- 2026-12-17 00:30,USD/JPY,sell,5534,162.132,162.127,-0.0031,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-17 00:31,GBP/USD,buy,5542,1.27584,1.27565,-0.0149,1250.0,,1250,filled,conf 3
- 2026-12-17 01:15,EUR/USD,cover,broker,,1.06777,,,,,filled,closed by broker stop/TP; P/L -3.3500
- 2026-12-17 01:26,Bitcoin 15m,buy,aedbf3e8-803c-4ca2-aa28-cec78f7409a2,44633.485,44665.41,0.0715,0.000988323,,45,filled,conf 4

## Recent Gemini decisions
- 2026-12-16 17:15,EUR/GBP,short,short,0.83737,0.00011,0.838051,0.838339,0.838486,36.4,0.000472,3,4,a 0.17% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,Strong downtrend al
- 2026-12-16 17:28,USD/JPY,buy,long,162.165,0.014,162.115,162.0739,162.0335,57.9,0.0815,3,4,+0.15% (take profit) or -0.10% (stop loss); set from recent volatility,Uptrend intact with good alignment; but
- 2026-12-16 18:58,EUR/USD,short,short,1.0666,0.00014,1.067151,1.068234,1.070155,29.9,0.000676,2,2,a 0.19% fall (take profit) or a 0.13% rise (stop loss); set from recent volatility,RSI at 29.9 indicate
- 2026-12-17 00:31,GBP/USD,buy,long,1.27584,0.00018,1.275849,1.275615,1.275988,53.3,0.00059,2,3,+0.14% (take profit) or -0.09% (stop loss); set from recent volatility,Price is capped below EMA50 despite
- 2026-12-17 01:26,Bitcoin 15m,buy,long,44633.49,11.568,44278.624,44028.972,43836.826,74.8,260.491,2,4,+3.00% (take profit) or -2.00% (stop loss),Strong uptrend across EMAs; but overbought RSI suggests 

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-17 01:24 price 44596.34 no_trade 1Hour trend not up
- Bitcoin 15m 12-17 01:25 price 44578.59 no_trade 1Hour trend not up
- Bitcoin 15m 12-17 01:26 price 44633.49 buy conf 4: Strong uptrend across EMAs; but overbought RSI suggests potential temporary pullba
- USD/JPY 12-17 01:24 price 162.083 no_trade re-entry cooldown
- USD/JPY 12-17 01:25 price 162.083 no_trade re-entry cooldown
- USD/JPY 12-17 01:26 price 162.083 no_trade re-entry cooldown
- GBP/USD 12-17 01:24 price 1.27613 holding 0.0%
- GBP/USD 12-17 01:25 price 1.27613 holding 0.0%
- GBP/USD 12-17 01:26 price 1.27613 holding 0.0%
- EUR/USD 12-17 01:24 price 1.06771 no_trade re-entry cooldown
- EUR/USD 12-17 01:25 price 1.06771 no_trade re-entry cooldown
- EUR/USD 12-17 01:26 price 1.06771 no_trade re-entry cooldown
- EUR/GBP 12-17 01:24 price 0.83668 holding SHORT 0.1%
- EUR/GBP 12-17 01:25 price 0.83668 holding SHORT 0.1%
- EUR/GBP 12-17 01:26 price 0.83668 holding SHORT 0.1%
