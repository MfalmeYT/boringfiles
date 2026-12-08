# Bot report (generated 2026-12-08 00:01 UTC)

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
| Bitcoin 15m | 12-08 00:01 | 1420 | 2 | 0 | 10 | 30 | -9.47 | yes |
| USD/JPY | 12-08 00:01 | 1359 | 3 | 2 | 68 | 29 | -1.43 |  |
| GBP/USD | 12-08 00:01 | 1359 | 5 | 2 | 63 | 33 | -0.08 | yes |
| EUR/USD | 12-08 00:01 | 1359 | 3 | 0 | 61 | 39 | +0.10 | yes |
| EUR/GBP | 12-08 00:01 | 1359 | 2 | 1 | 59 | 27 | -0.80 |  |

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
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long +2.51%
- Bitcoin 15m: long -2.59%
- USD/JPY: short -0.03%
- USD/JPY: long -0.04%
- USD/JPY: long -0.08%
- USD/JPY: short +0.16%
- USD/JPY: long -0.05%
- USD/JPY totals: long 35 trades -0.96%, short 33 trades -0.46%
- GBP/USD: long -0.02%
- GBP/USD: short -0.02%
- GBP/USD: long -0.07%
- GBP/USD: long -0.13%
- GBP/USD: short -0.05%
- GBP/USD totals: long 30 trades -0.62%, short 33 trades +0.54%
- EUR/USD: short -0.25%
- EUR/USD: long -0.11%
- EUR/USD: short -0.07%
- EUR/USD: short -0.03%
- EUR/USD: long +0.16%
- EUR/USD totals: long 32 trades -0.43%, short 29 trades +0.53%
- EUR/GBP: long +0.08%
- EUR/GBP: long +0.09%
- EUR/GBP: short -0.08%
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.09%
- EUR/GBP totals: long 35 trades -0.63%, short 24 trades -0.17%

## Account (latest hourly snapshot)
- 2026-12-07 23:35 UTC AlpacaCrypto: balance 886.88, equity 976.8, free 886.88
- 2026-12-07 23:53 UTC Oanda: balance 716.8085, equity 715.3803, free 106.6613

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-07 14:54,USD/JPY,cover,broker,,160.247,,,,,filled,closed by broker stop/TP; P/L 8.2170
- 2026-12-07 16:00,GBP/USD,short,4022,1.29947,1.29934,-0.01,5000.0,,5000,filled,conf 3
- 2026-12-07 18:30,GBP/USD,cover,4028,1.30018,1.30028,0.0077,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-07 18:31,Bitcoin 15m,buy,223b8c18-abba-4e86-8673-0971e51f115c,48079.405,48071.16,-0.0171,0.000917476,,45,filled,conf 4
- 2026-12-07 23:00,USD/JPY,buy,4034,160.362,160.381,0.0118,10000.0,,10000,filled,conf 3
- 2026-12-07 23:00,EUR/GBP,sell,broker,,0.83542,,,,,filled,closed by broker stop/TP; P/L -5.7097
- 2026-12-08 00:01,USD/JPY,sell,broker,,160.275,,,,,filled,closed by broker stop/TP; P/L -6.6795
- 2026-12-08 00:01,GBP/USD,short,4042,1.2998,1.29976,-0.0031,5000.0,,5000,filled,conf 3

## Recent Gemini decisions
- 2026-12-07 14:44,EUR/USD,buy,long,1.08633,0.00014,1.086668,1.086246,1.085095,54.6,0.000645,3,4,+0.18% (take profit) or -0.12% (stop loss); set from recent volatility,Bullish trend alignment offset by 
- 2026-12-07 16:00,GBP/USD,short,short,1.29947,0.00014,1.299344,1.299386,1.299401,50.6,0.000825,2,3,a 0.19% fall (take profit) or a 0.13% rise (stop loss); set from recent volatility,Price sits above EM
- 2026-12-07 18:31,Bitcoin 15m,buy,long,48079.4,11.19,47680.91,47477.038,47376.533,61.4,405.786,3,4,+3.00% (take profit) or -2.00% (stop loss),Strong EMA alignment and RSI support upward trend despite m
- 2026-12-07 23:00,USD/JPY,buy,long,160.362,0.023,160.3639,160.3602,160.3993,49.8,0.053,2,3,+0.10% (take profit) or -0.07% (stop loss); set from recent volatility,Price flat below EMA50 with neutral RSI
- 2026-12-08 00:01,GBP/USD,short,short,1.2998,0.00016,1.299657,1.299661,1.299599,53.0,0.000417,2,3,a 0.10% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Price above EMA50 co

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-07 23:59 price 47504.54 holding -1.2%
- Bitcoin 15m 12-08 00:00 price 47402.63 holding -1.4%
- Bitcoin 15m 12-08 00:01 price 47430.71 holding -1.3%
- USD/JPY 12-07 23:59 price 160.36 holding -0.0%
- USD/JPY 12-08 00:00 price 160.334 holding -0.0%
- USD/JPY 12-08 00:01 price 160.275 sell closed by broker stop/TP; P/L -6.6795
- GBP/USD 12-07 23:59 price 1.29959 no_trade max 3 open positions reached
- GBP/USD 12-08 00:00 price 1.2998 no_trade max 3 open positions reached
- GBP/USD 12-08 00:01 price 1.2998 short conf 3: Price above EMA50 contradicts short entry despite favorable fast EMA signal | 5000
- EUR/USD 12-07 23:59 price 1.08688 holding 0.0%
- EUR/USD 12-08 00:00 price 1.08712 holding 0.1%
- EUR/USD 12-08 00:01 price 1.08712 holding 0.1%
- EUR/GBP 12-07 23:59 price 0.83631 no_trade re-entry cooldown
- EUR/GBP 12-08 00:00 price 0.83638 no_trade re-entry cooldown
- EUR/GBP 12-08 00:01 price 0.83638 no_trade re-entry cooldown
