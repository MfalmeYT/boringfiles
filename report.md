# Bot report (generated 2026-12-14 11:50 UTC)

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
| Bitcoin 15m | 12-14 11:50 | 1440 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-14 11:50 | 771 | 3 | 0 | 83 | 33 | -1.13 | yes |
| GBP/USD | 12-14 11:50 | 771 | 4 | 0 | 80 | 34 | -0.22 | yes |
| EUR/USD | 12-14 11:50 | 771 | 3 | 0 | 78 | 36 | -0.44 | yes |
| EUR/GBP | 12-14 11:50 | 771 | 2 | 0 | 74 | 26 | -1.22 |  |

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
- GBP/USD: long -0.14%
- GBP/USD: short -0.02%
- GBP/USD: long -0.06%
- GBP/USD: short -0.07%
- GBP/USD: short +0.19%
- GBP/USD totals: long 38 trades -1.19%, short 42 trades +0.97%
- EUR/USD: short +0.05%
- EUR/USD: long -0.14%
- EUR/USD: short +0.13%
- EUR/USD: short -0.06%
- EUR/USD: short +0.13%
- EUR/USD totals: long 39 trades -0.93%, short 39 trades +0.49%
- EUR/GBP: short -0.00%
- EUR/GBP: long +0.09%
- EUR/GBP: short +0.02%
- EUR/GBP: long -0.03%
- EUR/GBP: long -0.05%
- EUR/GBP totals: long 42 trades -0.89%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-14 11:25 UTC Oanda: balance 599.7129, equity 607.5972, free 27.1047
- 2026-12-14 11:48 UTC AlpacaCrypto: balance 926.62, equity 971.86, free 926.62

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-14 07:30,EUR/USD,short,4855,1.07797,1.07792,-0.0046,10000.0,,10000,filled,conf 4
- 2026-12-14 07:54,GBP/USD,cover,broker,,1.28929,,,,,filled,closed by broker stop/TP; P/L 7.1500
- 2026-12-14 08:00,EUR/GBP,buy,4863,0.83519,0.83523,0.0048,5000.0,,5000,filled,conf 5
- 2026-12-14 08:15,EUR/GBP,sell,broker,,0.83477,,,,,filled,closed by broker stop/TP; P/L -2.9974
- 2026-12-14 08:18,EUR/USD,cover,broker,,1.07656,,,,,filled,closed by broker stop/TP; P/L 13.6000
- 2026-12-14 09:13,USD/JPY,buy,4871,161.794,161.871,0.0476,10000.0,,10000,filled,conf 2
- 2026-12-14 10:54,GBP/USD,short,4881,1.28939,1.28931,-0.0062,1250.0,,1250,filled,conf 4
- 2026-12-14 11:48,EUR/USD,short,4931,1.07531,1.07512,-0.0177,1250.0,,1250,filled,conf 2

## Recent Gemini decisions
- 2026-12-14 07:30,EUR/USD,short,short,1.07797,0.00014,1.078266,1.078326,1.078513,43.2,0.000452,3,4,a 0.13% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Trend is slightly b
- 2026-12-14 08:00,EUR/GBP,buy,long,0.83519,0.0001,0.83506,0.834993,0.834978,58.4,0.000223,3,5,+0.08% (take profit) or -0.05% (stop loss); set from recent volatility,Bullish alignment; fresh crossover; 
- 2026-12-14 09:13,USD/JPY,buy,long,161.794,0.014,161.6879,161.5977,161.4952,83.5,0.0525,2,2,+0.10% (take profit) or -0.06% (stop loss); set from recent volatility,Extremely overbought RSI at 83.5 indic
- 2026-12-14 10:54,GBP/USD,short,short,1.28939,0.00015,1.289031,1.289702,1.290694,44.3,0.000746,3,4,a 0.17% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Favorable EMAs and 
- 2026-12-14 11:48,EUR/USD,short,short,1.07531,0.00014,1.075927,1.076539,1.07745,27.7,0.000524,2,2,a 0.15% fall (take profit) or a 0.10% rise (stop loss); set from recent volatility,RSI at 27.7 indicate

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-14 11:48 price 46839.14 no_trade score below 2
- Bitcoin 15m 12-14 11:49 price 46829.13 no_trade score below 2
- Bitcoin 15m 12-14 11:50 price 46853.07 no_trade score below 2
- USD/JPY 12-14 11:48 price 161.96 holding 0.1%
- USD/JPY 12-14 11:49 price 161.96 holding 0.1%
- USD/JPY 12-14 11:50 price 161.96 holding 0.1%
- GBP/USD 12-14 11:48 price 1.28774 holding SHORT 0.1%
- GBP/USD 12-14 11:49 price 1.28774 holding SHORT 0.1%
- GBP/USD 12-14 11:50 price 1.28774 holding SHORT 0.1%
- EUR/USD 12-14 11:48 price 1.07531 short conf 2: RSI at 27.7 indicates oversold conditions; risking an immediate upward bounce | 12
- EUR/USD 12-14 11:49 price 1.07531 holding SHORT -0.0%
- EUR/USD 12-14 11:50 price 1.07531 holding SHORT -0.0%
- EUR/GBP 12-14 11:48 price 0.83503 no_trade max 3 open positions reached
- EUR/GBP 12-14 11:49 price 0.83503 no_trade max 3 open positions reached
- EUR/GBP 12-14 11:50 price 0.83503 no_trade max 3 open positions reached
