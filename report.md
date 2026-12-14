# Bot report (generated 2026-12-14 08:00 UTC)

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
| Bitcoin 15m | 12-14 08:00 | 1440 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-14 08:00 | 541 | 2 | 0 | 83 | 33 | -1.13 |  |
| GBP/USD | 12-14 08:00 | 541 | 3 | 0 | 80 | 34 | -0.22 |  |
| EUR/USD | 12-14 08:00 | 541 | 2 | 0 | 77 | 35 | -0.57 | yes |
| EUR/GBP | 12-14 08:00 | 541 | 2 | 0 | 73 | 26 | -1.17 | yes |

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
- 2026-12-14 07:29 UTC Oanda: balance 581.9603, equity 583.1103, free 260.5278
- 2026-12-14 07:52 UTC AlpacaCrypto: balance 926.62, equity 972.11, free 926.62

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-14 04:30,EUR/USD,cover,4837,1.07893,1.07902,0.0083,2500.0,2500.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-14 05:00,EUR/GBP,sell,4841,0.83486,0.83477,-0.0108,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-14 05:02,USD/JPY,buy,4843,161.406,161.423,0.0105,10000.0,,10000,filled,conf 4
- 2026-12-14 06:13,USD/JPY,sell,broker,,161.59,,,,,filled,closed by broker stop/TP; P/L 10.2310
- 2026-12-14 07:25,GBP/USD,short,4851,1.2918,1.29072,-0.0836,5000.0,,5000,filled,conf 3
- 2026-12-14 07:30,EUR/USD,short,4855,1.07797,1.07792,-0.0046,10000.0,,10000,filled,conf 4
- 2026-12-14 07:54,GBP/USD,cover,broker,,1.28929,,,,,filled,closed by broker stop/TP; P/L 7.1500
- 2026-12-14 08:00,EUR/GBP,buy,4863,0.83519,0.83523,0.0048,5000.0,,5000,filled,conf 5

## Recent Gemini decisions
- 2026-12-14 03:45,GBP/USD,short,short,1.29112,0.00015,1.291155,1.291364,1.291775,43.2,0.000481,3,4,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Trend indicators al
- 2026-12-14 05:02,USD/JPY,buy,long,161.406,0.013,161.4028,161.4025,161.3875,50.9,0.0551,3,4,+0.10% (take profit) or -0.07% (stop loss); set from recent volatility,Fresh bull crossover with trend suppor
- 2026-12-14 07:25,GBP/USD,short,short,1.2918,0.00016,1.291587,1.291587,1.291756,53.5,0.000472,2,3,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Price is above the t
- 2026-12-14 07:30,EUR/USD,short,short,1.07797,0.00014,1.078266,1.078326,1.078513,43.2,0.000452,3,4,a 0.13% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Trend is slightly b
- 2026-12-14 08:00,EUR/GBP,buy,long,0.83519,0.0001,0.83506,0.834993,0.834978,58.4,0.000223,3,5,+0.08% (take profit) or -0.05% (stop loss); set from recent volatility,Bullish alignment; fresh crossover; 

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-14 07:58 price 47288.4 no_trade score below 2
- Bitcoin 15m 12-14 07:59 price 47286.35 no_trade score below 2
- Bitcoin 15m 12-14 08:00 price 47309.68 no_trade score below 2
- USD/JPY 12-14 07:58 price 161.647 no_trade re-entry cooldown
- USD/JPY 12-14 07:59 price 161.647 no_trade re-entry cooldown
- USD/JPY 12-14 08:00 price 161.657 no_trade re-entry cooldown
- GBP/USD 12-14 07:58 price 1.2904 no_trade re-entry cooldown
- GBP/USD 12-14 07:59 price 1.2904 no_trade re-entry cooldown
- GBP/USD 12-14 08:00 price 1.2891 no_trade re-entry cooldown
- EUR/USD 12-14 07:58 price 1.07783 holding SHORT 0.0%
- EUR/USD 12-14 07:59 price 1.07783 holding SHORT 0.0%
- EUR/USD 12-14 08:00 price 1.07668 holding SHORT 0.1%
- EUR/GBP 12-14 07:58 price 0.83527 no_trade re-entry cooldown
- EUR/GBP 12-14 07:59 price 0.83527 no_trade re-entry cooldown
- EUR/GBP 12-14 08:00 price 0.83519 buy conf 5: Bullish alignment; fresh crossover; and healthy RSI favor further upside | 5000 un
