# Bot report (generated 2026-12-08 05:37 UTC)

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
| Bitcoin 15m | 12-08 05:37 | 1420 | 3 | 0 | 11 | 27 | -12.03 | yes |
| USD/JPY | 12-08 05:37 | 1359 | 4 | 2 | 68 | 29 | -1.43 | yes |
| GBP/USD | 12-08 05:37 | 1359 | 5 | 2 | 65 | 34 | -0.03 |  |
| EUR/USD | 12-08 05:37 | 1359 | 3 | 0 | 62 | 39 | +0.10 |  |
| EUR/GBP | 12-08 05:37 | 1359 | 2 | 1 | 59 | 27 | -0.80 | yes |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x2 USD/JPY: OANDA candles 504: temporary gateway error (HTML page)
- x2 GBP/USD: OANDA candles 504: temporary gateway error (HTML page)
- x1 EUR/GBP: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long +2.51%
- Bitcoin 15m: long -2.59%
- Bitcoin 15m: long -2.55%
- USD/JPY: short -0.03%
- USD/JPY: long -0.04%
- USD/JPY: long -0.08%
- USD/JPY: short +0.16%
- USD/JPY: long -0.05%
- USD/JPY totals: long 35 trades -0.96%, short 33 trades -0.46%
- GBP/USD: long -0.07%
- GBP/USD: long -0.13%
- GBP/USD: short -0.05%
- GBP/USD: short +0.10%
- GBP/USD: short -0.04%
- GBP/USD totals: long 30 trades -0.62%, short 35 trades +0.59%
- EUR/USD: long -0.11%
- EUR/USD: short -0.07%
- EUR/USD: short -0.03%
- EUR/USD: long +0.16%
- EUR/USD: long -0.01%
- EUR/USD totals: long 33 trades -0.44%, short 29 trades +0.53%
- EUR/GBP: long +0.08%
- EUR/GBP: long +0.09%
- EUR/GBP: short -0.08%
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.09%
- EUR/GBP totals: long 35 trades -0.63%, short 24 trades -0.17%

## Account (latest hourly snapshot)
- 2026-12-08 04:48 UTC Oanda: balance 715.4790, equity 718.1649, free 196.6024
- 2026-12-08 05:29 UTC AlpacaCrypto: balance 929.82, equity 976.17, free 929.82

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-08 00:32,Bitcoin 15m,sell,61c4a8aa-d99b-42cf-8cbe-b263e184591b,47091.9,47044.05,-0.1016,0.000915182,0.000915182,,filled,STOP LOSS (-2.0%)
- 2026-12-08 02:00,EUR/GBP,buy,4048,0.8368,0.83682,0.0024,5000.0,,5000,filled,conf 4
- 2026-12-08 02:10,GBP/USD,cover,broker,,1.29854,,,,,filled,closed by broker stop/TP; P/L 6.1000
- 2026-12-08 02:15,EUR/USD,sell,4056,1.08623,1.0862,-0.0028,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-08 03:01,USD/JPY,buy,4060,160.383,160.384,0.0006,5000.0,,5000,filled,conf 4
- 2026-12-08 05:10,GBP/USD,short,4068,1.2983,1.29802,-0.0216,2500.0,,2500,filled,conf 4
- 2026-12-08 05:37,Bitcoin 15m,buy,d45a000b-cad4-46d3-98ee-d620fa3b943e,47192.99,47237.2,0.0937,0.00093445,,45,filled,conf 4
- 2026-12-08 05:37,GBP/USD,cover,broker,,1.29888,,,,,filled,closed by broker stop/TP; P/L -2.1500

## Recent Gemini decisions
- 2026-12-08 00:01,GBP/USD,short,short,1.2998,0.00016,1.299657,1.299661,1.299599,53.0,0.000417,2,3,a 0.10% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Price above EMA50 co
- 2026-12-08 02:00,EUR/GBP,buy,long,0.8368,0.0001,0.836666,0.83654,0.836238,61.6,0.000215,3,4,+0.08% (take profit) or -0.05% (stop loss); set from recent volatility,Solid bullish alignment but low volat
- 2026-12-08 03:01,USD/JPY,buy,long,160.383,0.014,160.3593,160.3455,160.3713,53.9,0.0718,3,4,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Bullish alignment and EMA cross suppor
- 2026-12-08 05:10,GBP/USD,short,short,1.2983,0.00014,1.2986,1.298881,1.299188,39.3,0.000432,3,4,a 0.10% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,All 3 trend signals al
- 2026-12-08 05:37,Bitcoin 15m,buy,long,47192.99,13.94,47169.392,47161.029,47272.046,50.3,246.171,2,4,+3.00% (take profit) or -2.00% (stop loss),Fresh bullish EMA crossover offset by price below 50 EMA.

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-08 05:35 price 47254.06 no_trade max 3 open positions reached
- Bitcoin 15m 12-08 05:36 price 47222.03 no_trade max 3 open positions reached
- Bitcoin 15m 12-08 05:37 price 47192.99 buy conf 4: Fresh bullish EMA crossover offset by price below 50 EMA.
- USD/JPY 12-08 05:35 price 160.536 holding 0.1%
- USD/JPY 12-08 05:36 price 160.536 holding 0.1%
- USD/JPY 12-08 05:37 price 160.536 holding 0.1%
- GBP/USD 12-08 05:35 price 1.2984 holding SHORT -0.0%
- GBP/USD 12-08 05:36 price 1.2984 holding SHORT -0.0%
- GBP/USD 12-08 05:37 price 1.29888 cover closed by broker stop/TP; P/L -2.1500
- EUR/USD 12-08 05:35 price 1.08635 no_trade max 3 open positions reached
- EUR/USD 12-08 05:36 price 1.08635 no_trade max 3 open positions reached
- EUR/USD 12-08 05:37 price 1.08635 no_trade max 3 open positions reached
- EUR/GBP 12-08 05:35 price 0.83667 holding -0.0%
- EUR/GBP 12-08 05:36 price 0.83667 holding -0.0%
- EUR/GBP 12-08 05:37 price 0.83667 holding -0.0%
