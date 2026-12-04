# Bot report (generated 2026-12-04 03:17 UTC)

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
| Bitcoin 15m | 12-04 03:17 | 1400 | 0 | 0 | 8 | 25 | -9.39 |  |
| USD/JPY | 12-04 03:17 | 1339 | 3 | 0 | 61 | 31 | -1.17 |  |
| GBP/USD | 12-04 03:17 | 1339 | 5 | 0 | 56 | 36 | +0.24 | yes |
| EUR/USD | 12-04 03:17 | 1339 | 2 | 0 | 55 | 40 | +0.24 | yes |
| EUR/GBP | 12-04 03:17 | 1339 | 3 | 0 | 54 | 26 | -0.78 | yes |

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
- Bitcoin 15m: long -2.45%
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.64%
- USD/JPY: long -0.17%
- USD/JPY: short +0.02%
- USD/JPY: long -0.08%
- USD/JPY: short -0.11%
- USD/JPY: long +0.15%
- USD/JPY totals: long 31 trades -0.66%, short 30 trades -0.51%
- GBP/USD: short +0.12%
- GBP/USD: short -0.08%
- GBP/USD: short -0.06%
- GBP/USD: long -0.10%
- GBP/USD: long -0.07%
- GBP/USD totals: long 27 trades -0.40%, short 29 trades +0.64%
- EUR/USD: short -0.14%
- EUR/USD: short -0.04%
- EUR/USD: long -0.04%
- EUR/USD: short +0.07%
- EUR/USD: long -0.11%
- EUR/USD totals: long 30 trades -0.48%, short 25 trades +0.72%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.13%
- EUR/GBP: long +0.07%
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.00%
- EUR/GBP totals: long 32 trades -0.70%, short 22 trades -0.08%

## Account (latest hourly snapshot)
- 2026-12-04 02:28 UTC Oanda: balance 703.9186, equity 701.5686, free 525.8278
- 2026-12-04 03:09 UTC AlpacaCrypto: balance 931.12, equity 976.6, free 931.12

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-03 17:49,EUR/USD,short,3524,1.08102,1.08111,0.0083,5000.0,,5000,filled,conf 4
- 2026-12-03 21:30,EUR/GBP,cover,3682,0.83422,0.83429,0.0084,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-03 21:35,USD/JPY,buy,3684,160.866,160.874,0.005,10000.0,,10000,filled,conf 4
- 2026-12-03 23:15,GBP/USD,buy,3711,1.29722,1.2973,0.0062,1250.0,,1250,filled,conf 4
- 2026-12-04 00:17,GBP/USD,sell,broker,,1.29631,,,,,filled,closed by broker stop/TP; P/L -1.2375
- 2026-12-04 00:30,EUR/GBP,buy,3723,0.83398,0.83402,0.0048,1250.0,,1250,filled,conf 3
- 2026-12-04 01:57,USD/JPY,sell,broker,,161.104,,,,,filled,closed by broker stop/TP; P/L 14.1332
- 2026-12-04 03:17,GBP/USD,short,3731,1.29604,1.29612,0.0062,5000.0,,5000,filled,conf 4

## Recent Gemini decisions
- 2026-12-03 17:49,EUR/USD,short,short,1.08102,0.00015,1.081666,1.081892,1.082223,38.6,0.000642,3,4,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Strong trend alignm
- 2026-12-03 21:35,USD/JPY,buy,long,160.866,0.013,160.8223,160.7757,160.7233,61.2,0.076,3,4,+0.14% (take profit) or -0.09% (stop loss); set from recent volatility,Strong EMA alignment and trend; but mom
- 2026-12-03 23:15,GBP/USD,buy,long,1.29722,0.00021,1.297149,1.297114,1.297307,51.1,0.000497,2,4,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,Fresh EMA crossover supports upsid
- 2026-12-04 00:30,EUR/GBP,buy,long,0.83398,0.00013,0.833947,0.83392,0.833931,52.6,0.000198,3,3,+0.07% (take profit) or -0.05% (stop loss); set from recent volatility,Price is flat with zero momentum; m
- 2026-12-04 03:17,GBP/USD,short,short,1.29604,0.00018,1.296262,1.296465,1.296797,41.9,0.000468,3,4,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Downtrend intact wi

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-04 03:15 price 52276.93 no_trade score below 2
- Bitcoin 15m 12-04 03:16 price 52165.36 no_trade score below 2
- Bitcoin 15m 12-04 03:17 price 52159.2 no_trade score below 2
- USD/JPY 12-04 03:15 price 160.832 no_trade no long or short setup
- USD/JPY 12-04 03:16 price 160.832 no_trade no long or short setup
- USD/JPY 12-04 03:17 price 160.832 no_trade no long or short setup
- GBP/USD 12-04 03:15 price 1.29604 no_trade re-entry cooldown
- GBP/USD 12-04 03:16 price 1.29604 no_trade re-entry cooldown
- GBP/USD 12-04 03:17 price 1.29604 short conf 4: Downtrend intact with low RSI; but recent momentum shows minor bounce | 5000 units
- EUR/USD 12-04 03:15 price 1.08126 holding SHORT -0.0%
- EUR/USD 12-04 03:16 price 1.08126 holding SHORT -0.0%
- EUR/USD 12-04 03:17 price 1.08126 holding SHORT -0.0%
- EUR/GBP 12-04 03:15 price 0.83429 holding 0.0%
- EUR/GBP 12-04 03:16 price 0.83429 holding 0.0%
- EUR/GBP 12-04 03:17 price 0.83429 holding 0.0%
