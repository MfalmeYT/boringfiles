# Bot report (generated 2026-12-14 15:50 UTC)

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
| Bitcoin 15m | 12-14 15:50 | 1440 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-14 15:50 | 1011 | 3 | 0 | 84 | 32 | -1.15 |  |
| GBP/USD | 12-14 15:50 | 1011 | 5 | 0 | 81 | 35 | -0.04 | yes |
| EUR/USD | 12-14 15:50 | 1011 | 4 | 0 | 79 | 35 | -0.52 | yes |
| EUR/GBP | 12-14 15:50 | 1011 | 3 | 0 | 75 | 25 | -1.28 |  |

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
- USD/JPY: short +0.13%
- USD/JPY: short -0.04%
- USD/JPY: long -0.05%
- USD/JPY: long +0.11%
- USD/JPY: long -0.02%
- USD/JPY totals: long 47 trades -0.70%, short 37 trades -0.45%
- GBP/USD: short -0.02%
- GBP/USD: long -0.06%
- GBP/USD: short -0.07%
- GBP/USD: short +0.19%
- GBP/USD: short +0.19%
- GBP/USD totals: long 38 trades -1.19%, short 43 trades +1.15%
- EUR/USD: long -0.14%
- EUR/USD: short +0.13%
- EUR/USD: short -0.06%
- EUR/USD: short +0.13%
- EUR/USD: short -0.08%
- EUR/USD totals: long 39 trades -0.93%, short 40 trades +0.41%
- EUR/GBP: long +0.09%
- EUR/GBP: short +0.02%
- EUR/GBP: long -0.03%
- EUR/GBP: long -0.05%
- EUR/GBP: long -0.06%
- EUR/GBP totals: long 43 trades -0.95%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-14 15:21 UTC Oanda: balance 593.5479, equity 593.1979, free 271.6904
- 2026-12-14 15:44 UTC AlpacaCrypto: balance 926.62, equity 971.37, free 926.62

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-14 11:48,EUR/USD,short,4931,1.07531,1.07512,-0.0177,1250.0,,1250,filled,conf 2
- 2026-12-14 12:18,GBP/USD,cover,broker,,1.287,,,,,filled,closed by broker stop/TP; P/L 2.8875
- 2026-12-14 12:18,EUR/GBP,buy,4943,0.83542,0.8356,0.0215,1250.0,,1250,filled,conf 4
- 2026-12-14 12:50,EUR/USD,cover,broker,,1.07617,,,,,filled,closed by broker stop/TP; P/L -1.3125
- 2026-12-14 13:31,EUR/GBP,sell,broker,,0.83491,,,,,filled,closed by broker stop/TP; P/L -1.1220
- 2026-12-14 14:17,USD/JPY,sell,broker,,161.765,,,,,filled,closed by broker stop/TP; P/L -6.6180
- 2026-12-14 15:18,GBP/USD,short,4955,1.28667,1.28611,-0.0435,5000.0,,5000,filled,conf 4
- 2026-12-14 15:50,EUR/USD,short,4959,1.07456,1.07424,-0.0298,10000.0,,10000,filled,conf 4

## Recent Gemini decisions
- 2026-12-14 10:54,GBP/USD,short,short,1.28939,0.00015,1.289031,1.289702,1.290694,44.3,0.000746,3,4,a 0.17% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Favorable EMAs and 
- 2026-12-14 11:48,EUR/USD,short,short,1.07531,0.00014,1.075927,1.076539,1.07745,27.7,0.000524,2,2,a 0.15% fall (take profit) or a 0.10% rise (stop loss); set from recent volatility,RSI at 27.7 indicate
- 2026-12-14 12:18,EUR/GBP,buy,long,0.83542,0.00011,0.835138,0.835076,0.835037,58.9,0.000342,3,4,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,Fresh bullish crossover with suppo
- 2026-12-14 15:18,GBP/USD,short,short,1.28667,0.00016,1.287377,1.287945,1.289102,37.1,0.000872,3,4,a 0.20% fall (take profit) or a 0.14% rise (stop loss); set from recent volatility,Strong downtrend al
- 2026-12-14 15:50,EUR/USD,short,short,1.07456,0.00014,1.075116,1.075558,1.076395,33.9,0.000638,3,4,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Strong downtrend in

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-14 15:48 price 47039.67 no_trade 1Hour trend not up
- Bitcoin 15m 12-14 15:49 price 47056.1 no_trade 1Hour trend not up
- Bitcoin 15m 12-14 15:50 price 47047.44 no_trade 1Hour trend not up
- USD/JPY 12-14 15:48 price 161.886 no_trade re-entry cooldown
- USD/JPY 12-14 15:49 price 161.886 no_trade re-entry cooldown
- USD/JPY 12-14 15:50 price 161.886 no_trade re-entry cooldown
- GBP/USD 12-14 15:48 price 1.28637 holding SHORT -0.0%
- GBP/USD 12-14 15:49 price 1.28637 holding SHORT -0.0%
- GBP/USD 12-14 15:50 price 1.28637 holding SHORT -0.0%
- EUR/USD 12-14 15:48 price 1.07456 no_trade re-entry cooldown
- EUR/USD 12-14 15:49 price 1.07456 no_trade re-entry cooldown
- EUR/USD 12-14 15:50 price 1.07456 short conf 4: Strong downtrend intact; but RSI near 33 indicates potential bounce risk
- EUR/GBP 12-14 15:48 price 0.83534 no_trade re-entry cooldown
- EUR/GBP 12-14 15:49 price 0.83534 no_trade re-entry cooldown
- EUR/GBP 12-14 15:50 price 0.83534 no_trade re-entry cooldown
