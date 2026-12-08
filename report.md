# Bot report (generated 2026-12-08 10:24 UTC)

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
| Bitcoin 15m | 12-08 10:24 | 1420 | 2 | 0 | 11 | 27 | -12.03 | yes |
| USD/JPY | 12-08 10:24 | 1359 | 3 | 0 | 69 | 30 | -1.29 | yes |
| GBP/USD | 12-08 10:24 | 1359 | 5 | 0 | 66 | 35 | +0.07 |  |
| EUR/USD | 12-08 10:24 | 1359 | 3 | 0 | 63 | 38 | +0.04 | yes |
| EUR/GBP | 12-08 10:24 | 1359 | 2 | 0 | 60 | 27 | -0.85 |  |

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
- GBP/USD: long -0.13%
- GBP/USD: short -0.05%
- GBP/USD: short +0.10%
- GBP/USD: short -0.04%
- GBP/USD: long +0.10%
- GBP/USD totals: long 31 trades -0.52%, short 35 trades +0.59%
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
- 2026-12-08 09:43 UTC Oanda: balance 709.1647, equity 713.6897, free 9.8372
- 2026-12-08 10:24 UTC AlpacaCrypto: balance 885.68, equity 976.42, free 885.68

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-08 05:51,USD/JPY,sell,broker,,160.6,,,,,filled,closed by broker stop/TP; P/L 6.6573
- 2026-12-08 05:51,EUR/USD,short,4076,1.08683,1.08666,-0.0156,10000.0,,10000,filled,conf 2
- 2026-12-08 06:11,EUR/USD,cover,broker,,1.08746,,,,,filled,closed by broker stop/TP; P/L -8.0000
- 2026-12-08 07:39,EUR/GBP,sell,broker,,0.83639,,,,,filled,closed by broker stop/TP; P/L -2.8216
- 2026-12-08 08:37,GBP/USD,buy,4084,1.29904,1.29858,-0.0354,10000.0,,10000,filled,conf 3
- 2026-12-08 09:11,EUR/USD,short,4108,1.08556,1.08494,-0.0571,2500.0,,2500,filled,conf 4
- 2026-12-08 10:24,USD/JPY,buy,4114,160.553,160.545,-0.005,10000.0,,10000,filled,conf 4
- 2026-12-08 10:24,GBP/USD,sell,broker,,1.30031,,,,,filled,closed by broker stop/TP; P/L 17.3000

## Recent Gemini decisions
- 2026-12-08 05:37,Bitcoin 15m,buy,long,47192.99,13.94,47169.392,47161.029,47272.046,50.3,246.171,2,4,+3.00% (take profit) or -2.00% (stop loss),Fresh bullish EMA crossover offset by price below 50 EMA.
- 2026-12-08 05:51,EUR/USD,short,short,1.08683,0.00014,1.086482,1.086606,1.086594,52.8,0.000386,2,2,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Price jumped above 
- 2026-12-08 08:37,GBP/USD,buy,long,1.29904,0.00017,1.299239,1.299097,1.299165,49.3,0.000562,2,3,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Price sits below key EMAs with neu
- 2026-12-08 09:11,EUR/USD,short,short,1.08556,0.00014,1.086311,1.086546,1.086643,35.4,0.000504,3,4,a 0.14% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Strong downtrend in
- 2026-12-08 10:24,USD/JPY,buy,long,160.553,0.014,160.5634,160.5286,160.4726,54.9,0.0596,3,4,+0.11% (take profit) or -0.07% (stop loss); set from recent volatility,Trend is bullish; but price is below E

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-08 10:22 price 47529.1 holding 0.6%
- Bitcoin 15m 12-08 10:23 price 47537.69 holding 0.6%
- Bitcoin 15m 12-08 10:24 price 47533.9 holding 0.6%
- USD/JPY 12-08 10:22 price 160.553 no_trade max 3 open positions reached
- USD/JPY 12-08 10:23 price 160.553 no_trade max 3 open positions reached
- USD/JPY 12-08 10:24 price 160.553 buy conf 4: Trend is bullish; but price is below EMA9 causing short consolidation
- GBP/USD 12-08 10:22 price 1.29963 holding 0.1%
- GBP/USD 12-08 10:23 price 1.29963 holding 0.1%
- GBP/USD 12-08 10:24 price 1.30031 sell closed by broker stop/TP; P/L 17.3000
- EUR/USD 12-08 10:22 price 1.08517 holding SHORT -0.0%
- EUR/USD 12-08 10:23 price 1.08517 holding SHORT -0.0%
- EUR/USD 12-08 10:24 price 1.08517 holding SHORT -0.0%
- EUR/GBP 12-08 10:22 price 0.83498 no_trade re-entry cooldown
- EUR/GBP 12-08 10:23 price 0.83498 no_trade re-entry cooldown
- EUR/GBP 12-08 10:24 price 0.83498 no_trade re-entry cooldown
