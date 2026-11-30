# Bot report (generated 2026-11-30 02:17 UTC)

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
| Bitcoin 15m | 11-30 02:17 | 1440 | 1 | 0 | 6 | 33 | -4.29 | yes |
| USD/JPY | 11-30 02:17 | 198 | 2 | 0 | 49 | 33 | -0.72 | yes |
| GBP/USD | 11-30 02:17 | 198 | 1 | 0 | 43 | 30 | -0.19 |  |
| EUR/USD | 11-30 02:17 | 198 | 1 | 0 | 45 | 42 | +0.48 |  |
| EUR/GBP | 11-30 02:17 | 198 | 1 | 0 | 44 | 27 | -0.68 |  |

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
- Bitcoin 15m: long +3.03%
- Bitcoin 15m: long -2.51%
- Bitcoin 15m: long -2.45%
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- USD/JPY: short -0.05%
- USD/JPY: long +0.11%
- USD/JPY: long -0.06%
- USD/JPY: long +0.01%
- USD/JPY: short -0.04%
- USD/JPY totals: long 24 trades -0.49%, short 25 trades -0.24%
- GBP/USD: short -0.03%
- GBP/USD: long -0.02%
- GBP/USD: long -0.05%
- GBP/USD: short +0.12%
- GBP/USD: long -0.06%
- GBP/USD totals: long 22 trades -0.38%, short 21 trades +0.19%
- EUR/USD: short -0.07%
- EUR/USD: long +0.13%
- EUR/USD: short +0.20%
- EUR/USD: short +0.05%
- EUR/USD: short +0.08%
- EUR/USD totals: long 26 trades -0.38%, short 19 trades +0.86%
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.04%
- EUR/GBP: short +0.07%
- EUR/GBP: short +0.01%
- EUR/GBP: short +0.10%
- EUR/GBP totals: long 25 trades -0.48%, short 19 trades -0.20%

## Account (latest hourly snapshot)
- 2026-11-30 01:43 UTC AlpacaCrypto: balance 889.37, equity 978.35, free 889.37
- 2026-11-30 02:06 UTC Oanda: balance 690.4507, equity 690.4507, free 690.4507

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-11-29 23:00,EUR/USD,short,2783,1.09338,1.09347,0.0082,5000.0,,5000,filled,conf 4
- 2026-11-29 23:17,USD/JPY,cover,broker,,159.538,,,,,filled,closed by broker stop/TP; P/L -4.8116
- 2026-11-29 23:17,GBP/USD,buy,2791,1.3098,1.30991,0.0084,5000.0,,5000,filled,conf 3
- 2026-11-29 23:35,GBP/USD,sell,broker,,1.30901,,,,,filled,closed by broker stop/TP; P/L -4.5000
- 2026-11-29 23:35,EUR/GBP,short,2797,0.83493,0.83488,-0.006,10000.0,,10000,filled,conf 4
- 2026-11-30 01:01,EUR/USD,cover,broker,,1.09246,,,,,filled,closed by broker stop/TP; P/L 5.0500
- 2026-11-30 02:04,EUR/GBP,cover,broker,,0.83409,,,,,filled,closed by broker stop/TP; P/L 10.2269
- 2026-11-30 02:17,USD/JPY,short,2805,159.428,159.428,0.0,10000.0,,10000,filled,conf 5

## Recent Gemini decisions
- 2026-11-29 23:00,USD/JPY,short,short,159.476,0.013,159.5343,159.5394,159.5088,38.7,0.0377,3,4,a 0.07% fall (take profit) or a 0.05% rise (stop loss); set from recent volatility,Downtrend intact with c
- 2026-11-29 23:00,EUR/USD,short,short,1.09338,0.00022,1.093535,1.09364,1.094333,41.2,0.000341,3,4,a 0.09% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Favorable trend alig
- 2026-11-29 23:17,GBP/USD,buy,long,1.3098,0.00022,1.310058,1.309998,1.310451,45.7,0.000462,2,3,+0.11% (take profit) or -0.07% (stop loss); set from recent volatility,Price below EMAs and momentum fadin
- 2026-11-29 23:35,EUR/GBP,short,short,0.83493,0.00012,0.834849,0.834895,0.835085,50.3,0.000265,3,4,a 0.10% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Favorable alignment
- 2026-11-30 02:17,USD/JPY,short,short,159.428,0.014,159.4904,159.5174,159.513,39.6,0.0731,3,5,a 0.14% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Strong downtrend; full i

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 11-30 02:15 price 59886.97 holding 0.3%
- Bitcoin 15m 11-30 02:16 price 59945.25 holding 0.4%
- Bitcoin 15m 11-30 02:17 price 59844.75 holding 0.2%
- USD/JPY 11-30 02:15 price 159.428 no_trade re-entry cooldown
- USD/JPY 11-30 02:16 price 159.428 no_trade re-entry cooldown
- USD/JPY 11-30 02:17 price 159.428 short conf 5: Strong downtrend; full indicator alignment; and RSI has room to fall
- GBP/USD 11-30 02:15 price 1.30796 no_trade re-entry cooldown
- GBP/USD 11-30 02:16 price 1.30796 no_trade re-entry cooldown
- GBP/USD 11-30 02:17 price 1.30796 no_trade re-entry cooldown
- EUR/USD 11-30 02:15 price 1.09087 no_trade re-entry cooldown
- EUR/USD 11-30 02:16 price 1.09087 no_trade re-entry cooldown
- EUR/USD 11-30 02:17 price 1.09087 no_trade re-entry cooldown
- EUR/GBP 11-30 02:15 price 0.83404 no_trade re-entry cooldown
- EUR/GBP 11-30 02:16 price 0.83404 no_trade re-entry cooldown
- EUR/GBP 11-30 02:17 price 0.83404 no_trade re-entry cooldown
