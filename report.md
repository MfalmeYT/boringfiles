# Bot report (generated 2026-12-09 11:15 UTC)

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
| Bitcoin 15m | 12-09 11:15 | 1439 | 1 | 0 | 12 | 25 | -14.44 | yes |
| USD/JPY | 12-09 11:15 | 1378 | 3 | 0 | 72 | 33 | -0.94 | yes |
| GBP/USD | 12-09 11:15 | 1378 | 3 | 0 | 69 | 35 | -0.10 |  |
| EUR/USD | 12-09 11:15 | 1378 | 4 | 0 | 68 | 35 | -0.28 |  |
| EUR/GBP | 12-09 11:15 | 1378 | 3 | 0 | 63 | 25 | -1.02 | yes |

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
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long +2.51%
- Bitcoin 15m: long -2.59%
- Bitcoin 15m: long -2.55%
- Bitcoin 15m: long -2.41%
- USD/JPY: long -0.05%
- USD/JPY: long +0.14%
- USD/JPY: long +0.11%
- USD/JPY: long +0.13%
- USD/JPY: long +0.12%
- USD/JPY totals: long 39 trades -0.47%, short 33 trades -0.46%
- GBP/USD: short -0.04%
- GBP/USD: long +0.10%
- GBP/USD: short -0.10%
- GBP/USD: long +0.01%
- GBP/USD: long -0.07%
- GBP/USD totals: long 33 trades -0.59%, short 36 trades +0.49%
- EUR/USD: short -0.04%
- EUR/USD: long -0.10%
- EUR/USD: long -0.07%
- EUR/USD: long -0.05%
- EUR/USD: short -0.06%
- EUR/USD totals: long 36 trades -0.66%, short 32 trades +0.38%
- EUR/GBP: long -0.09%
- EUR/GBP: long -0.05%
- EUR/GBP: short -0.06%
- EUR/GBP: long -0.09%
- EUR/GBP: short -0.01%
- EUR/GBP totals: long 37 trades -0.77%, short 26 trades -0.25%

## Account (latest hourly snapshot)
- 2026-12-09 10:18 UTC Oanda: balance 694.9010, equity 694.4742, free 118.8317
- 2026-12-09 10:59 UTC AlpacaCrypto: balance 884.57, equity 975.83, free 884.57

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-09 06:15,EUR/GBP,cover,4235,0.83482,0.8349,0.0096,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-09 06:53,USD/JPY,sell,broker,,161.23,,,,,filled,closed by broker stop/TP; P/L 5.7103
- 2026-12-09 08:41,EUR/USD,short,4239,1.08632,1.08621,-0.0101,10000.0,,10000,filled,conf 3
- 2026-12-09 08:45,GBP/USD,buy,4245,1.3026,1.30269,0.0069,5000.0,,5000,filled,conf 5
- 2026-12-09 10:05,USD/JPY,buy,4253,161.211,161.217,0.0037,5000.0,,5000,filled,conf 4
- 2026-12-09 10:05,EUR/USD,cover,broker,,1.08701,,,,,filled,closed by broker stop/TP; P/L -8.0000
- 2026-12-09 11:15,GBP/USD,sell,broker,,1.30166,,,,,filled,closed by broker stop/TP; P/L -5.1500
- 2026-12-09 11:15,EUR/GBP,short,4261,0.83436,0.83432,-0.0048,5000.0,,5000,filled,conf 3

## Recent Gemini decisions
- 2026-12-09 05:46,USD/JPY,buy,long,161.036,0.014,160.9567,160.9069,160.8313,66.1,0.0621,3,5,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,Strong uptrend across EMAs with health
- 2026-12-09 08:41,EUR/USD,short,short,1.08632,0.00015,1.086105,1.086158,1.086224,52.6,0.0004,2,3,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Price sits above key 
- 2026-12-09 08:45,GBP/USD,buy,long,1.3026,0.00014,1.30202,1.301739,1.301464,62.8,0.000535,3,5,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,Strong EMA crossover; bullish trend 
- 2026-12-09 10:05,USD/JPY,buy,long,161.211,0.013,161.1948,161.1418,161.0141,59.9,0.07,3,4,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Strong EMA alignment offset by flat mome
- 2026-12-09 11:15,EUR/GBP,short,short,0.83436,0.0001,0.834328,0.834352,0.834495,49.4,0.000251,3,3,a 0.09% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Weak momentum with R

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-09 11:13 price 48517.28 holding 1.9%
- Bitcoin 15m 12-09 11:14 price 48529.9 holding 1.9%
- Bitcoin 15m 12-09 11:15 price 48512.93 holding 1.9%
- USD/JPY 12-09 11:13 price 161.243 holding 0.0%
- USD/JPY 12-09 11:14 price 161.243 holding 0.0%
- USD/JPY 12-09 11:15 price 161.287 holding 0.0%
- GBP/USD 12-09 11:13 price 1.30256 holding -0.0%
- GBP/USD 12-09 11:14 price 1.30256 holding -0.0%
- GBP/USD 12-09 11:15 price 1.30166 sell closed by broker stop/TP; P/L -5.1500
- EUR/USD 12-09 11:13 price 1.08672 no_trade re-entry cooldown
- EUR/USD 12-09 11:14 price 1.08672 no_trade re-entry cooldown
- EUR/USD 12-09 11:15 price 1.08617 no_trade re-entry cooldown
- EUR/GBP 12-09 11:13 price 0.83428 no_trade max 3 open positions reached
- EUR/GBP 12-09 11:14 price 0.83428 no_trade max 3 open positions reached
- EUR/GBP 12-09 11:15 price 0.83436 short conf 3: Weak momentum with RSI flat and price hugging mixed EMAs | 5000 units (reduced for
