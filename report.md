# Bot report (generated 2026-12-11 13:52 UTC)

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
| Bitcoin 15m | 12-11 13:52 | 1437 | 0 | 0 | 16 | 25 | -19.52 |  |
| USD/JPY | 12-11 13:52 | 1376 | 5 | 1 | 80 | 32 | -1.16 | yes |
| GBP/USD | 12-11 13:52 | 1376 | 3 | 0 | 76 | 34 | -0.27 |  |
| EUR/USD | 12-11 13:52 | 1376 | 2 | 0 | 75 | 35 | -0.64 |  |
| EUR/GBP | 12-11 13:52 | 1376 | 4 | 1 | 71 | 25 | -1.16 | yes |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1 USD/JPY: OANDA candles 522: temporary gateway error (HTML page)
- x1 EUR/GBP: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long -2.41%
- Bitcoin 15m: long +2.67%
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long -2.70%
- USD/JPY: long -0.09%
- USD/JPY: long -0.13%
- USD/JPY: long -0.11%
- USD/JPY: short -0.04%
- USD/JPY: short +0.13%
- USD/JPY totals: long 44 trades -0.74%, short 36 trades -0.42%
- GBP/USD: short +0.17%
- GBP/USD: long -0.11%
- GBP/USD: short +0.32%
- GBP/USD: short -0.11%
- GBP/USD: long -0.14%
- GBP/USD totals: long 37 trades -1.13%, short 39 trades +0.86%
- EUR/USD: long -0.05%
- EUR/USD: short +0.17%
- EUR/USD: short -0.14%
- EUR/USD: short +0.05%
- EUR/USD: long -0.14%
- EUR/USD totals: long 39 trades -0.93%, short 36 trades +0.29%
- EUR/GBP: short -0.07%
- EUR/GBP: short -0.06%
- EUR/GBP: long -0.09%
- EUR/GBP: short -0.00%
- EUR/GBP: long +0.09%
- EUR/GBP totals: long 40 trades -0.81%, short 31 trades -0.35%

## Account (latest hourly snapshot)
- 2026-12-11 13:08 UTC AlpacaCrypto: balance 926.55, equity 972.27, free 926.55
- 2026-12-11 13:28 UTC Oanda: balance 597.7852, equity 589.1038, free 15.2738

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-11 08:07,EUR/GBP,sell,broker,,0.83543,,,,,filled,closed by broker stop/TP; P/L 2.2095
- 2026-12-11 08:19,USD/JPY,cover,broker,,161.119,,,,,filled,closed by broker stop/TP; P/L 7.0972
- 2026-12-11 10:14,GBP/USD,buy,4535,1.29638,1.29657,0.0147,5000.0,,5000,filled,conf 4
- 2026-12-11 10:15,EUR/USD,buy,4539,1.08391,1.08397,0.0055,10000.0,,10000,filled,conf 2
- 2026-12-11 11:56,EUR/USD,sell,broker,,1.08237,,,,,filled,closed by broker stop/TP; P/L -16.0000
- 2026-12-11 12:04,USD/JPY,short,4603,161.23,161.21,-0.0124,5000.0,,5000,filled,conf 4
- 2026-12-11 13:38,GBP/USD,sell,broker,,1.29461,,,,,filled,closed by broker stop/TP; P/L -9.8000
- 2026-12-11 13:52,EUR/GBP,short,4667,0.83505,0.83498,-0.0084,5000.0,,5000,filled,conf 4

## Recent Gemini decisions
- 2026-12-11 07:15,USD/JPY,short,short,161.332,0.014,161.4853,161.5383,161.5343,28.6,0.0775,2,2,a 0.14% fall (take profit) or a 0.10% rise (stop loss); set from recent volatility,RSI at 28.6 indicates o
- 2026-12-11 10:14,GBP/USD,buy,long,1.29638,0.00017,1.295496,1.294021,1.293233,70.6,0.000969,2,4,+0.22% (take profit) or -0.15% (stop loss); set from recent volatility,Strong uptrend holds; but overboug
- 2026-12-11 10:15,EUR/USD,buy,long,1.08391,0.00015,1.082669,1.081005,1.079672,86.4,0.000823,2,2,+0.23% (take profit) or -0.15% (stop loss); set from recent volatility,RSI at 86.4 indicates an exhausted
- 2026-12-11 12:04,USD/JPY,short,short,161.23,0.015,161.2146,161.2484,161.351,45.0,0.0964,3,4,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Favorable indicator align
- 2026-12-11 13:52,EUR/GBP,short,short,0.83505,0.0001,0.835204,0.835287,0.835037,46.0,0.000373,2,4,a 0.13% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Fresh EMA crossover 

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-11 13:50 price 46588.71 no_trade score below 2
- Bitcoin 15m 12-11 13:51 price 46572.39 no_trade score below 2
- Bitcoin 15m 12-11 13:52 price 46617.65 no_trade score below 2
- USD/JPY 12-11 13:50 price 161.204 holding SHORT 0.0%
- USD/JPY 12-11 13:51 price 161.204 holding SHORT 0.0%
- USD/JPY 12-11 13:52 price 161.204 holding SHORT 0.0%
- GBP/USD 12-11 13:50 price 1.29462 no_trade re-entry cooldown
- GBP/USD 12-11 13:51 price 1.29462 no_trade re-entry cooldown
- GBP/USD 12-11 13:52 price 1.29462 no_trade re-entry cooldown
- EUR/USD 12-11 13:50 price 1.08107 no_trade re-entry cooldown
- EUR/USD 12-11 13:51 price 1.08107 no_trade re-entry cooldown
- EUR/USD 12-11 13:52 price 1.08107 no_trade re-entry cooldown
- EUR/GBP 12-11 13:50 price 0.83505 no_trade Gemini cooldown
- EUR/GBP 12-11 13:51 price 0.83505 no_trade Gemini cooldown
- EUR/GBP 12-11 13:52 price 0.83505 short conf 4: Fresh EMA crossover supports short; but price sits at EMA50 support | 5000 units (
