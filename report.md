# Bot report (generated 2026-12-10 10:15 UTC)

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
| Bitcoin 15m | 12-10 10:15 | 1438 | 2 | 0 | 15 | 27 | -16.82 |  |
| USD/JPY | 12-10 10:15 | 1377 | 2 | 0 | 75 | 33 | -0.93 |  |
| GBP/USD | 12-10 10:15 | 1377 | 3 | 0 | 72 | 35 | -0.23 |  |
| EUR/USD | 12-10 10:15 | 1377 | 4 | 0 | 72 | 35 | -0.41 |  |
| EUR/GBP | 12-10 10:15 | 1377 | 4 | 0 | 66 | 26 | -1.03 | yes |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- none

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long -2.55%
- Bitcoin 15m: long -2.41%
- Bitcoin 15m: long +2.67%
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- USD/JPY: long +0.13%
- USD/JPY: long +0.12%
- USD/JPY: long -0.06%
- USD/JPY: long +0.12%
- USD/JPY: short -0.05%
- USD/JPY totals: long 41 trades -0.42%, short 34 trades -0.51%
- GBP/USD: long +0.01%
- GBP/USD: long -0.07%
- GBP/USD: long -0.10%
- GBP/USD: long -0.20%
- GBP/USD: short +0.17%
- GBP/USD totals: long 35 trades -0.89%, short 37 trades +0.66%
- EUR/USD: short -0.06%
- EUR/USD: long -0.09%
- EUR/USD: short -0.17%
- EUR/USD: long -0.05%
- EUR/USD: short +0.17%
- EUR/USD totals: long 38 trades -0.79%, short 34 trades +0.38%
- EUR/GBP: long -0.09%
- EUR/GBP: short -0.01%
- EUR/GBP: short +0.09%
- EUR/GBP: short -0.07%
- EUR/GBP: long -0.04%
- EUR/GBP totals: long 38 trades -0.81%, short 28 trades -0.22%

## Account (latest hourly snapshot)
- 2026-12-10 09:36 UTC AlpacaCrypto: balance 927.73, equity 973.96, free 927.73
- 2026-12-10 09:54 UTC Oanda: balance 660.6405, equity 660.6405, free 660.6405

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-10 04:30,EUR/USD,sell,4344,1.08765,1.0875,-0.0138,2500.0,2500.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-10 05:15,GBP/USD,short,4352,1.30384,1.30375,-0.0069,1250.0,,1250,filled,conf 3
- 2026-12-10 07:15,EUR/GBP,sell,4358,0.83438,0.83433,-0.006,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-10 07:30,EUR/USD,short,4360,1.08721,1.08715,-0.0055,10000.0,,10000,filled,conf 5
- 2026-12-10 08:13,GBP/USD,cover,broker,,1.30166,,,,,filled,closed by broker stop/TP; P/L 2.6125
- 2026-12-10 08:16,EUR/USD,cover,broker,,1.08531,,,,,filled,closed by broker stop/TP; P/L 18.4000
- 2026-12-10 08:30,USD/JPY,cover,4370,161.124,161.148,0.0149,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-10 10:15,EUR/GBP,short,4372,0.83354,0.83352,-0.0024,10000.0,,10000,filled,conf 4

## Recent Gemini decisions
- 2026-12-10 01:42,EUR/USD,buy,long,1.08816,0.00014,1.088462,1.088421,1.087967,48.8,0.000852,3,3,+0.23% (take profit) or -0.16% (stop loss); set from recent volatility,Weak momentum with price below EMA
- 2026-12-10 02:16,EUR/GBP,buy,long,0.83475,0.00012,0.834674,0.834555,0.834366,56.9,0.000296,3,4,+0.11% (take profit) or -0.07% (stop loss); set from recent volatility,Bullish EMA alignment and RSI supp
- 2026-12-10 05:15,GBP/USD,short,short,1.30384,0.00016,1.30353,1.303714,1.303814,50.6,0.000699,2,3,a 0.16% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,Price is above EMA50
- 2026-12-10 07:30,EUR/USD,short,short,1.08721,0.00014,1.08788,1.088026,1.087987,40.6,0.00061,3,5,a 0.17% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,Fresh EMA crossover a
- 2026-12-10 10:15,EUR/GBP,short,short,0.83354,0.00011,0.833784,0.83406,0.834254,35.1,0.00028,3,4,a 0.10% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Strong trend alignmen

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-10 10:13 price 47801.64 no_trade score below 2
- Bitcoin 15m 12-10 10:14 price 47778.68 no_trade score below 2
- Bitcoin 15m 12-10 10:15 price 47769.64 no_trade score below 2
- USD/JPY 12-10 10:13 price 161.058 no_trade re-entry cooldown
- USD/JPY 12-10 10:14 price 161.058 no_trade re-entry cooldown
- USD/JPY 12-10 10:15 price 161.074 no_trade re-entry cooldown
- GBP/USD 12-10 10:13 price 1.30326 no_trade re-entry cooldown
- GBP/USD 12-10 10:14 price 1.30326 no_trade re-entry cooldown
- GBP/USD 12-10 10:15 price 1.30364 no_trade no long or short setup
- EUR/USD 12-10 10:13 price 1.08666 no_trade re-entry cooldown
- EUR/USD 12-10 10:14 price 1.08666 no_trade re-entry cooldown
- EUR/USD 12-10 10:15 price 1.08666 no_trade re-entry cooldown
- EUR/GBP 12-10 10:13 price 0.83382 no_trade re-entry cooldown
- EUR/GBP 12-10 10:14 price 0.83382 no_trade re-entry cooldown
- EUR/GBP 12-10 10:15 price 0.83354 short conf 4: Strong trend alignment offset by low RSI and small bounced price.
