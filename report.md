# Bot report (generated 2026-12-18 06:15 UTC)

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
| Bitcoin 15m | 12-18 06:15 | 1440 | 1 | 0 | 19 | 32 | -19.33 |  |
| USD/JPY | 12-18 06:15 | 1379 | 4 | 0 | 96 | 30 | -1.58 | yes |
| GBP/USD | 12-18 06:15 | 1379 | 4 | 0 | 93 | 37 | +0.06 |  |
| EUR/USD | 12-18 06:15 | 1379 | 4 | 0 | 90 | 40 | +0.64 | yes |
| EUR/GBP | 12-18 06:15 | 1379 | 4 | 0 | 86 | 27 | -1.39 | yes |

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
- USD/JPY: long -0.10%
- USD/JPY: long -0.02%
- USD/JPY: long -0.05%
- USD/JPY: short +0.12%
- USD/JPY: short -0.05%
- USD/JPY totals: long 52 trades -0.87%, short 44 trades -0.70%
- GBP/USD: long +0.12%
- GBP/USD: long -0.34%
- GBP/USD: short -0.15%
- GBP/USD: long -0.24%
- GBP/USD: long -0.08%
- GBP/USD totals: long 43 trades -1.80%, short 50 trades +1.87%
- EUR/USD: short +0.18%
- EUR/USD: short -0.11%
- EUR/USD: long +0.17%
- EUR/USD: long +0.19%
- EUR/USD: long +0.25%
- EUR/USD totals: long 44 trades -0.20%, short 46 trades +0.84%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.08%
- EUR/GBP: long +0.11%
- EUR/GBP: long -0.15%
- EUR/GBP: long -0.05%
- EUR/GBP totals: long 53 trades -1.14%, short 33 trades -0.25%

## Account (latest hourly snapshot)
- 2026-12-18 05:17 UTC AlpacaCrypto: balance 926.38, equity 971.02, free 926.38
- 2026-12-18 05:53 UTC Oanda: balance 677.6584, equity 685.1083, free 381.4278

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-17 23:39,Bitcoin 15m,sell,3aa59128-d4ba-45a3-ba97-70c3c0b7b79e,44654.187,44613.0,-0.0922,0.000963352,0.000963352,,filled,STOP LOSS (-2.2%)
- 2026-12-17 23:40,EUR/USD,buy,5671,1.07286,1.07315,0.027,2500.0,,2500,filled,conf 4
- 2026-12-18 00:30,USD/JPY,cover,5677,161.612,161.616,0.0025,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-18 02:00,GBP/USD,buy,5681,1.2799,1.28017,0.0211,5000.0,,5000,filled,conf 4
- 2026-12-18 03:15,EUR/GBP,sell,5687,0.83848,0.83843,-0.006,2500.0,2500.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-18 03:30,USD/JPY,short,5691,161.212,161.118,-0.0583,5000.0,,5000,filled,conf 4
- 2026-12-18 04:42,GBP/USD,sell,broker,,1.27892,,,,,filled,closed by broker stop/TP; P/L -6.2500
- 2026-12-18 06:15,EUR/GBP,short,5699,0.8386,0.83852,-0.0095,5000.0,,5000,filled,conf 4

## Recent Gemini decisions
- 2026-12-17 23:00,EUR/GBP,buy,long,0.83888,0.00019,0.838762,0.838712,0.838475,52.2,0.000542,3,4,+0.19% (take profit) or -0.13% (stop loss); set from recent volatility,Bullish EMA alignment offset by la
- 2026-12-17 23:40,EUR/USD,buy,long,1.07286,0.00015,1.072646,1.072305,1.071387,62.8,0.000477,3,4,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Uptrend and high score; but low re
- 2026-12-18 02:00,GBP/USD,buy,long,1.2799,0.00018,1.279505,1.279129,1.278354,63.4,0.000618,3,4,+0.14% (take profit) or -0.10% (stop loss); set from recent volatility,Strong uptrend alignment; but sligh
- 2026-12-18 03:30,USD/JPY,short,short,161.212,0.013,161.2375,161.328,161.4578,42.2,0.1333,3,4,a 0.25% fall (take profit) or a 0.17% rise (stop loss); set from recent volatility,All indicators align bea
- 2026-12-18 06:15,EUR/GBP,short,short,0.8386,0.00011,0.838698,0.838719,0.838647,46.1,0.000235,3,4,a 0.08% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Crossover and indica

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-18 06:13 price 44820.39 no_trade score below 2
- Bitcoin 15m 12-18 06:14 price 44833.97 no_trade score below 2
- Bitcoin 15m 12-18 06:15 price 44879.83 no_trade score below 2
- USD/JPY 12-18 06:13 price 160.896 holding SHORT 0.1%
- USD/JPY 12-18 06:14 price 160.896 holding SHORT 0.1%
- USD/JPY 12-18 06:15 price 160.81 holding SHORT 0.2%
- GBP/USD 12-18 06:13 price 1.28019 no_trade re-entry cooldown
- GBP/USD 12-18 06:14 price 1.28019 no_trade re-entry cooldown
- GBP/USD 12-18 06:15 price 1.28095 no_trade re-entry cooldown
- EUR/USD 12-18 06:13 price 1.07361 holding 0.0%
- EUR/USD 12-18 06:14 price 1.07361 holding 0.0%
- EUR/USD 12-18 06:15 price 1.07419 holding 0.1%
- EUR/GBP 12-18 06:13 price 0.83863 no_trade re-entry cooldown
- EUR/GBP 12-18 06:14 price 0.83863 no_trade re-entry cooldown
- EUR/GBP 12-18 06:15 price 0.8386 short conf 4: Crossover and indicators align; but very low recent volatility. | 5000 units (redu
