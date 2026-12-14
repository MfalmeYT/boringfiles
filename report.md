# Bot report (generated 2026-12-14 04:32 UTC)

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
| Bitcoin 15m | 12-14 04:32 | 1440 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-14 04:32 | 333 | 1 | 0 | 82 | 32 | -1.25 |  |
| GBP/USD | 12-14 04:32 | 333 | 2 | 0 | 79 | 33 | -0.42 |  |
| EUR/USD | 12-14 04:32 | 333 | 1 | 0 | 77 | 35 | -0.57 |  |
| EUR/GBP | 12-14 04:32 | 333 | 1 | 0 | 72 | 26 | -1.14 | yes |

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
- USD/JPY: long -0.11%
- USD/JPY: short -0.04%
- USD/JPY: short +0.13%
- USD/JPY: short -0.04%
- USD/JPY: long -0.05%
- USD/JPY totals: long 45 trades -0.79%, short 37 trades -0.45%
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
- EUR/GBP: short -0.06%
- EUR/GBP: long -0.09%
- EUR/GBP: short -0.00%
- EUR/GBP: long +0.09%
- EUR/GBP: short +0.02%
- EUR/GBP totals: long 40 trades -0.81%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-14 03:56 UTC AlpacaCrypto: balance 926.62, equity 971.72, free 926.62
- 2026-12-14 04:32 UTC Oanda: balance 573.9475, equity 573.0430, free 303.2980

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-14 00:06,Bitcoin 15m,sell,f196552b-1f41-4aae-bebb-1d49afd6d8c4,47607.425,47595.16,-0.0258,0.000931229,0.000931229,,filled,TIME STOP (48h; 0.7%)
- 2026-12-14 00:45,GBP/USD,sell,4767,1.29146,1.29131,-0.0116,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-14 00:52,EUR/USD,short,4773,1.07829,1.07829,0.0,2500.0,,2500,filled,conf 4
- 2026-12-14 02:02,USD/JPY,sell,broker,,161.326,,,,,filled,closed by broker stop/TP; P/L -6.1352
- 2026-12-14 02:07,EUR/GBP,buy,4821,0.83509,0.83511,0.0024,5000.0,,5000,filled,conf 4
- 2026-12-14 03:45,GBP/USD,short,4829,1.29112,1.29102,-0.0077,2500.0,,2500,filled,conf 4
- 2026-12-14 04:25,GBP/USD,cover,broker,,1.29198,,,,,filled,closed by broker stop/TP; P/L -2.4000
- 2026-12-14 04:30,EUR/USD,cover,4837,1.07893,1.07902,0.0083,2500.0,2500.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)

## Recent Gemini decisions
- 2026-12-13 23:00,USD/JPY,buy,long,161.408,0.026,161.3986,161.3776,161.3497,59.0,0.0491,3,4,+0.09% (take profit) or -0.06% (stop loss); set from recent volatility,Strong EMA alignment and trend; but re
- 2026-12-13 23:00,GBP/USD,buy,long,1.29222,0.00037,1.292075,1.29194,1.292313,52.9,0.000553,2,4,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Bullish momentum is steady despite 
- 2026-12-14 00:52,EUR/USD,short,short,1.07829,0.00014,1.078546,1.078592,1.078879,44.2,0.000499,3,4,a 0.14% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,All indicators alig
- 2026-12-14 02:07,EUR/GBP,buy,long,0.83509,0.00013,0.834965,0.834953,0.834955,54.4,0.00026,3,4,+0.09% (take profit) or -0.06% (stop loss); set from recent volatility,Extremely tight range limits moment
- 2026-12-14 03:45,GBP/USD,short,short,1.29112,0.00015,1.291155,1.291364,1.291775,43.2,0.000481,3,4,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Trend indicators al

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-14 04:30 price 47243.73 no_trade score below 2
- Bitcoin 15m 12-14 04:31 price 47219.94 no_trade score below 2
- Bitcoin 15m 12-14 04:32 price 47181.25 no_trade score below 2
- USD/JPY 12-14 04:30 price 161.391 no_trade re-entry cooldown
- USD/JPY 12-14 04:31 price 161.391 no_trade re-entry cooldown
- USD/JPY 12-14 04:32 price 161.391 no_trade re-entry cooldown
- GBP/USD 12-14 04:30 price 1.2921 no_trade re-entry cooldown
- GBP/USD 12-14 04:31 price 1.2921 no_trade re-entry cooldown
- GBP/USD 12-14 04:32 price 1.2921 no_trade re-entry cooldown
- EUR/USD 12-14 04:30 price 1.07893 cover SIGNAL EXIT; score 0/3 (-0.1%)
- EUR/USD 12-14 04:31 price 1.07893 no_trade re-entry cooldown
- EUR/USD 12-14 04:32 price 1.07893 no_trade re-entry cooldown
- EUR/GBP 12-14 04:30 price 0.83502 holding -0.0%
- EUR/GBP 12-14 04:31 price 0.83502 holding -0.0%
- EUR/GBP 12-14 04:32 price 0.83502 holding -0.0%
