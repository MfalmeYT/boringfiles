# Bot report (generated 2026-12-10 23:00 UTC)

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
| Bitcoin 15m | 12-10 23:00 | 1436 | 1 | 0 | 16 | 25 | -19.52 |  |
| USD/JPY | 12-10 23:00 | 1375 | 3 | 0 | 78 | 32 | -1.25 |  |
| GBP/USD | 12-10 23:00 | 1375 | 4 | 0 | 74 | 35 | -0.02 | yes |
| EUR/USD | 12-10 23:00 | 1375 | 4 | 0 | 73 | 34 | -0.55 | yes |
| EUR/GBP | 12-10 23:00 | 1375 | 5 | 0 | 69 | 25 | -1.25 | yes |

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
- USD/JPY: long +0.12%
- USD/JPY: short -0.05%
- USD/JPY: long -0.09%
- USD/JPY: long -0.13%
- USD/JPY: long -0.11%
- USD/JPY totals: long 44 trades -0.74%, short 34 trades -0.51%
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
- EUR/GBP: short -0.07%
- EUR/GBP: long -0.04%
- EUR/GBP: short -0.07%
- EUR/GBP: short -0.06%
- EUR/GBP: long -0.09%
- EUR/GBP totals: long 39 trades -0.90%, short 30 trades -0.35%

## Account (latest hourly snapshot)
- 2026-12-10 22:23 UTC AlpacaCrypto: balance 926.55, equity 971.9, free 926.55
- 2026-12-10 22:43 UTC Oanda: balance 618.5910, equity 621.6285, free 594.7223

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-10 16:42,USD/JPY,sell,broker,,161.385,,,,,filled,closed by broker stop/TP; P/L -7.0716
- 2026-12-10 17:29,EUR/GBP,buy,4464,0.83433,0.83418,-0.018,2500.0,,2500,filled,conf 4
- 2026-12-10 19:32,GBP/USD,cover,broker,,1.29196,,,,,filled,closed by broker stop/TP; P/L 19.9000
- 2026-12-10 19:42,USD/JPY,buy,4472,161.626,161.674,0.0297,5000.0,,5000,filled,conf 4
- 2026-12-10 19:45,EUR/GBP,sell,4478,0.8336,0.83358,-0.0024,2500.0,2500.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-10 23:00,USD/JPY,sell,broker,,161.455,,,,,filled,closed by broker stop/TP; P/L -6.8475
- 2026-12-10 23:00,GBP/USD,short,4485,1.2908,1.29071,-0.007,5000.0,,5000,filled,conf 4
- 2026-12-10 23:00,EUR/GBP,short,4491,0.834,0.83352,-0.0576,5000.0,,5000,filled,conf 3

## Recent Gemini decisions
- 2026-12-10 16:30,EUR/USD,short,short,1.07941,0.00014,1.080381,1.082425,1.084665,30.6,0.001276,3,4,a 0.35% fall (take profit) or a 0.24% rise (stop loss); set from recent volatility,Strong downtrend al
- 2026-12-10 17:29,EUR/GBP,buy,long,0.83433,9e-05,0.833956,0.833952,0.834073,56.8,0.000401,3,4,+0.14% (take profit) or -0.10% (stop loss); set from recent volatility,Fresh bullish crossover supported by
- 2026-12-10 19:42,USD/JPY,buy,long,161.626,0.015,161.5377,161.4901,161.3643,61.1,0.105,3,4,+0.19% (take profit) or -0.13% (stop loss); set from recent volatility,Strong trend alignment offset by lack o
- 2026-12-10 23:00,GBP/USD,short,short,1.2908,0.00024,1.291116,1.292067,1.295022,34.1,0.000771,3,4,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Favorable trend alig
- 2026-12-10 23:00,EUR/GBP,short,short,0.834,0.00019,0.83359,0.833702,0.833907,54.7,0.000374,2,3,a 0.13% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Price rose above all E

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-10 22:58 price 46964.1 no_trade score below 2
- Bitcoin 15m 12-10 22:59 price 46938.18 no_trade score below 2
- Bitcoin 15m 12-10 23:00 price 46929.51 no_trade score below 2
- USD/JPY 12-10 21:57 price 161.643 holding -0.0%
- USD/JPY 12-10 21:58 price 161.643 holding -0.0%
- USD/JPY 12-10 23:00 price 161.455 sell closed by broker stop/TP; P/L -6.8475
- GBP/USD 12-10 21:57 price 1.29077 no_trade re-entry cooldown
- GBP/USD 12-10 21:58 price 1.29077 no_trade re-entry cooldown
- GBP/USD 12-10 23:00 price 1.2908 short conf 4: Favorable trend alignment offset by weak momentum and slight bounce attempt. | 500
- EUR/USD 12-10 21:57 price 1.07618 holding SHORT 0.3%
- EUR/USD 12-10 21:58 price 1.07618 holding SHORT 0.3%
- EUR/USD 12-10 23:00 price 1.07643 holding SHORT 0.2%
- EUR/GBP 12-10 21:57 price 0.83375 no_trade re-entry cooldown
- EUR/GBP 12-10 21:58 price 0.83375 no_trade re-entry cooldown
- EUR/GBP 12-10 23:00 price 0.834 short conf 3: Price rose above all EMAs despite some bearish indicator alignment | 5000 units (r
