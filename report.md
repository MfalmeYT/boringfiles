# Bot report (generated 2026-12-11 04:16 UTC)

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
| Bitcoin 15m | 12-11 04:16 | 1435 | 1 | 0 | 16 | 25 | -19.52 |  |
| USD/JPY | 12-11 04:16 | 1374 | 4 | 0 | 79 | 32 | -1.29 |  |
| GBP/USD | 12-11 04:16 | 1374 | 4 | 0 | 74 | 35 | -0.02 | yes |
| EUR/USD | 12-11 04:16 | 1374 | 3 | 0 | 73 | 34 | -0.55 | yes |
| EUR/GBP | 12-11 04:16 | 1374 | 5 | 0 | 70 | 24 | -1.25 | yes |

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
- USD/JPY: short -0.05%
- USD/JPY: long -0.09%
- USD/JPY: long -0.13%
- USD/JPY: long -0.11%
- USD/JPY: short -0.04%
- USD/JPY totals: long 44 trades -0.74%, short 35 trades -0.55%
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
- EUR/GBP: long -0.04%
- EUR/GBP: short -0.07%
- EUR/GBP: short -0.06%
- EUR/GBP: long -0.09%
- EUR/GBP: short -0.00%
- EUR/GBP totals: long 39 trades -0.90%, short 31 trades -0.35%

## Account (latest hourly snapshot)
- 2026-12-11 03:18 UTC AlpacaCrypto: balance 926.55, equity 971.38, free 926.55
- 2026-12-11 03:38 UTC Oanda: balance 614.4839, equity 616.4160, free 16.8915

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-10 19:45,EUR/GBP,sell,4478,0.8336,0.83358,-0.0024,2500.0,2500.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-10 23:00,USD/JPY,sell,broker,,161.455,,,,,filled,closed by broker stop/TP; P/L -6.8475
- 2026-12-10 23:00,GBP/USD,short,4485,1.2908,1.29071,-0.007,5000.0,,5000,filled,conf 4
- 2026-12-10 23:00,EUR/GBP,short,4491,0.834,0.83352,-0.0576,5000.0,,5000,filled,conf 3
- 2026-12-11 00:30,EUR/GBP,cover,4497,0.83403,0.83415,0.0144,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-11 02:00,USD/JPY,short,4501,161.583,161.578,-0.0031,5000.0,,5000,filled,conf 3
- 2026-12-11 04:15,USD/JPY,cover,4507,161.648,161.661,0.008,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-11 04:16,EUR/GBP,buy,4513,0.83469,0.83474,0.006,2500.0,,2500,filled,conf 4

## Recent Gemini decisions
- 2026-12-10 19:42,USD/JPY,buy,long,161.626,0.015,161.5377,161.4901,161.3643,61.1,0.105,3,4,+0.19% (take profit) or -0.13% (stop loss); set from recent volatility,Strong trend alignment offset by lack o
- 2026-12-10 23:00,GBP/USD,short,short,1.2908,0.00024,1.291116,1.292067,1.295022,34.1,0.000771,3,4,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Favorable trend alig
- 2026-12-10 23:00,EUR/GBP,short,short,0.834,0.00019,0.83359,0.833702,0.833907,54.7,0.000374,2,3,a 0.13% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Price rose above all E
- 2026-12-11 02:00,USD/JPY,short,short,161.583,0.012,161.5725,161.5745,161.5085,51.6,0.0933,2,3,a 0.17% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Price above EMA50 inval
- 2026-12-11 04:16,EUR/GBP,buy,long,0.83469,0.00011,0.834568,0.834344,0.834149,64.2,0.000231,3,4,+0.08% (take profit) or -0.06% (stop loss); set from recent volatility,Full indicator alignment but tight

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-11 04:14 price 46925.6 no_trade score below 2
- Bitcoin 15m 12-11 04:15 price 46953.95 no_trade score below 2
- Bitcoin 15m 12-11 04:16 price 46965.29 no_trade score below 2
- USD/JPY 12-11 04:14 price 161.614 holding SHORT -0.0%
- USD/JPY 12-11 04:15 price 161.648 cover SIGNAL EXIT; score 0/3 (-0.0%)
- USD/JPY 12-11 04:16 price 161.648 no_trade re-entry cooldown
- GBP/USD 12-11 04:14 price 1.29022 holding SHORT 0.0%
- GBP/USD 12-11 04:15 price 1.28994 holding SHORT 0.1%
- GBP/USD 12-11 04:16 price 1.28994 holding SHORT 0.1%
- EUR/USD 12-11 04:14 price 1.07686 holding SHORT 0.2%
- EUR/USD 12-11 04:15 price 1.07671 holding SHORT 0.2%
- EUR/USD 12-11 04:16 price 1.07671 holding SHORT 0.2%
- EUR/GBP 12-11 04:14 price 0.83463 no_trade max 3 open positions reached
- EUR/GBP 12-11 04:15 price 0.83469 no_trade max 3 open positions reached
- EUR/GBP 12-11 04:16 price 0.83469 buy conf 4: Full indicator alignment but tight consolidation limits strong immediate momentum 
