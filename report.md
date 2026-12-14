# Bot report (generated 2026-12-14 23:00 UTC)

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
| Bitcoin 15m | 12-14 23:00 | 1440 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-14 23:00 | 1379 | 4 | 0 | 85 | 32 | -1.26 | yes |
| GBP/USD | 12-14 23:00 | 1379 | 4 | 0 | 81 | 35 | -0.04 | yes |
| EUR/USD | 12-14 23:00 | 1379 | 4 | 0 | 79 | 35 | -0.52 | yes |
| EUR/GBP | 12-14 23:00 | 1379 | 3 | 0 | 75 | 25 | -1.28 |  |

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
- Bitcoin 15m: long +2.67%
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long -2.70%
- Bitcoin 15m: long +0.20%
- USD/JPY: short -0.04%
- USD/JPY: long -0.05%
- USD/JPY: long +0.11%
- USD/JPY: long -0.02%
- USD/JPY: short -0.11%
- USD/JPY totals: long 47 trades -0.70%, short 38 trades -0.56%
- GBP/USD: short -0.02%
- GBP/USD: long -0.06%
- GBP/USD: short -0.07%
- GBP/USD: short +0.19%
- GBP/USD: short +0.19%
- GBP/USD totals: long 38 trades -1.19%, short 43 trades +1.15%
- EUR/USD: long -0.14%
- EUR/USD: short +0.13%
- EUR/USD: short -0.06%
- EUR/USD: short +0.13%
- EUR/USD: short -0.08%
- EUR/USD totals: long 39 trades -0.93%, short 40 trades +0.41%
- EUR/GBP: long +0.09%
- EUR/GBP: short +0.02%
- EUR/GBP: long -0.03%
- EUR/GBP: long -0.05%
- EUR/GBP: long -0.06%
- EUR/GBP totals: long 43 trades -0.95%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-14 22:14 UTC Oanda: balance 592.6851, equity 594.5851, free 58.6401
- 2026-12-14 22:37 UTC AlpacaCrypto: balance 926.62, equity 971.67, free 926.62

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-14 12:50,EUR/USD,cover,broker,,1.07617,,,,,filled,closed by broker stop/TP; P/L -1.3125
- 2026-12-14 13:31,EUR/GBP,sell,broker,,0.83491,,,,,filled,closed by broker stop/TP; P/L -1.1220
- 2026-12-14 14:17,USD/JPY,sell,broker,,161.765,,,,,filled,closed by broker stop/TP; P/L -6.6180
- 2026-12-14 15:18,GBP/USD,short,4955,1.28667,1.28611,-0.0435,5000.0,,5000,filled,conf 4
- 2026-12-14 15:50,EUR/USD,short,4959,1.07456,1.07424,-0.0298,10000.0,,10000,filled,conf 4
- 2026-12-14 17:32,USD/JPY,short,5017,161.71,161.742,0.0198,1250.0,,1250,filled,conf 5
- 2026-12-14 19:42,USD/JPY,cover,broker,,161.885,,,,,filled,closed by broker stop/TP; P/L -1.1153
- 2026-12-14 23:00,USD/JPY,short,5102,161.777,161.808,0.0192,1250.0,,1250,filled,conf 4

## Recent Gemini decisions
- 2026-12-14 12:18,EUR/GBP,buy,long,0.83542,0.00011,0.835138,0.835076,0.835037,58.9,0.000342,3,4,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,Fresh bullish crossover with suppo
- 2026-12-14 15:18,GBP/USD,short,short,1.28667,0.00016,1.287377,1.287945,1.289102,37.1,0.000872,3,4,a 0.20% fall (take profit) or a 0.14% rise (stop loss); set from recent volatility,Strong downtrend al
- 2026-12-14 15:50,EUR/USD,short,short,1.07456,0.00014,1.075116,1.075558,1.076395,33.9,0.000638,3,4,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Strong downtrend in
- 2026-12-14 17:32,USD/JPY,short,short,161.71,0.016,161.8005,161.8218,161.7621,38.3,0.0727,3,5,a 0.13% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Strong bearish alignment
- 2026-12-14 23:00,USD/JPY,short,short,161.777,0.012,161.7836,161.7938,161.7796,47.3,0.0467,3,4,a 0.09% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Solid indicator alignme

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-14 22:58 price 45206.96 no_trade score below 2
- Bitcoin 15m 12-14 22:59 price 45267.03 no_trade score below 2
- Bitcoin 15m 12-14 23:00 price 45290.5 no_trade score below 2
- USD/JPY 12-14 21:57 price 161.797 no_trade re-entry cooldown
- USD/JPY 12-14 21:58 price 161.797 no_trade re-entry cooldown
- USD/JPY 12-14 23:00 price 161.777 short conf 4: Solid indicator alignment; but price consolidated flat over recent bars | 1250 uni
- GBP/USD 12-14 21:57 price 1.28463 holding SHORT 0.1%
- GBP/USD 12-14 21:58 price 1.28463 holding SHORT 0.1%
- GBP/USD 12-14 23:00 price 1.28502 holding SHORT 0.1%
- EUR/USD 12-14 21:57 price 1.07415 holding SHORT 0.0%
- EUR/USD 12-14 21:58 price 1.07415 holding SHORT 0.0%
- EUR/USD 12-14 23:00 price 1.07433 holding SHORT -0.0%
- EUR/GBP 12-14 21:57 price 0.83614 no_trade spread 0.00028 too wide vs target
- EUR/GBP 12-14 21:58 price 0.83614 no_trade spread 0.00035 too wide vs target
- EUR/GBP 12-14 23:00 price 0.83596 no_trade max 3 open positions reached
