# Bot report (generated 2026-12-10 19:42 UTC)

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
| Bitcoin 15m | 12-10 19:42 | 1436 | 2 | 0 | 16 | 25 | -19.52 |  |
| USD/JPY | 12-10 19:42 | 1375 | 4 | 0 | 77 | 32 | -1.15 | yes |
| GBP/USD | 12-10 19:42 | 1375 | 4 | 0 | 74 | 35 | -0.02 |  |
| EUR/USD | 12-10 19:42 | 1375 | 5 | 0 | 73 | 34 | -0.55 | yes |
| EUR/GBP | 12-10 19:42 | 1375 | 4 | 0 | 68 | 25 | -1.16 | yes |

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
- Bitcoin 15m: long -2.41%
- Bitcoin 15m: long +2.67%
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long -2.70%
- USD/JPY: long -0.06%
- USD/JPY: long +0.12%
- USD/JPY: short -0.05%
- USD/JPY: long -0.09%
- USD/JPY: long -0.13%
- USD/JPY totals: long 43 trades -0.64%, short 34 trades -0.51%
- GBP/USD: long -0.10%
- GBP/USD: long -0.20%
- GBP/USD: short +0.17%
- GBP/USD: long -0.11%
- GBP/USD: short +0.32%
- GBP/USD totals: long 36 trades -1.00%, short 38 trades +0.97%
- EUR/USD: long -0.09%
- EUR/USD: short -0.17%
- EUR/USD: long -0.05%
- EUR/USD: short +0.17%
- EUR/USD: short -0.14%
- EUR/USD totals: long 38 trades -0.79%, short 35 trades +0.24%
- EUR/GBP: short +0.09%
- EUR/GBP: short -0.07%
- EUR/GBP: long -0.04%
- EUR/GBP: short -0.07%
- EUR/GBP: short -0.06%
- EUR/GBP totals: long 38 trades -0.81%, short 30 trades -0.35%

## Account (latest hourly snapshot)
- 2026-12-10 18:47 UTC Oanda: balance 607.1180, equity 621.9287, free 136.8677
- 2026-12-10 19:26 UTC AlpacaCrypto: balance 926.55, equity 972.24, free 926.55

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-10 14:51,GBP/USD,short,4438,1.29608,1.29594,-0.0108,5000.0,,5000,filled,conf 2
- 2026-12-10 15:08,Bitcoin 15m,sell,d89e4433-3c39-4aba-9029-2f164d1c4f3f,47422.7775,47387.21,-0.075,0.000908774,0.000908774,,filled,STOP LOSS (-2.1%)
- 2026-12-10 16:30,USD/JPY,buy,4444,161.596,161.611,0.0093,5000.0,,5000,filled,conf 4
- 2026-12-10 16:30,EUR/USD,short,4454,1.07941,1.07911,-0.0278,1250.0,,1250,filled,conf 4
- 2026-12-10 16:42,USD/JPY,sell,broker,,161.385,,,,,filled,closed by broker stop/TP; P/L -7.0716
- 2026-12-10 17:29,EUR/GBP,buy,4464,0.83433,0.83418,-0.018,2500.0,,2500,filled,conf 4
- 2026-12-10 19:32,GBP/USD,cover,broker,,1.29196,,,,,filled,closed by broker stop/TP; P/L 19.9000
- 2026-12-10 19:42,USD/JPY,buy,4472,161.626,161.674,0.0297,5000.0,,5000,filled,conf 4

## Recent Gemini decisions
- 2026-12-10 14:51,GBP/USD,short,short,1.29608,0.00018,1.299428,1.30094,1.302203,21.9,0.001323,2,2,a 0.31% fall (take profit) or a 0.20% rise (stop loss); set from recent volatility,RSI 21.9 indicates h
- 2026-12-10 16:30,USD/JPY,buy,long,161.596,0.014,161.5614,161.4192,161.2648,65.3,0.1137,3,4,+0.21% (take profit) or -0.14% (stop loss); set from recent volatility,Strong trend alignment offset by neutr
- 2026-12-10 16:30,EUR/USD,short,short,1.07941,0.00014,1.080381,1.082425,1.084665,30.6,0.001276,3,4,a 0.35% fall (take profit) or a 0.24% rise (stop loss); set from recent volatility,Strong downtrend al
- 2026-12-10 17:29,EUR/GBP,buy,long,0.83433,9e-05,0.833956,0.833952,0.834073,56.8,0.000401,3,4,+0.14% (take profit) or -0.10% (stop loss); set from recent volatility,Fresh bullish crossover supported by
- 2026-12-10 19:42,USD/JPY,buy,long,161.626,0.015,161.5377,161.4901,161.3643,61.1,0.105,3,4,+0.19% (take profit) or -0.13% (stop loss); set from recent volatility,Strong trend alignment offset by lack o

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-10 19:40 price 47385.49 no_trade score below 2
- Bitcoin 15m 12-10 19:41 price 47312.55 no_trade score below 2
- Bitcoin 15m 12-10 19:42 price 47368.04 no_trade score below 2
- USD/JPY 12-10 19:40 price 161.626 no_trade re-entry cooldown
- USD/JPY 12-10 19:41 price 161.626 no_trade re-entry cooldown
- USD/JPY 12-10 19:42 price 161.626 buy conf 4: Strong trend alignment offset by lack of fresh crossover momentum | 5000 units (re
- GBP/USD 12-10 19:40 price 1.29204 no_trade re-entry cooldown
- GBP/USD 12-10 19:41 price 1.29204 no_trade re-entry cooldown
- GBP/USD 12-10 19:42 price 1.29204 no_trade re-entry cooldown
- EUR/USD 12-10 19:40 price 1.07734 holding SHORT 0.2%
- EUR/USD 12-10 19:41 price 1.07734 holding SHORT 0.2%
- EUR/USD 12-10 19:42 price 1.07734 holding SHORT 0.2%
- EUR/GBP 12-10 19:40 price 0.83382 holding -0.0%
- EUR/GBP 12-10 19:41 price 0.83382 holding -0.0%
- EUR/GBP 12-10 19:42 price 0.83382 holding -0.0%
