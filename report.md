# Bot report (generated 2026-12-17 23:40 UTC)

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
| Bitcoin 15m | 12-17 23:40 | 1436 | 2 | 0 | 19 | 32 | -19.33 |  |
| USD/JPY | 12-17 23:40 | 1375 | 3 | 0 | 95 | 31 | -1.53 | yes |
| GBP/USD | 12-17 23:40 | 1375 | 4 | 0 | 92 | 37 | +0.14 |  |
| EUR/USD | 12-17 23:40 | 1375 | 4 | 0 | 90 | 40 | +0.64 | yes |
| EUR/GBP | 12-17 23:40 | 1375 | 3 | 0 | 85 | 27 | -1.34 | yes |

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
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long -2.70%
- Bitcoin 15m: long +0.20%
- Bitcoin 15m: long +2.68%
- Bitcoin 15m: long -2.69%
- USD/JPY: long +0.08%
- USD/JPY: long -0.10%
- USD/JPY: long -0.02%
- USD/JPY: long -0.05%
- USD/JPY: short +0.12%
- USD/JPY totals: long 52 trades -0.87%, short 43 trades -0.65%
- GBP/USD: short +0.20%
- GBP/USD: long +0.12%
- GBP/USD: long -0.34%
- GBP/USD: short -0.15%
- GBP/USD: long -0.24%
- GBP/USD totals: long 42 trades -1.73%, short 50 trades +1.87%
- EUR/USD: short +0.18%
- EUR/USD: short -0.11%
- EUR/USD: long +0.17%
- EUR/USD: long +0.19%
- EUR/USD: long +0.25%
- EUR/USD totals: long 44 trades -0.20%, short 46 trades +0.84%
- EUR/GBP: long +0.07%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.08%
- EUR/GBP: long +0.11%
- EUR/GBP: long -0.15%
- EUR/GBP totals: long 52 trades -1.09%, short 33 trades -0.25%

## Account (latest hourly snapshot)
- 2026-12-17 23:00 UTC Oanda: balance 693.6144, equity 692.1778, free 58.0603
- 2026-12-17 23:23 UTC AlpacaCrypto: balance 883.51, equity 972.54, free 883.51

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-17 16:22,USD/JPY,short,5642,161.529,161.485,-0.0272,10000.0,,10000,filled,conf 4
- 2026-12-17 16:57,Bitcoin 15m,buy,307a0a7f-271c-4b9f-8f97-e0381ba97412,45655.375,45673.644296249,0.04,0.000965768,,45,filled,conf 4
- 2026-12-17 20:11,GBP/USD,buy,5652,1.2794,1.27994,0.0422,2500.0,,2500,filled,conf 5
- 2026-12-17 20:11,EUR/USD,sell,broker,,1.07283,,,,,filled,closed by broker stop/TP; P/L 13.6000
- 2026-12-17 23:00,GBP/USD,sell,broker,,1.27638,,,,,filled,closed by broker stop/TP; P/L -8.9000
- 2026-12-17 23:00,EUR/GBP,buy,5663,0.83888,0.8389,0.0024,2500.0,,2500,filled,conf 4
- 2026-12-17 23:39,Bitcoin 15m,sell,3aa59128-d4ba-45a3-ba97-70c3c0b7b79e,44654.187,44613.0,-0.0922,0.000963352,0.000963352,,filled,STOP LOSS (-2.2%)
- 2026-12-17 23:40,EUR/USD,buy,5671,1.07286,1.07315,0.027,2500.0,,2500,filled,conf 4

## Recent Gemini decisions
- 2026-12-17 16:22,USD/JPY,short,short,161.529,0.012,161.4996,161.5725,161.7637,43.8,0.1152,3,4,a 0.21% fall (take profit) or a 0.14% rise (stop loss); set from recent volatility,Favorable alignment and
- 2026-12-17 16:57,Bitcoin 15m,buy,long,45655.38,9.541,45557.867,45497.722,45237.743,56.3,272.961,3,4,+3.00% (take profit) or -2.00% (stop loss),Bullish EMA alignment and healthy RSI support mild upside
- 2026-12-17 20:11,GBP/USD,buy,long,1.2794,0.00015,1.278113,1.277285,1.276823,65.2,0.001014,3,5,+0.24% (take profit) or -0.16% (stop loss); set from recent volatility,Strong bullish alignment across all
- 2026-12-17 23:00,EUR/GBP,buy,long,0.83888,0.00019,0.838762,0.838712,0.838475,52.2,0.000542,3,4,+0.19% (take profit) or -0.13% (stop loss); set from recent volatility,Bullish EMA alignment offset by la
- 2026-12-17 23:40,EUR/USD,buy,long,1.07286,0.00015,1.072646,1.072305,1.071387,62.8,0.000477,3,4,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Uptrend and high score; but low re

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-17 23:38 price 44829.07 holding -1.8%
- Bitcoin 15m 12-17 23:39 price 44654.19 sell STOP LOSS (-2.2%)
- Bitcoin 15m 12-17 23:40 price 44533.73 no_trade score below 2
- USD/JPY 12-17 23:38 price 161.503 holding SHORT -0.0%
- USD/JPY 12-17 23:39 price 161.503 holding SHORT -0.0%
- USD/JPY 12-17 23:40 price 161.503 holding SHORT -0.0%
- GBP/USD 12-17 23:38 price 1.27908 no_trade re-entry cooldown
- GBP/USD 12-17 23:39 price 1.27908 no_trade re-entry cooldown
- GBP/USD 12-17 23:40 price 1.27908 no_trade re-entry cooldown
- EUR/USD 12-17 23:38 price 1.07286 no_trade max 3 open positions reached
- EUR/USD 12-17 23:39 price 1.07286 no_trade max 3 open positions reached
- EUR/USD 12-17 23:40 price 1.07286 buy conf 4: Uptrend and high score; but low recent volatility slows momentum | 2500 units (red
- EUR/GBP 12-17 23:38 price 0.83877 holding -0.0%
- EUR/GBP 12-17 23:39 price 0.83877 holding -0.0%
- EUR/GBP 12-17 23:40 price 0.83877 holding -0.0%
