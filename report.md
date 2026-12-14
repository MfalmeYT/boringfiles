# Bot report (generated 2026-12-14 02:07 UTC)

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
| Bitcoin 15m | 12-14 02:07 | 1440 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-14 02:07 | 188 | 1 | 0 | 82 | 32 | -1.25 |  |
| GBP/USD | 12-14 02:07 | 188 | 1 | 0 | 78 | 33 | -0.35 |  |
| EUR/USD | 12-14 02:07 | 188 | 1 | 0 | 76 | 36 | -0.51 | yes |
| EUR/GBP | 12-14 02:07 | 188 | 1 | 0 | 72 | 26 | -1.14 | yes |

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
- GBP/USD: short +0.32%
- GBP/USD: short -0.11%
- GBP/USD: long -0.14%
- GBP/USD: short -0.02%
- GBP/USD: long -0.06%
- GBP/USD totals: long 38 trades -1.19%, short 40 trades +0.84%
- EUR/USD: short +0.17%
- EUR/USD: short -0.14%
- EUR/USD: short +0.05%
- EUR/USD: long -0.14%
- EUR/USD: short +0.13%
- EUR/USD totals: long 39 trades -0.93%, short 37 trades +0.42%
- EUR/GBP: short -0.06%
- EUR/GBP: long -0.09%
- EUR/GBP: short -0.00%
- EUR/GBP: long +0.09%
- EUR/GBP: short +0.02%
- EUR/GBP totals: long 40 trades -0.81%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-14 01:58 UTC AlpacaCrypto: balance 926.62, equity 971.81, free 926.62
- 2026-12-14 01:35 UTC Oanda: balance 584.3077, equity 586.6883, free 32.7863

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-12 00:06,Bitcoin 15m,buy,7c79e624-53b5-4295-afb7-1c9b4656581b,47277.703,47265.416,-0.026,0.000933563,,45,filled,conf 4
- 2026-12-13 23:00,USD/JPY,buy,4703,161.408,161.424,0.0099,10000.0,,10000,filled,conf 4
- 2026-12-13 23:00,GBP/USD,buy,4713,1.29222,1.29235,0.0101,1250.0,,1250,filled,conf 4
- 2026-12-14 00:06,Bitcoin 15m,sell,f196552b-1f41-4aae-bebb-1d49afd6d8c4,47607.425,47595.16,-0.0258,0.000931229,0.000931229,,filled,TIME STOP (48h; 0.7%)
- 2026-12-14 00:45,GBP/USD,sell,4767,1.29146,1.29131,-0.0116,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-14 00:52,EUR/USD,short,4773,1.07829,1.07829,0.0,2500.0,,2500,filled,conf 4
- 2026-12-14 02:02,USD/JPY,sell,broker,,161.326,,,,,filled,closed by broker stop/TP; P/L -6.1352
- 2026-12-14 02:07,EUR/GBP,buy,4821,0.83509,0.83511,0.0024,5000.0,,5000,filled,conf 4

## Recent Gemini decisions
- 2026-12-12 00:06,Bitcoin 15m,buy,long,47277.7,8.9,46908.17,46787.942,46719.454,70.4,189.02,2,4,+3.00% (take profit) or -2.00% (stop loss),Strong uptrend across EMAs; but RSI is overbought at 70.4
- 2026-12-13 23:00,USD/JPY,buy,long,161.408,0.026,161.3986,161.3776,161.3497,59.0,0.0491,3,4,+0.09% (take profit) or -0.06% (stop loss); set from recent volatility,Strong EMA alignment and trend; but re
- 2026-12-13 23:00,GBP/USD,buy,long,1.29222,0.00037,1.292075,1.29194,1.292313,52.9,0.000553,2,4,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Bullish momentum is steady despite 
- 2026-12-14 00:52,EUR/USD,short,short,1.07829,0.00014,1.078546,1.078592,1.078879,44.2,0.000499,3,4,a 0.14% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,All indicators alig
- 2026-12-14 02:07,EUR/GBP,buy,long,0.83509,0.00013,0.834965,0.834953,0.834955,54.4,0.00026,3,4,+0.09% (take profit) or -0.06% (stop loss); set from recent volatility,Extremely tight range limits moment

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-14 02:05 price 47166.4 no_trade score below 2
- Bitcoin 15m 12-14 02:06 price 47196.54 no_trade score below 2
- Bitcoin 15m 12-14 02:07 price 47225.25 no_trade score below 2
- USD/JPY 12-14 02:05 price 161.362 no_trade re-entry cooldown
- USD/JPY 12-14 02:06 price 161.362 no_trade re-entry cooldown
- USD/JPY 12-14 02:07 price 161.362 no_trade re-entry cooldown
- GBP/USD 12-14 02:05 price 1.29086 no_trade re-entry cooldown
- GBP/USD 12-14 02:06 price 1.29086 no_trade re-entry cooldown
- GBP/USD 12-14 02:07 price 1.29086 no_trade re-entry cooldown
- EUR/USD 12-14 02:05 price 1.07798 holding SHORT 0.0%
- EUR/USD 12-14 02:06 price 1.07798 holding SHORT 0.0%
- EUR/USD 12-14 02:07 price 1.07798 holding SHORT 0.0%
- EUR/GBP 12-14 02:05 price 0.83509 no_trade Gemini cooldown
- EUR/GBP 12-14 02:06 price 0.83509 no_trade Gemini cooldown
- EUR/GBP 12-14 02:07 price 0.83509 buy conf 4: Extremely tight range limits momentum despite positive EMA alignment | 5000 units 
