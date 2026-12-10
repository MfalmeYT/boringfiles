# Bot report (generated 2026-12-10 01:42 UTC)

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
| Bitcoin 15m | 12-10 01:42 | 1438 | 3 | 0 | 15 | 27 | -16.82 |  |
| USD/JPY | 12-10 01:42 | 1377 | 4 | 0 | 74 | 34 | -0.88 | yes |
| GBP/USD | 12-10 01:42 | 1377 | 3 | 0 | 70 | 34 | -0.19 | yes |
| EUR/USD | 12-10 01:42 | 1377 | 5 | 0 | 70 | 34 | -0.54 | yes |
| EUR/GBP | 12-10 01:42 | 1377 | 2 | 0 | 65 | 26 | -0.99 |  |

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
- Bitcoin 15m: long -2.55%
- Bitcoin 15m: long -2.41%
- Bitcoin 15m: long +2.67%
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- USD/JPY: long +0.11%
- USD/JPY: long +0.13%
- USD/JPY: long +0.12%
- USD/JPY: long -0.06%
- USD/JPY: long +0.12%
- USD/JPY totals: long 41 trades -0.42%, short 33 trades -0.46%
- GBP/USD: long +0.10%
- GBP/USD: short -0.10%
- GBP/USD: long +0.01%
- GBP/USD: long -0.07%
- GBP/USD: long -0.10%
- GBP/USD totals: long 34 trades -0.68%, short 36 trades +0.49%
- EUR/USD: long -0.07%
- EUR/USD: long -0.05%
- EUR/USD: short -0.06%
- EUR/USD: long -0.09%
- EUR/USD: short -0.17%
- EUR/USD totals: long 37 trades -0.75%, short 33 trades +0.20%
- EUR/GBP: short -0.06%
- EUR/GBP: long -0.09%
- EUR/GBP: short -0.01%
- EUR/GBP: short +0.09%
- EUR/GBP: short -0.07%
- EUR/GBP totals: long 37 trades -0.77%, short 28 trades -0.22%

## Account (latest hourly snapshot)
- 2026-12-10 00:45 UTC AlpacaCrypto: balance 884.75, equity 975.27, free 884.75
- 2026-12-10 01:03 UTC Oanda: balance 658.2655, equity 655.1683, free 79.2108

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-09 19:08,Bitcoin 15m,sell,84201101-7ad3-4c24-8b7b-a7bb06ecc1f2,49606.117,49798.309,0.3874,0.000868837,0.000868837,,filled,STOP LOSS (-2.1%)
- 2026-12-09 20:15,EUR/USD,short,4303,1.08732,1.08715,-0.0156,10000.0,,10000,filled,conf 3
- 2026-12-09 21:06,GBP/USD,buy,4309,1.30547,1.30485,-0.0475,5000.0,,5000,filled,conf 5
- 2026-12-09 21:45,EUR/USD,cover,4315,1.0892,1.08932,0.011,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (-0.2%)
- 2026-12-09 22:46,Bitcoin 15m,buy,6c150056-23d7-4362-b939-b41bdfc302c6,50262.73,50271.3,0.0171,0.000877657,,45,filled,conf 5
- 2026-12-09 23:00,USD/JPY,short,4320,161.05,161.03,-0.0124,5000.0,,5000,filled,conf 4
- 2026-12-10 01:41,Bitcoin 15m,sell,68658818-0c7b-4ba3-9610-422961e4a982,49249.7265,49217.779,-0.0649,0.000875462,0.000875462,,filled,STOP LOSS (-2.0%)
- 2026-12-10 01:42,EUR/USD,buy,4328,1.08816,1.08815,-0.0009,2500.0,,2500,filled,conf 3

## Recent Gemini decisions
- 2026-12-09 20:15,EUR/USD,short,short,1.08732,0.00014,1.086487,1.086796,1.086957,51.6,0.001524,2,3,a 0.42% fall (take profit) or a 0.28% rise (stop loss); set from recent volatility,Price above EMA50 c
- 2026-12-09 21:06,GBP/USD,buy,long,1.30547,0.00017,1.303689,1.303611,1.303439,56.3,0.001745,3,5,+0.40% (take profit) or -0.27% (stop loss); set from recent volatility,Bullish alignment and fresh crosso
- 2026-12-09 22:46,Bitcoin 15m,buy,long,50262.73,10.291,50148.277,50139.755,49802.162,54.6,375.455,3,5,+3.00% (take profit) or -2.00% (stop loss),Bullish EMA crossover with price resting firmly above tr
- 2026-12-09 23:00,USD/JPY,short,short,161.05,0.016,161.0842,161.1431,161.1616,41.1,0.1139,3,4,a 0.21% fall (take profit) or a 0.14% rise (stop loss); set from recent volatility,Downtrend intact with be
- 2026-12-10 01:42,EUR/USD,buy,long,1.08816,0.00014,1.088462,1.088421,1.087967,48.8,0.000852,3,3,+0.23% (take profit) or -0.16% (stop loss); set from recent volatility,Weak momentum with price below EMA

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-10 01:40 price 49293.8 holding -1.9%
- Bitcoin 15m 12-10 01:41 price 49249.73 sell STOP LOSS (-2.0%)
- Bitcoin 15m 12-10 01:42 price 49251.68 no_trade score below 2
- USD/JPY 12-10 01:40 price 160.91 holding SHORT 0.1%
- USD/JPY 12-10 01:41 price 160.91 holding SHORT 0.1%
- USD/JPY 12-10 01:42 price 160.91 holding SHORT 0.1%
- GBP/USD 12-10 01:40 price 1.30382 holding -0.1%
- GBP/USD 12-10 01:41 price 1.30382 holding -0.1%
- GBP/USD 12-10 01:42 price 1.30382 holding -0.1%
- EUR/USD 12-10 01:40 price 1.08816 no_trade max 3 open positions reached
- EUR/USD 12-10 01:41 price 1.08816 no_trade max 3 open positions reached
- EUR/USD 12-10 01:42 price 1.08816 buy conf 3: Weak momentum with price below EMA9 and EMA21 despite background trend | 2500 unit
- EUR/GBP 12-10 01:40 price 0.83458 no_trade max 3 open positions reached
- EUR/GBP 12-10 01:41 price 0.83458 no_trade max 3 open positions reached
- EUR/GBP 12-10 01:42 price 0.83458 no_trade max 3 open positions reached
