# Bot report (generated 2026-12-09 00:31 UTC)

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
| Bitcoin 15m | 12-09 00:31 | 1440 | 1 | 0 | 12 | 25 | -14.44 |  |
| USD/JPY | 12-09 00:31 | 1379 | 3 | 1 | 70 | 31 | -1.18 | yes |
| GBP/USD | 12-09 00:31 | 1379 | 4 | 0 | 67 | 34 | -0.03 | yes |
| EUR/USD | 12-09 00:31 | 1379 | 4 | 0 | 66 | 36 | -0.16 |  |
| EUR/GBP | 12-09 00:31 | 1379 | 4 | 0 | 62 | 26 | -1.00 | yes |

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
- USD/JPY: long -0.08%
- USD/JPY: short +0.16%
- USD/JPY: long -0.05%
- USD/JPY: long +0.14%
- USD/JPY: long +0.11%
- USD/JPY totals: long 37 trades -0.72%, short 33 trades -0.46%
- GBP/USD: short -0.05%
- GBP/USD: short +0.10%
- GBP/USD: short -0.04%
- GBP/USD: long +0.10%
- GBP/USD: short -0.10%
- GBP/USD totals: long 31 trades -0.52%, short 36 trades +0.49%
- EUR/USD: long -0.01%
- EUR/USD: short -0.06%
- EUR/USD: short -0.04%
- EUR/USD: long -0.10%
- EUR/USD: long -0.07%
- EUR/USD totals: long 35 trades -0.60%, short 31 trades +0.44%
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.09%
- EUR/GBP: long -0.05%
- EUR/GBP: short -0.06%
- EUR/GBP: long -0.09%
- EUR/GBP totals: long 37 trades -0.77%, short 25 trades -0.24%

## Account (latest hourly snapshot)
- 2026-12-09 00:10 UTC AlpacaCrypto: balance 928.71, equity 974.81, free 928.71
- 2026-12-09 00:28 UTC Oanda: balance 707.1320, equity 700.5396, free 70.7298

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-08 16:00,EUR/GBP,buy,4148,0.83586,0.83584,-0.0024,10000.0,,10000,filled,conf 4
- 2026-12-08 16:02,Bitcoin 15m,sell,6bc726a6-b446-4f9c-b1ac-6b8e25ef042a,46290.317,46286.922,-0.0073,0.000932113,0.000932113,,filled,STOP LOSS (-2.0%)
- 2026-12-08 17:33,GBP/USD,buy,4156,1.30127,1.30132,0.0038,2500.0,,2500,filled,conf 5
- 2026-12-08 18:20,EUR/USD,buy,4194,1.0867,1.08665,-0.0046,10000.0,,10000,filled,conf 4
- 2026-12-08 18:20,EUR/GBP,sell,broker,,0.83513,,,,,filled,closed by broker stop/TP; P/L -9.3295
- 2026-12-08 18:21,USD/JPY,buy,4200,160.74,160.745,0.0031,5000.0,,5000,filled,conf 4
- 2026-12-09 00:30,EUR/USD,sell,4207,1.08598,1.0859,-0.0074,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-09 00:31,EUR/GBP,short,4211,0.83472,0.83467,-0.006,5000.0,,5000,filled,conf 4

## Recent Gemini decisions
- 2026-12-08 16:00,EUR/GBP,buy,long,0.83586,0.00011,0.835424,0.835333,0.835577,59.9,0.000355,3,4,+0.13% (take profit) or -0.08% (stop loss); set from recent volatility,Bullish momentum present; but pric
- 2026-12-08 17:33,GBP/USD,buy,long,1.30127,0.00014,1.300545,1.30001,1.299612,64.2,0.000736,3,5,+0.17% (take profit) or -0.11% (stop loss); set from recent volatility,Strong EMA alignment; bullish momen
- 2026-12-08 18:20,EUR/USD,buy,long,1.0867,0.00014,1.086714,1.08627,1.086039,55.5,0.000637,3,4,+0.18% (take profit) or -0.12% (stop loss); set from recent volatility,Trend is bullish but recent price ac
- 2026-12-08 18:21,USD/JPY,buy,long,160.74,0.013,160.7091,160.6854,160.6193,57.7,0.0656,3,4,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,Bullish alignment and momentum; but fla
- 2026-12-09 00:31,EUR/GBP,short,short,0.83472,0.0001,0.83478,0.834856,0.835093,40.5,0.000194,3,4,a 0.07% fall (take profit) or a 0.05% rise (stop loss); set from recent volatility,All 3 trend condition

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-09 00:29 price 47413.29 no_trade paused after 3 losses in a row
- Bitcoin 15m 12-09 00:30 price 47402.91 no_trade paused after 3 losses in a row
- Bitcoin 15m 12-09 00:31 price 47402.02 no_trade paused after 3 losses in a row
- USD/JPY 12-09 00:29 price 160.817 holding 0.0%
- USD/JPY 12-09 00:30 price 160.844 holding 0.1%
- USD/JPY 12-09 00:31 price 160.844 holding 0.1%
- GBP/USD 12-09 00:29 price 1.30136 holding 0.0%
- GBP/USD 12-09 00:30 price 1.301 holding -0.0%
- GBP/USD 12-09 00:31 price 1.301 holding -0.0%
- EUR/USD 12-09 00:29 price 1.08643 holding -0.0%
- EUR/USD 12-09 00:30 price 1.08598 sell SIGNAL EXIT; score 0/3 (-0.1%)
- EUR/USD 12-09 00:31 price 1.08598 no_trade re-entry cooldown
- EUR/GBP 12-09 00:29 price 0.83482 no_trade max 3 open positions reached
- EUR/GBP 12-09 00:30 price 0.83472 no_trade max 3 open positions reached
- EUR/GBP 12-09 00:31 price 0.83472 short conf 4: All 3 trend conditions align; but recent price action is flat. | 5000 units (reduc
