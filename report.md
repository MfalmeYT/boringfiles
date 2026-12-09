# Bot report (generated 2026-12-09 20:15 UTC)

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
| Bitcoin 15m | 12-09 20:15 | 1438 | 2 | 0 | 14 | 29 | -14.30 |  |
| USD/JPY | 12-09 20:15 | 1377 | 3 | 0 | 74 | 34 | -0.88 |  |
| GBP/USD | 12-09 20:15 | 1377 | 2 | 0 | 70 | 34 | -0.19 |  |
| EUR/USD | 12-09 20:15 | 1377 | 4 | 0 | 69 | 35 | -0.37 | yes |
| EUR/GBP | 12-09 20:15 | 1377 | 3 | 0 | 65 | 26 | -0.99 |  |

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
- Bitcoin 15m: long -2.59%
- Bitcoin 15m: long -2.55%
- Bitcoin 15m: long -2.41%
- Bitcoin 15m: long +2.67%
- Bitcoin 15m: long -2.53%
- USD/JPY: long +0.11%
- USD/JPY: long +0.13%
- USD/JPY: long +0.12%
- USD/JPY: long -0.06%
- USD/JPY: long +0.12%
- USD/JPY totals: long 41 trades -0.42%, short 33 trades -0.46%
- GBP/USD: long +0.10%
- GBP/USD: short -0.10%
- GBP/USD: long +0.01%
- GBP/USD: long -0.07%
- GBP/USD: long -0.10%
- GBP/USD totals: long 34 trades -0.68%, short 36 trades +0.49%
- EUR/USD: long -0.10%
- EUR/USD: long -0.07%
- EUR/USD: long -0.05%
- EUR/USD: short -0.06%
- EUR/USD: long -0.09%
- EUR/USD totals: long 37 trades -0.75%, short 32 trades +0.38%
- EUR/GBP: short -0.06%
- EUR/GBP: long -0.09%
- EUR/GBP: short -0.01%
- EUR/GBP: short +0.09%
- EUR/GBP: short -0.07%
- EUR/GBP totals: long 37 trades -0.77%, short 28 trades -0.22%

## Account (latest hourly snapshot)
- 2026-12-09 19:50 UTC AlpacaCrypto: balance 928.87, equity 974.07, free 928.87
- 2026-12-09 20:08 UTC Oanda: balance 680.8812, equity 680.8812, free 680.8812

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-09 17:00,EUR/USD,sell,broker,,1.08721,,,,,filled,closed by broker stop/TP; P/L -4.9500
- 2026-12-09 17:19,EUR/GBP,short,4287,0.8338,0.83372,-0.0096,5000.0,,5000,filled,conf 4
- 2026-12-09 18:06,GBP/USD,sell,broker,,1.30385,,,,,filled,closed by broker stop/TP; P/L -6.6500
- 2026-12-09 18:45,USD/JPY,buy,4295,161.313,161.321,0.005,5000.0,,5000,filled,conf 5
- 2026-12-09 19:00,EUR/GBP,cover,broker,,0.83436,,,,,filled,closed by broker stop/TP; P/L -4.2116
- 2026-12-09 19:02,USD/JPY,sell,broker,,161.506,,,,,filled,closed by broker stop/TP; P/L 5.6698
- 2026-12-09 19:08,Bitcoin 15m,sell,84201101-7ad3-4c24-8b7b-a7bb06ecc1f2,49606.117,49798.309,0.3874,0.000868837,0.000868837,,filled,STOP LOSS (-2.1%)
- 2026-12-09 20:15,EUR/USD,short,4303,1.08732,1.08715,-0.0156,10000.0,,10000,filled,conf 3

## Recent Gemini decisions
- 2026-12-09 14:19,GBP/USD,buy,long,1.30511,0.00016,1.304535,1.303666,1.302692,66.7,0.000666,3,4,+0.15% (take profit) or -0.10% (stop loss); set from recent volatility,Strong uptrend across EMAs; but RS
- 2026-12-09 15:46,Bitcoin 15m,buy,long,50634.65,9.4,50279.604,49694.446,48879.252,81.9,329.194,2,3,+3.00% (take profit) or -2.00% (stop loss),Extremely overbought RSI at 81.9 creates high short-term pu
- 2026-12-09 17:19,EUR/GBP,short,short,0.8338,0.00011,0.833827,0.833906,0.834135,45.8,0.000306,3,4,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Favorable indicator 
- 2026-12-09 18:45,USD/JPY,buy,long,161.313,0.013,161.2224,161.2078,161.1663,61.8,0.0601,3,5,+0.11% (take profit) or -0.07% (stop loss); set from recent volatility,Strong trend alignment with fresh EMA 
- 2026-12-09 20:15,EUR/USD,short,short,1.08732,0.00014,1.086487,1.086796,1.086957,51.6,0.001524,2,3,a 0.42% fall (take profit) or a 0.28% rise (stop loss); set from recent volatility,Price above EMA50 c

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-09 20:13 price 49900.51 no_trade short-term trend not up
- Bitcoin 15m 12-09 20:14 price 49904.56 no_trade short-term trend not up
- Bitcoin 15m 12-09 20:15 price 49850 no_trade short-term trend not up
- USD/JPY 12-09 20:13 price 161.152 no_trade re-entry cooldown
- USD/JPY 12-09 20:14 price 161.152 no_trade re-entry cooldown
- USD/JPY 12-09 20:15 price 161.165 no_trade re-entry cooldown
- GBP/USD 12-09 20:13 price 1.30488 no_trade re-entry cooldown
- GBP/USD 12-09 20:14 price 1.30488 no_trade re-entry cooldown
- GBP/USD 12-09 20:15 price 1.30342 no_trade re-entry cooldown
- EUR/USD 12-09 20:13 price 1.0884 no_trade no long or short setup
- EUR/USD 12-09 20:14 price 1.0884 no_trade no long or short setup
- EUR/USD 12-09 20:15 price 1.08732 short conf 3: Price above EMA50 contradicts short entry despite positive EMA crossover.
- EUR/GBP 12-09 20:13 price 0.83408 no_trade no long or short setup
- EUR/GBP 12-09 20:14 price 0.83408 no_trade no long or short setup
- EUR/GBP 12-09 20:15 price 0.83422 no_trade re-entry cooldown
