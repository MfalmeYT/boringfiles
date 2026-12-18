# Bot report (generated 2026-12-18 10:14 UTC)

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
| Bitcoin 15m | 12-18 10:14 | 1440 | 1 | 0 | 19 | 32 | -19.33 |  |
| USD/JPY | 12-18 10:14 | 1379 | 3 | 0 | 97 | 30 | -1.63 |  |
| GBP/USD | 12-18 10:14 | 1379 | 5 | 0 | 94 | 36 | -0.13 |  |
| EUR/USD | 12-18 10:14 | 1379 | 3 | 0 | 91 | 40 | +0.58 |  |
| EUR/GBP | 12-18 10:14 | 1379 | 5 | 0 | 87 | 28 | -1.30 | yes |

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
- USD/JPY: long -0.02%
- USD/JPY: long -0.05%
- USD/JPY: short +0.12%
- USD/JPY: short -0.05%
- USD/JPY: short -0.05%
- USD/JPY totals: long 52 trades -0.87%, short 45 trades -0.75%
- GBP/USD: long -0.34%
- GBP/USD: short -0.15%
- GBP/USD: long -0.24%
- GBP/USD: long -0.08%
- GBP/USD: long -0.20%
- GBP/USD totals: long 44 trades -2.00%, short 50 trades +1.87%
- EUR/USD: short -0.11%
- EUR/USD: long +0.17%
- EUR/USD: long +0.19%
- EUR/USD: long +0.25%
- EUR/USD: long -0.06%
- EUR/USD totals: long 45 trades -0.26%, short 46 trades +0.84%
- EUR/GBP: short +0.08%
- EUR/GBP: long +0.11%
- EUR/GBP: long -0.15%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.09%
- EUR/GBP totals: long 53 trades -1.14%, short 34 trades -0.15%

## Account (latest hourly snapshot)
- 2026-12-18 09:49 UTC Oanda: balance 667.3998, equity 667.3998, free 667.3998
- 2026-12-18 10:12 UTC AlpacaCrypto: balance 926.38, equity 971.18, free 926.38

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-18 04:42,GBP/USD,sell,broker,,1.27892,,,,,filled,closed by broker stop/TP; P/L -6.2500
- 2026-12-18 06:15,EUR/GBP,short,5699,0.8386,0.83852,-0.0095,5000.0,,5000,filled,conf 4
- 2026-12-18 07:14,EUR/GBP,cover,broker,,0.83782,,,,,filled,closed by broker stop/TP; P/L 4.4394
- 2026-12-18 07:27,EUR/USD,sell,broker,,1.0722,,,,,filled,closed by broker stop/TP; P/L -2.3750
- 2026-12-18 07:42,GBP/USD,buy,5709,1.27989,1.27875,-0.0891,5000.0,,5000,filled,conf 2
- 2026-12-18 08:15,USD/JPY,cover,5715,161.292,161.288,-0.0025,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-18 09:03,GBP/USD,sell,broker,,1.27735,,,,,filled,closed by broker stop/TP; P/L -7.0000
- 2026-12-18 10:14,EUR/GBP,short,5719,0.83837,0.83855,0.0215,10000.0,,10000,filled,conf 3

## Recent Gemini decisions
- 2026-12-18 02:00,GBP/USD,buy,long,1.2799,0.00018,1.279505,1.279129,1.278354,63.4,0.000618,3,4,+0.14% (take profit) or -0.10% (stop loss); set from recent volatility,Strong uptrend alignment; but sligh
- 2026-12-18 03:30,USD/JPY,short,short,161.212,0.013,161.2375,161.328,161.4578,42.2,0.1333,3,4,a 0.25% fall (take profit) or a 0.17% rise (stop loss); set from recent volatility,All indicators align bea
- 2026-12-18 06:15,EUR/GBP,short,short,0.8386,0.00011,0.838698,0.838719,0.838647,46.1,0.000235,3,4,a 0.08% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Crossover and indica
- 2026-12-18 07:42,GBP/USD,buy,long,1.27989,0.00015,1.280439,1.280047,1.279334,50.1,0.000706,3,2,+0.17% (take profit) or -0.11% (stop loss); set from recent volatility,Price rejected from 1.2812 high; b
- 2026-12-18 10:14,EUR/GBP,short,short,0.83837,0.00011,0.838423,0.838435,0.838505,47.6,0.000321,3,3,a 0.12% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Flat EMAs and neutr

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-18 10:12 price 44187.61 no_trade score below 2
- Bitcoin 15m 12-18 10:13 price 44230.5 no_trade score below 2
- Bitcoin 15m 12-18 10:14 price 44242.57 no_trade score below 2
- USD/JPY 12-18 10:12 price 161.48 no_trade re-entry cooldown
- USD/JPY 12-18 10:13 price 161.48 no_trade re-entry cooldown
- USD/JPY 12-18 10:14 price 161.48 no_trade re-entry cooldown
- GBP/USD 12-18 10:12 price 1.27944 no_trade re-entry cooldown
- GBP/USD 12-18 10:13 price 1.27944 no_trade re-entry cooldown
- GBP/USD 12-18 10:14 price 1.27944 no_trade re-entry cooldown
- EUR/USD 12-18 10:12 price 1.07265 no_trade re-entry cooldown
- EUR/USD 12-18 10:13 price 1.07265 no_trade re-entry cooldown
- EUR/USD 12-18 10:14 price 1.07265 no_trade re-entry cooldown
- EUR/GBP 12-18 10:12 price 0.83837 no_trade re-entry cooldown
- EUR/GBP 12-18 10:13 price 0.83837 no_trade re-entry cooldown
- EUR/GBP 12-18 10:14 price 0.83837 short conf 3: Flat EMAs and neutral RSI suggest a directionless; ranging market.
