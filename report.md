# Bot report (generated 2026-12-08 07:41 UTC)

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
| Bitcoin 15m | 12-08 07:41 | 1420 | 2 | 0 | 11 | 27 | -12.03 | yes |
| USD/JPY | 12-08 07:41 | 1359 | 3 | 1 | 69 | 30 | -1.29 |  |
| GBP/USD | 12-08 07:41 | 1359 | 5 | 1 | 65 | 34 | -0.03 |  |
| EUR/USD | 12-08 07:41 | 1359 | 3 | 0 | 63 | 38 | +0.04 |  |
| EUR/GBP | 12-08 07:41 | 1359 | 2 | 1 | 60 | 27 | -0.85 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1 USD/JPY: OANDA candles 504: temporary gateway error (HTML page)
- x1 GBP/USD: OANDA candles 504: temporary gateway error (HTML page)
- x1 EUR/GBP: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long +2.51%
- Bitcoin 15m: long -2.59%
- Bitcoin 15m: long -2.55%
- USD/JPY: long -0.04%
- USD/JPY: long -0.08%
- USD/JPY: short +0.16%
- USD/JPY: long -0.05%
- USD/JPY: long +0.14%
- USD/JPY totals: long 36 trades -0.83%, short 33 trades -0.46%
- GBP/USD: long -0.07%
- GBP/USD: long -0.13%
- GBP/USD: short -0.05%
- GBP/USD: short +0.10%
- GBP/USD: short -0.04%
- GBP/USD totals: long 30 trades -0.62%, short 35 trades +0.59%
- EUR/USD: short -0.07%
- EUR/USD: short -0.03%
- EUR/USD: long +0.16%
- EUR/USD: long -0.01%
- EUR/USD: short -0.06%
- EUR/USD totals: long 33 trades -0.44%, short 30 trades +0.48%
- EUR/GBP: long +0.09%
- EUR/GBP: short -0.08%
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.09%
- EUR/GBP: long -0.05%
- EUR/GBP totals: long 36 trades -0.68%, short 24 trades -0.17%

## Account (latest hourly snapshot)
- 2026-12-08 06:46 UTC Oanda: balance 711.9863, equity 711.8564, free 440.0589
- 2026-12-08 07:27 UTC AlpacaCrypto: balance 885.68, equity 975.86, free 885.68

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-08 03:01,USD/JPY,buy,4060,160.383,160.384,0.0006,5000.0,,5000,filled,conf 4
- 2026-12-08 05:10,GBP/USD,short,4068,1.2983,1.29802,-0.0216,2500.0,,2500,filled,conf 4
- 2026-12-08 05:37,Bitcoin 15m,buy,d45a000b-cad4-46d3-98ee-d620fa3b943e,47192.99,47237.2,0.0937,0.00093445,,45,filled,conf 4
- 2026-12-08 05:37,GBP/USD,cover,broker,,1.29888,,,,,filled,closed by broker stop/TP; P/L -2.1500
- 2026-12-08 05:51,USD/JPY,sell,broker,,160.6,,,,,filled,closed by broker stop/TP; P/L 6.6573
- 2026-12-08 05:51,EUR/USD,short,4076,1.08683,1.08666,-0.0156,10000.0,,10000,filled,conf 2
- 2026-12-08 06:11,EUR/USD,cover,broker,,1.08746,,,,,filled,closed by broker stop/TP; P/L -8.0000
- 2026-12-08 07:39,EUR/GBP,sell,broker,,0.83639,,,,,filled,closed by broker stop/TP; P/L -2.8216

## Recent Gemini decisions
- 2026-12-08 02:00,EUR/GBP,buy,long,0.8368,0.0001,0.836666,0.83654,0.836238,61.6,0.000215,3,4,+0.08% (take profit) or -0.05% (stop loss); set from recent volatility,Solid bullish alignment but low volat
- 2026-12-08 03:01,USD/JPY,buy,long,160.383,0.014,160.3593,160.3455,160.3713,53.9,0.0718,3,4,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Bullish alignment and EMA cross suppor
- 2026-12-08 05:10,GBP/USD,short,short,1.2983,0.00014,1.2986,1.298881,1.299188,39.3,0.000432,3,4,a 0.10% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,All 3 trend signals al
- 2026-12-08 05:37,Bitcoin 15m,buy,long,47192.99,13.94,47169.392,47161.029,47272.046,50.3,246.171,2,4,+3.00% (take profit) or -2.00% (stop loss),Fresh bullish EMA crossover offset by price below 50 EMA.
- 2026-12-08 05:51,EUR/USD,short,short,1.08683,0.00014,1.086482,1.086606,1.086594,52.8,0.000386,2,2,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Price jumped above 

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-08 07:39 price 47564.44 holding 0.7%
- Bitcoin 15m 12-08 07:40 price 47521.76 holding 0.6%
- Bitcoin 15m 12-08 07:41 price 47522.59 holding 0.6%
- USD/JPY 12-08 07:39 price 160.413 no_trade re-entry cooldown
- USD/JPY 12-08 07:40 price 160.413 no_trade re-entry cooldown
- USD/JPY 12-08 07:41 price 160.413 no_trade re-entry cooldown
- GBP/USD 12-08 07:39 price 1.29943 no_trade re-entry cooldown
- GBP/USD 12-08 07:40 price 1.29943 no_trade re-entry cooldown
- GBP/USD 12-08 07:41 price 1.29943 no_trade re-entry cooldown
- EUR/USD 12-08 07:39 price 1.08706 no_trade re-entry cooldown
- EUR/USD 12-08 07:40 price 1.08706 no_trade re-entry cooldown
- EUR/USD 12-08 07:41 price 1.08706 no_trade re-entry cooldown
- EUR/GBP 12-08 07:39 price 0.83639 sell closed by broker stop/TP; P/L -2.8216
- EUR/GBP 12-08 07:40 price 0.83656 no_trade re-entry cooldown
- EUR/GBP 12-08 07:41 price 0.83656 no_trade re-entry cooldown
