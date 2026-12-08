# Bot report (generated 2026-12-08 13:24 UTC)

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
| Bitcoin 15m | 12-08 13:24 | 1420 | 2 | 0 | 11 | 27 | -12.03 | yes |
| USD/JPY | 12-08 13:24 | 1359 | 3 | 1 | 69 | 30 | -1.29 | yes |
| GBP/USD | 12-08 13:24 | 1359 | 5 | 0 | 66 | 35 | +0.07 | yes |
| EUR/USD | 12-08 13:24 | 1359 | 3 | 0 | 64 | 38 | +0.00 |  |
| EUR/GBP | 12-08 13:24 | 1359 | 2 | 0 | 61 | 26 | -0.92 |  |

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
- EUR/USD: short -0.03%
- EUR/USD: long +0.16%
- EUR/USD: long -0.01%
- EUR/USD: short -0.06%
- EUR/USD: short -0.04%
- EUR/USD totals: long 33 trades -0.44%, short 31 trades +0.44%
- EUR/GBP: short -0.08%
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.09%
- EUR/GBP: long -0.05%
- EUR/GBP: short -0.06%
- EUR/GBP totals: long 36 trades -0.68%, short 25 trades -0.24%

## Account (latest hourly snapshot)
- 2026-12-08 12:40 UTC Oanda: balance 723.9397, equity 731.3232, free 95.7982
- 2026-12-08 13:21 UTC AlpacaCrypto: balance 885.68, equity 976.2, free 885.68

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-08 08:37,GBP/USD,buy,4084,1.29904,1.29858,-0.0354,10000.0,,10000,filled,conf 3
- 2026-12-08 09:11,EUR/USD,short,4108,1.08556,1.08494,-0.0571,2500.0,,2500,filled,conf 4
- 2026-12-08 10:24,USD/JPY,buy,4114,160.553,160.545,-0.005,10000.0,,10000,filled,conf 4
- 2026-12-08 10:24,GBP/USD,sell,broker,,1.30031,,,,,filled,closed by broker stop/TP; P/L 17.3000
- 2026-12-08 11:14,EUR/USD,cover,broker,,1.08595,,,,,filled,closed by broker stop/TP; P/L -2.5250
- 2026-12-08 11:14,EUR/GBP,short,4124,0.83451,0.83448,-0.0036,2500.0,,2500,filled,conf 2
- 2026-12-08 13:00,EUR/GBP,cover,broker,,0.83504,,,,,filled,closed by broker stop/TP; P/L -1.8369
- 2026-12-08 13:24,GBP/USD,short,4134,1.29896,1.29884,-0.0092,2500.0,,2500,filled,conf 4

## Recent Gemini decisions
- 2026-12-08 08:37,GBP/USD,buy,long,1.29904,0.00017,1.299239,1.299097,1.299165,49.3,0.000562,2,3,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Price sits below key EMAs with neu
- 2026-12-08 09:11,EUR/USD,short,short,1.08556,0.00014,1.086311,1.086546,1.086643,35.4,0.000504,3,4,a 0.14% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Strong downtrend in
- 2026-12-08 10:24,USD/JPY,buy,long,160.553,0.014,160.5634,160.5286,160.4726,54.9,0.0596,3,4,+0.11% (take profit) or -0.07% (stop loss); set from recent volatility,Trend is bullish; but price is below E
- 2026-12-08 11:14,EUR/GBP,short,short,0.83451,0.00012,0.835064,0.835618,0.83604,16.2,0.000278,2,2,a 0.10% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,RSI at 16.2 indicate
- 2026-12-08 13:24,GBP/USD,short,short,1.29896,0.00016,1.299095,1.299228,1.29923,47.3,0.000713,3,4,a 0.16% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,Price bounced off lo

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-08 13:22 price 47465.93 holding 0.5%
- Bitcoin 15m 12-08 13:23 price 47455.25 holding 0.5%
- Bitcoin 15m 12-08 13:24 price 47457.25 holding 0.5%
- USD/JPY 12-08 13:22 price 160.636 holding 0.1%
- USD/JPY 12-08 13:23 price 160.636 holding 0.1%
- USD/JPY 12-08 13:24 price 160.636 holding 0.1%
- GBP/USD 12-08 13:22 price 1.29896 no_trade re-entry cooldown
- GBP/USD 12-08 13:23 price 1.29896 no_trade re-entry cooldown
- GBP/USD 12-08 13:24 price 1.29896 short conf 4: Price bounced off lows with subtle momentum fading despite bearish alignment | 250
- EUR/USD 12-08 13:22 price 1.08455 no_trade re-entry cooldown
- EUR/USD 12-08 13:23 price 1.08455 no_trade re-entry cooldown
- EUR/USD 12-08 13:24 price 1.08455 no_trade re-entry cooldown
- EUR/GBP 12-08 13:22 price 0.83493 no_trade re-entry cooldown
- EUR/GBP 12-08 13:23 price 0.83493 no_trade re-entry cooldown
- EUR/GBP 12-08 13:24 price 0.83493 no_trade re-entry cooldown
