# Bot report (generated 2026-12-11 16:38 UTC)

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
| Bitcoin 15m | 12-11 16:38 | 1439 | 0 | 0 | 16 | 25 | -19.52 |  |
| USD/JPY | 12-11 16:38 | 1378 | 4 | 1 | 81 | 32 | -1.20 |  |
| GBP/USD | 12-11 16:38 | 1378 | 3 | 0 | 76 | 34 | -0.27 | yes |
| EUR/USD | 12-11 16:38 | 1378 | 2 | 0 | 75 | 35 | -0.64 | yes |
| EUR/GBP | 12-11 16:38 | 1378 | 4 | 1 | 71 | 25 | -1.16 | yes |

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
- USD/JPY: long -0.13%
- USD/JPY: long -0.11%
- USD/JPY: short -0.04%
- USD/JPY: short +0.13%
- USD/JPY: short -0.04%
- USD/JPY totals: long 44 trades -0.74%, short 37 trades -0.45%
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
- 2026-12-11 16:05 UTC AlpacaCrypto: balance 926.55, equity 971.91, free 926.55
- 2026-12-11 16:25 UTC Oanda: balance 585.4490, equity 583.9009, free 260.2219

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-11 10:15,EUR/USD,buy,4539,1.08391,1.08397,0.0055,10000.0,,10000,filled,conf 2
- 2026-12-11 11:56,EUR/USD,sell,broker,,1.08237,,,,,filled,closed by broker stop/TP; P/L -16.0000
- 2026-12-11 12:04,USD/JPY,short,4603,161.23,161.21,-0.0124,5000.0,,5000,filled,conf 4
- 2026-12-11 13:38,GBP/USD,sell,broker,,1.29461,,,,,filled,closed by broker stop/TP; P/L -9.8000
- 2026-12-11 13:52,EUR/GBP,short,4667,0.83505,0.83498,-0.0084,5000.0,,5000,filled,conf 4
- 2026-12-11 14:56,EUR/USD,short,4675,1.07996,1.07858,-0.1278,2500.0,,2500,filled,conf 4
- 2026-12-11 16:00,USD/JPY,cover,4681,161.288,161.291,0.0019,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-11 16:38,GBP/USD,short,4687,1.29161,1.29205,0.0341,2500.0,,2500,filled,conf 4

## Recent Gemini decisions
- 2026-12-11 10:15,EUR/USD,buy,long,1.08391,0.00015,1.082669,1.081005,1.079672,86.4,0.000823,2,2,+0.23% (take profit) or -0.15% (stop loss); set from recent volatility,RSI at 86.4 indicates an exhausted
- 2026-12-11 12:04,USD/JPY,short,short,161.23,0.015,161.2146,161.2484,161.351,45.0,0.0964,3,4,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Favorable indicator align
- 2026-12-11 13:52,EUR/GBP,short,short,0.83505,0.0001,0.835204,0.835287,0.835037,46.0,0.000373,2,4,a 0.13% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Fresh EMA crossover 
- 2026-12-11 14:56,EUR/USD,short,short,1.07996,0.00016,1.080976,1.081398,1.080701,36.3,0.000794,3,4,a 0.22% fall (take profit) or a 0.15% rise (stop loss); set from recent volatility,Strong downtrend in
- 2026-12-11 16:38,GBP/USD,short,short,1.29161,0.00014,1.292798,1.293662,1.293753,32.3,0.000896,3,4,a 0.21% fall (take profit) or a 0.14% rise (stop loss); set from recent volatility,Strong downtrend in

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-11 16:36 price 46646.89 no_trade short-term trend not up
- Bitcoin 15m 12-11 16:37 price 46620.41 no_trade score below 2
- Bitcoin 15m 12-11 16:38 price 46603.99 no_trade score below 2
- USD/JPY 12-11 16:36 price 161.274 no_trade re-entry cooldown
- USD/JPY 12-11 16:37 price 161.274 no_trade re-entry cooldown
- USD/JPY 12-11 16:38 price 161.274 no_trade re-entry cooldown
- GBP/USD 12-11 16:36 price 1.29161 no_trade re-entry cooldown
- GBP/USD 12-11 16:37 price 1.29161 no_trade re-entry cooldown
- GBP/USD 12-11 16:38 price 1.29161 short conf 4: Strong downtrend intact; but low RSI increases risk of brief bounce | 2500 units (
- EUR/USD 12-11 16:36 price 1.07835 holding SHORT 0.0%
- EUR/USD 12-11 16:37 price 1.07835 holding SHORT 0.0%
- EUR/USD 12-11 16:38 price 1.07835 holding SHORT 0.0%
- EUR/GBP 12-11 16:36 price 0.83488 holding SHORT 0.0%
- EUR/GBP 12-11 16:37 price 0.83488 holding SHORT 0.0%
- EUR/GBP 12-11 16:38 price 0.83488 holding SHORT 0.0%
