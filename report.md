# Bot report (generated 2026-12-17 20:11 UTC)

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
| Bitcoin 15m | 12-17 20:11 | 1436 | 2 | 0 | 18 | 33 | -16.64 | yes |
| USD/JPY | 12-17 20:11 | 1375 | 3 | 0 | 95 | 31 | -1.53 | yes |
| GBP/USD | 12-17 20:11 | 1375 | 4 | 0 | 91 | 37 | +0.38 | yes |
| EUR/USD | 12-17 20:11 | 1375 | 3 | 0 | 90 | 40 | +0.64 |  |
| EUR/GBP | 12-17 20:11 | 1375 | 2 | 0 | 85 | 27 | -1.34 |  |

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
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long -2.70%
- Bitcoin 15m: long +0.20%
- Bitcoin 15m: long +2.68%
- USD/JPY: long +0.08%
- USD/JPY: long -0.10%
- USD/JPY: long -0.02%
- USD/JPY: long -0.05%
- USD/JPY: short +0.12%
- USD/JPY totals: long 52 trades -0.87%, short 43 trades -0.65%
- GBP/USD: short +0.20%
- GBP/USD: short +0.20%
- GBP/USD: long +0.12%
- GBP/USD: long -0.34%
- GBP/USD: short -0.15%
- GBP/USD totals: long 41 trades -1.49%, short 50 trades +1.87%
- EUR/USD: short +0.18%
- EUR/USD: short -0.11%
- EUR/USD: long +0.17%
- EUR/USD: long +0.19%
- EUR/USD: long +0.25%
- EUR/USD totals: long 44 trades -0.20%, short 46 trades +0.84%
- EUR/GBP: long +0.07%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.08%
- EUR/GBP: long +0.11%
- EUR/GBP: long -0.15%
- EUR/GBP totals: long 52 trades -1.09%, short 33 trades -0.25%

## Account (latest hourly snapshot)
- 2026-12-17 19:27 UTC AlpacaCrypto: balance 883.51, equity 973.36, free 883.51
- 2026-12-17 20:03 UTC Oanda: balance 690.2096, equity 704.6699, free 97.3879

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-17 15:06,GBP/USD,short,5604,1.27304,1.27223,-0.0636,2500.0,,2500,filled,conf 4
- 2026-12-17 15:53,GBP/USD,cover,broker,,1.27492,,,,,filled,closed by broker stop/TP; P/L -6.7250
- 2026-12-17 15:58,EUR/USD,buy,5628,1.07016,1.07011,-0.0047,5000.0,,5000,filled,conf 4
- 2026-12-17 16:15,EUR/GBP,sell,broker,,0.83859,,,,,filled,closed by broker stop/TP; P/L -19.4685
- 2026-12-17 16:22,USD/JPY,short,5642,161.529,161.485,-0.0272,10000.0,,10000,filled,conf 4
- 2026-12-17 16:57,Bitcoin 15m,buy,307a0a7f-271c-4b9f-8f97-e0381ba97412,45655.375,45673.644296249,0.04,0.000965768,,45,filled,conf 4
- 2026-12-17 20:11,GBP/USD,buy,5652,1.2794,1.27994,0.0422,2500.0,,2500,filled,conf 5
- 2026-12-17 20:11,EUR/USD,sell,broker,,1.07283,,,,,filled,closed by broker stop/TP; P/L 13.6000

## Recent Gemini decisions
- 2026-12-17 15:06,GBP/USD,short,short,1.27304,0.00017,1.274689,1.27588,1.276454,33.7,0.001339,3,4,a 0.32% fall (take profit) or a 0.21% rise (stop loss); set from recent volatility,Strong downtrend int
- 2026-12-17 15:58,EUR/USD,buy,long,1.07016,0.00014,1.069996,1.069976,1.069461,52.2,0.000904,3,4,+0.25% (take profit) or -0.17% (stop loss); set from recent volatility,Fresh bullish crossover with suppo
- 2026-12-17 16:22,USD/JPY,short,short,161.529,0.012,161.4996,161.5725,161.7637,43.8,0.1152,3,4,a 0.21% fall (take profit) or a 0.14% rise (stop loss); set from recent volatility,Favorable alignment and
- 2026-12-17 16:57,Bitcoin 15m,buy,long,45655.38,9.541,45557.867,45497.722,45237.743,56.3,272.961,3,4,+3.00% (take profit) or -2.00% (stop loss),Bullish EMA alignment and healthy RSI support mild upside
- 2026-12-17 20:11,GBP/USD,buy,long,1.2794,0.00015,1.278113,1.277285,1.276823,65.2,0.001014,3,5,+0.24% (take profit) or -0.16% (stop loss); set from recent volatility,Strong bullish alignment across all

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-17 20:09 price 45777.18 holding 0.2%
- Bitcoin 15m 12-17 20:10 price 45791.15 holding 0.3%
- Bitcoin 15m 12-17 20:11 price 45803.22 holding 0.3%
- USD/JPY 12-17 20:09 price 161.454 holding SHORT 0.0%
- USD/JPY 12-17 20:10 price 161.454 holding SHORT 0.0%
- USD/JPY 12-17 20:11 price 161.454 holding SHORT 0.0%
- GBP/USD 12-17 20:09 price 1.2794 no_trade max 3 open positions reached
- GBP/USD 12-17 20:10 price 1.2794 no_trade max 3 open positions reached
- GBP/USD 12-17 20:11 price 1.2794 buy conf 5: Strong bullish alignment across all EMAs with healthy RSI momentum | 2500 units (r
- EUR/USD 12-17 20:09 price 1.07268 holding 0.2%
- EUR/USD 12-17 20:10 price 1.07268 holding 0.2%
- EUR/USD 12-17 20:11 price 1.07283 sell closed by broker stop/TP; P/L 13.6000
- EUR/GBP 12-17 20:09 price 0.83842 no_trade max 3 open positions reached
- EUR/GBP 12-17 20:10 price 0.83842 no_trade max 3 open positions reached
- EUR/GBP 12-17 20:11 price 0.83842 no_trade max 3 open positions reached
