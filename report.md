# Bot report (generated 2026-12-10 05:15 UTC)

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
| Bitcoin 15m | 12-10 05:15 | 1438 | 3 | 0 | 15 | 27 | -16.82 |  |
| USD/JPY | 12-10 05:15 | 1377 | 4 | 0 | 74 | 34 | -0.88 | yes |
| GBP/USD | 12-10 05:15 | 1377 | 4 | 0 | 71 | 34 | -0.40 | yes |
| EUR/USD | 12-10 05:15 | 1377 | 4 | 0 | 71 | 34 | -0.59 |  |
| EUR/GBP | 12-10 05:15 | 1377 | 3 | 0 | 65 | 26 | -0.99 | yes |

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
- GBP/USD: short -0.10%
- GBP/USD: long +0.01%
- GBP/USD: long -0.07%
- GBP/USD: long -0.10%
- GBP/USD: long -0.20%
- GBP/USD totals: long 35 trades -0.89%, short 36 trades +0.49%
- EUR/USD: long -0.05%
- EUR/USD: short -0.06%
- EUR/USD: long -0.09%
- EUR/USD: short -0.17%
- EUR/USD: long -0.05%
- EUR/USD totals: long 38 trades -0.79%, short 33 trades +0.20%
- EUR/GBP: short -0.06%
- EUR/GBP: long -0.09%
- EUR/GBP: short -0.01%
- EUR/GBP: short +0.09%
- EUR/GBP: short -0.07%
- EUR/GBP totals: long 37 trades -0.77%, short 28 trades -0.22%

## Account (latest hourly snapshot)
- 2026-12-10 04:41 UTC AlpacaCrypto: balance 927.73, equity 974.22, free 927.73
- 2026-12-10 04:59 UTC Oanda: balance 646.0905, equity 642.9714, free 121.0364

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-09 22:46,Bitcoin 15m,buy,6c150056-23d7-4362-b939-b41bdfc302c6,50262.73,50271.3,0.0171,0.000877657,,45,filled,conf 5
- 2026-12-09 23:00,USD/JPY,short,4320,161.05,161.03,-0.0124,5000.0,,5000,filled,conf 4
- 2026-12-10 01:41,Bitcoin 15m,sell,68658818-0c7b-4ba3-9610-422961e4a982,49249.7265,49217.779,-0.0649,0.000875462,0.000875462,,filled,STOP LOSS (-2.0%)
- 2026-12-10 01:42,EUR/USD,buy,4328,1.08816,1.08815,-0.0009,2500.0,,2500,filled,conf 3
- 2026-12-10 02:15,GBP/USD,sell,4334,1.3028,1.30274,-0.0046,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.2%)
- 2026-12-10 02:16,EUR/GBP,buy,4338,0.83475,0.83475,0.0,5000.0,,5000,filled,conf 4
- 2026-12-10 04:30,EUR/USD,sell,4344,1.08765,1.0875,-0.0138,2500.0,2500.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-10 05:15,GBP/USD,short,4352,1.30384,1.30375,-0.0069,1250.0,,1250,filled,conf 3

## Recent Gemini decisions
- 2026-12-09 22:46,Bitcoin 15m,buy,long,50262.73,10.291,50148.277,50139.755,49802.162,54.6,375.455,3,5,+3.00% (take profit) or -2.00% (stop loss),Bullish EMA crossover with price resting firmly above tr
- 2026-12-09 23:00,USD/JPY,short,short,161.05,0.016,161.0842,161.1431,161.1616,41.1,0.1139,3,4,a 0.21% fall (take profit) or a 0.14% rise (stop loss); set from recent volatility,Downtrend intact with be
- 2026-12-10 01:42,EUR/USD,buy,long,1.08816,0.00014,1.088462,1.088421,1.087967,48.8,0.000852,3,3,+0.23% (take profit) or -0.16% (stop loss); set from recent volatility,Weak momentum with price below EMA
- 2026-12-10 02:16,EUR/GBP,buy,long,0.83475,0.00012,0.834674,0.834555,0.834366,56.9,0.000296,3,4,+0.11% (take profit) or -0.07% (stop loss); set from recent volatility,Bullish EMA alignment and RSI supp
- 2026-12-10 05:15,GBP/USD,short,short,1.30384,0.00016,1.30353,1.303714,1.303814,50.6,0.000699,2,3,a 0.16% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,Price is above EMA50

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-10 05:13 price 48768.86 no_trade score below 2
- Bitcoin 15m 12-10 05:14 price 48749.21 no_trade score below 2
- Bitcoin 15m 12-10 05:15 price 48754.47 no_trade score below 2
- USD/JPY 12-10 05:13 price 161.088 holding SHORT -0.0%
- USD/JPY 12-10 05:14 price 161.088 holding SHORT -0.0%
- USD/JPY 12-10 05:15 price 160.902 holding SHORT 0.1%
- GBP/USD 12-10 05:13 price 1.3032 no_trade re-entry cooldown
- GBP/USD 12-10 05:14 price 1.3032 no_trade re-entry cooldown
- GBP/USD 12-10 05:15 price 1.30384 short conf 3: Price is above EMA50 with neutral RSI; limiting downward momentum. | 1250 units (r
- EUR/USD 12-10 05:13 price 1.0877 no_trade re-entry cooldown
- EUR/USD 12-10 05:14 price 1.0877 no_trade re-entry cooldown
- EUR/USD 12-10 05:15 price 1.08848 no_trade re-entry cooldown
- EUR/GBP 12-10 05:13 price 0.83464 holding -0.0%
- EUR/GBP 12-10 05:14 price 0.83464 holding -0.0%
- EUR/GBP 12-10 05:15 price 0.83482 holding 0.0%
