# Bot report (generated 2026-12-14 07:25 UTC)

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
| Bitcoin 15m | 12-14 07:25 | 1440 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-14 07:25 | 506 | 2 | 0 | 83 | 33 | -1.13 |  |
| GBP/USD | 12-14 07:25 | 506 | 3 | 0 | 79 | 33 | -0.42 | yes |
| EUR/USD | 12-14 07:25 | 506 | 1 | 0 | 77 | 35 | -0.57 |  |
| EUR/GBP | 12-14 07:25 | 506 | 1 | 0 | 73 | 26 | -1.17 |  |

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
- USD/JPY: short +0.13%
- USD/JPY: short -0.04%
- USD/JPY: long -0.05%
- USD/JPY: long +0.11%
- USD/JPY totals: long 46 trades -0.68%, short 37 trades -0.45%
- GBP/USD: short -0.11%
- GBP/USD: long -0.14%
- GBP/USD: short -0.02%
- GBP/USD: long -0.06%
- GBP/USD: short -0.07%
- GBP/USD totals: long 38 trades -1.19%, short 41 trades +0.78%
- EUR/USD: short -0.14%
- EUR/USD: short +0.05%
- EUR/USD: long -0.14%
- EUR/USD: short +0.13%
- EUR/USD: short -0.06%
- EUR/USD totals: long 39 trades -0.93%, short 38 trades +0.36%
- EUR/GBP: long -0.09%
- EUR/GBP: short -0.00%
- EUR/GBP: long +0.09%
- EUR/GBP: short +0.02%
- EUR/GBP: long -0.03%
- EUR/GBP totals: long 41 trades -0.84%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-14 06:30 UTC Oanda: balance 581.9603, equity 581.9603, free 581.9603
- 2026-12-14 06:53 UTC AlpacaCrypto: balance 926.62, equity 972.15, free 926.62

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-14 02:07,EUR/GBP,buy,4821,0.83509,0.83511,0.0024,5000.0,,5000,filled,conf 4
- 2026-12-14 03:45,GBP/USD,short,4829,1.29112,1.29102,-0.0077,2500.0,,2500,filled,conf 4
- 2026-12-14 04:25,GBP/USD,cover,broker,,1.29198,,,,,filled,closed by broker stop/TP; P/L -2.4000
- 2026-12-14 04:30,EUR/USD,cover,4837,1.07893,1.07902,0.0083,2500.0,2500.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-14 05:00,EUR/GBP,sell,4841,0.83486,0.83477,-0.0108,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-14 05:02,USD/JPY,buy,4843,161.406,161.423,0.0105,10000.0,,10000,filled,conf 4
- 2026-12-14 06:13,USD/JPY,sell,broker,,161.59,,,,,filled,closed by broker stop/TP; P/L 10.2310
- 2026-12-14 07:25,GBP/USD,short,4851,1.2918,1.29072,-0.0836,5000.0,,5000,filled,conf 3

## Recent Gemini decisions
- 2026-12-14 00:52,EUR/USD,short,short,1.07829,0.00014,1.078546,1.078592,1.078879,44.2,0.000499,3,4,a 0.14% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,All indicators alig
- 2026-12-14 02:07,EUR/GBP,buy,long,0.83509,0.00013,0.834965,0.834953,0.834955,54.4,0.00026,3,4,+0.09% (take profit) or -0.06% (stop loss); set from recent volatility,Extremely tight range limits moment
- 2026-12-14 03:45,GBP/USD,short,short,1.29112,0.00015,1.291155,1.291364,1.291775,43.2,0.000481,3,4,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Trend indicators al
- 2026-12-14 05:02,USD/JPY,buy,long,161.406,0.013,161.4028,161.4025,161.3875,50.9,0.0551,3,4,+0.10% (take profit) or -0.07% (stop loss); set from recent volatility,Fresh bull crossover with trend suppor
- 2026-12-14 07:25,GBP/USD,short,short,1.2918,0.00016,1.291587,1.291587,1.291756,53.5,0.000472,2,3,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Price is above the t

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-14 07:23 price 47355.28 no_trade score below 2
- Bitcoin 15m 12-14 07:24 price 47312.68 no_trade score below 2
- Bitcoin 15m 12-14 07:25 price 47286.83 no_trade score below 2
- USD/JPY 12-14 07:23 price 161.596 no_trade re-entry cooldown
- USD/JPY 12-14 07:24 price 161.596 no_trade re-entry cooldown
- USD/JPY 12-14 07:25 price 161.596 no_trade re-entry cooldown
- GBP/USD 12-14 07:23 price 1.2918 no_trade re-entry cooldown
- GBP/USD 12-14 07:24 price 1.2918 no_trade re-entry cooldown
- GBP/USD 12-14 07:25 price 1.2918 short conf 3: Price is above the trend EMA with mixed short signals. | 5000 units (reduced for m
- EUR/USD 12-14 07:23 price 1.07865 no_trade no long or short setup
- EUR/USD 12-14 07:24 price 1.07865 no_trade no long or short setup
- EUR/USD 12-14 07:25 price 1.07865 no_trade no long or short setup
- EUR/GBP 12-14 07:23 price 0.83501 no_trade re-entry cooldown
- EUR/GBP 12-14 07:24 price 0.83501 no_trade re-entry cooldown
- EUR/GBP 12-14 07:25 price 0.83501 no_trade re-entry cooldown
