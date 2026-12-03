# Bot report (generated 2026-12-03 13:00 UTC)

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
| Bitcoin 15m | 12-03 13:00 | 1439 | 0 | 0 | 8 | 25 | -9.39 |  |
| USD/JPY | 12-03 13:00 | 1378 | 4 | 0 | 59 | 31 | -1.22 | yes |
| GBP/USD | 12-03 13:00 | 1378 | 4 | 0 | 54 | 37 | +0.41 |  |
| EUR/USD | 12-03 13:00 | 1378 | 2 | 0 | 54 | 41 | +0.35 | yes |
| EUR/GBP | 12-03 13:00 | 1378 | 3 | 0 | 53 | 26 | -0.78 | yes |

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
- Bitcoin 15m: long -2.45%
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.64%
- USD/JPY: short -0.06%
- USD/JPY: long +0.16%
- USD/JPY: long -0.17%
- USD/JPY: short +0.02%
- USD/JPY: long -0.08%
- USD/JPY totals: long 30 trades -0.81%, short 29 trades -0.41%
- GBP/USD: long +0.11%
- GBP/USD: short +0.12%
- GBP/USD: short +0.12%
- GBP/USD: short -0.08%
- GBP/USD: short -0.06%
- GBP/USD totals: long 25 trades -0.23%, short 29 trades +0.64%
- EUR/USD: long -0.09%
- EUR/USD: short -0.14%
- EUR/USD: short -0.04%
- EUR/USD: long -0.04%
- EUR/USD: short +0.07%
- EUR/USD totals: long 29 trades -0.37%, short 25 trades +0.72%
- EUR/GBP: long -0.07%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.13%
- EUR/GBP: long +0.07%
- EUR/GBP: long -0.06%
- EUR/GBP totals: long 32 trades -0.70%, short 21 trades -0.08%

## Account (latest hourly snapshot)
- 2026-12-03 12:19 UTC AlpacaCrypto: balance 931.12, equity 976.47, free 931.12
- 2026-12-03 12:42 UTC Oanda: balance 709.4569, equity 706.3972, free 0.0000

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-03 07:55,EUR/GBP,sell,broker,,0.8337,,,,,filled,closed by broker stop/TP; P/L -2.7523
- 2026-12-03 08:41,USD/JPY,sell,broker,,160.72,,,,,filled,closed by broker stop/TP; P/L -2.1679
- 2026-12-03 10:00,EUR/USD,cover,3338,1.0833,1.08362,0.0295,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (0.0%)
- 2026-12-03 10:36,GBP/USD,short,3340,1.29802,1.29832,0.0231,10000.0,,10000,filled,conf 2
- 2026-12-03 12:11,USD/JPY,short,3414,160.396,160.332,-0.0399,1250.0,,1250,filled,conf 4
- 2026-12-03 12:45,GBP/USD,cover,3436,1.29882,1.29896,0.0108,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-03 12:55,EUR/GBP,short,3438,0.83418,0.834,-0.0216,10000.0,,10000,filled,conf 4
- 2026-12-03 13:00,EUR/USD,buy,3446,1.083,1.08308,0.0074,2500.0,,2500,filled,conf 4

## Recent Gemini decisions
- 2026-12-03 07:36,EUR/GBP,buy,long,0.83421,0.00015,0.834418,0.834196,0.833832,54.7,0.000207,3,2,+0.07% (take profit) or -0.05% (stop loss); set from recent volatility,Price dropping below EMA9 and EMA2
- 2026-12-03 10:36,GBP/USD,short,short,1.29802,0.00019,1.297169,1.297173,1.298126,56.4,0.000745,2,2,a 0.17% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,Price is rising wit
- 2026-12-03 12:11,USD/JPY,short,short,160.396,0.016,160.4623,160.5819,160.7199,34.6,0.1148,3,4,a 0.21% fall (take profit) or a 0.14% rise (stop loss); set from recent volatility,Strong downtrend intact
- 2026-12-03 12:55,EUR/GBP,short,short,0.83418,0.00014,0.834431,0.834437,0.834192,45.4,0.000315,3,4,a 0.11% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Fresh EMA crossover
- 2026-12-03 13:00,EUR/USD,buy,long,1.083,0.00016,1.083102,1.082904,1.082914,51.8,0.000629,3,4,+0.17% (take profit) or -0.12% (stop loss); set from recent volatility,RSI balanced; price sandwiched betwe

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-03 12:58 price 51248.02 no_trade score below 2
- Bitcoin 15m 12-03 12:59 price 51269.7 no_trade score below 2
- Bitcoin 15m 12-03 13:00 price 51295.74 no_trade score below 2
- USD/JPY 12-03 12:58 price 160.298 holding SHORT 0.0%
- USD/JPY 12-03 12:59 price 160.298 holding SHORT 0.0%
- USD/JPY 12-03 13:00 price 160.291 holding SHORT 0.0%
- GBP/USD 12-03 12:58 price 1.29882 no_trade re-entry cooldown
- GBP/USD 12-03 12:59 price 1.29882 no_trade re-entry cooldown
- GBP/USD 12-03 13:00 price 1.29868 no_trade re-entry cooldown
- EUR/USD 12-03 12:58 price 1.08344 no_trade re-entry cooldown
- EUR/USD 12-03 12:59 price 1.08344 no_trade re-entry cooldown
- EUR/USD 12-03 13:00 price 1.083 buy conf 4: RSI balanced; price sandwiched between EMAs with recent moderate bounce | 2500 uni
- EUR/GBP 12-03 12:58 price 0.83418 holding SHORT -0.0%
- EUR/GBP 12-03 12:59 price 0.83418 holding SHORT -0.0%
- EUR/GBP 12-03 13:00 price 0.83391 holding SHORT 0.0%
