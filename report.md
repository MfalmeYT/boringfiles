# Bot report (generated 2026-12-09 05:41 UTC)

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
| Bitcoin 15m | 12-09 05:41 | 1440 | 1 | 0 | 12 | 25 | -14.44 | yes |
| USD/JPY | 12-09 05:41 | 1379 | 2 | 1 | 71 | 32 | -1.06 |  |
| GBP/USD | 12-09 05:41 | 1379 | 3 | 0 | 67 | 34 | -0.03 | yes |
| EUR/USD | 12-09 05:41 | 1379 | 5 | 0 | 67 | 36 | -0.22 |  |
| EUR/GBP | 12-09 05:41 | 1379 | 3 | 0 | 62 | 26 | -1.00 | yes |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1 USD/JPY: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long +2.51%
- Bitcoin 15m: long -2.59%
- Bitcoin 15m: long -2.55%
- Bitcoin 15m: long -2.41%
- USD/JPY: short +0.16%
- USD/JPY: long -0.05%
- USD/JPY: long +0.14%
- USD/JPY: long +0.11%
- USD/JPY: long +0.13%
- USD/JPY totals: long 38 trades -0.59%, short 33 trades -0.46%
- GBP/USD: short -0.05%
- GBP/USD: short +0.10%
- GBP/USD: short -0.04%
- GBP/USD: long +0.10%
- GBP/USD: short -0.10%
- GBP/USD totals: long 31 trades -0.52%, short 36 trades +0.49%
- EUR/USD: short -0.06%
- EUR/USD: short -0.04%
- EUR/USD: long -0.10%
- EUR/USD: long -0.07%
- EUR/USD: long -0.05%
- EUR/USD totals: long 36 trades -0.66%, short 31 trades +0.44%
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.09%
- EUR/GBP: long -0.05%
- EUR/GBP: short -0.06%
- EUR/GBP: long -0.09%
- EUR/GBP totals: long 37 trades -0.77%, short 25 trades -0.24%

## Account (latest hourly snapshot)
- 2026-12-09 05:05 UTC AlpacaCrypto: balance 928.71, equity 974.69, free 928.71
- 2026-12-09 05:23 UTC Oanda: balance 705.7522, equity 700.9018, free 49.3511

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-08 18:20,EUR/GBP,sell,broker,,0.83513,,,,,filled,closed by broker stop/TP; P/L -9.3295
- 2026-12-08 18:21,USD/JPY,buy,4200,160.74,160.745,0.0031,5000.0,,5000,filled,conf 4
- 2026-12-09 00:30,EUR/USD,sell,4207,1.08598,1.0859,-0.0074,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-09 00:31,EUR/GBP,short,4211,0.83472,0.83467,-0.006,5000.0,,5000,filled,conf 4
- 2026-12-09 02:11,USD/JPY,sell,broker,,160.944,,,,,filled,closed by broker stop/TP; P/L 6.1202
- 2026-12-09 03:30,EUR/USD,buy,4217,1.08665,1.08675,0.0092,10000.0,,10000,filled,conf 4
- 2026-12-09 05:41,Bitcoin 15m,buy,d96f702a-9c86-4058-9d1d-4e3e6ebb53a6,47567.678,47609.922,0.0888,0.000927089,,45,filled,conf 4
- 2026-12-09 05:41,EUR/USD,sell,broker,,1.08606,,,,,filled,closed by broker stop/TP; P/L -6.9000

## Recent Gemini decisions
- 2026-12-08 18:20,EUR/USD,buy,long,1.0867,0.00014,1.086714,1.08627,1.086039,55.5,0.000637,3,4,+0.18% (take profit) or -0.12% (stop loss); set from recent volatility,Trend is bullish but recent price ac
- 2026-12-08 18:21,USD/JPY,buy,long,160.74,0.013,160.7091,160.6854,160.6193,57.7,0.0656,3,4,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,Bullish alignment and momentum; but fla
- 2026-12-09 00:31,EUR/GBP,short,short,0.83472,0.0001,0.83478,0.834856,0.835093,40.5,0.000194,3,4,a 0.07% fall (take profit) or a 0.05% rise (stop loss); set from recent volatility,All 3 trend condition
- 2026-12-09 03:30,EUR/USD,buy,long,1.08665,0.00014,1.08656,1.086461,1.086334,55.2,0.00034,3,4,+0.09% (take profit) or -0.06% (stop loss); set from recent volatility,Bullish alignment and score 3/3; but
- 2026-12-09 05:41,Bitcoin 15m,buy,long,47567.68,13.727,47443.414,47384.427,47360.488,57.0,205.408,3,4,+3.00% (take profit) or -2.00% (stop loss),Consistent higher closes above all EMAs with strong scor

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-09 05:39 price 47568.04 no_trade max 3 open positions reached
- Bitcoin 15m 12-09 05:40 price 47572.65 no_trade max 3 open positions reached
- Bitcoin 15m 12-09 05:41 price 47567.68 buy conf 4: Consistent higher closes above all EMAs with strong score; RSI neutral
- USD/JPY 12-09 05:39 price 160.964 no_trade max 3 open positions reached
- USD/JPY 12-09 05:40 price 160.964 no_trade max 3 open positions reached
- USD/JPY 12-09 05:41 price 160.964 no_trade max 3 open positions reached
- GBP/USD 12-09 05:39 price 1.30164 holding 0.0%
- GBP/USD 12-09 05:40 price 1.30164 holding 0.0%
- GBP/USD 12-09 05:41 price 1.30164 holding 0.0%
- EUR/USD 12-09 05:39 price 1.08644 holding -0.0%
- EUR/USD 12-09 05:40 price 1.08644 holding -0.0%
- EUR/USD 12-09 05:41 price 1.08606 sell closed by broker stop/TP; P/L -6.9000
- EUR/GBP 12-09 05:39 price 0.83468 holding SHORT -0.0%
- EUR/GBP 12-09 05:40 price 0.83468 holding SHORT -0.0%
- EUR/GBP 12-09 05:41 price 0.83468 holding SHORT -0.0%
