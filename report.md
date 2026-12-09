# Bot report (generated 2026-12-09 15:46 UTC)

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
| Bitcoin 15m | 12-09 15:46 | 1439 | 2 | 0 | 13 | 31 | -11.77 | yes |
| USD/JPY | 12-09 15:46 | 1378 | 3 | 0 | 73 | 33 | -1.00 |  |
| GBP/USD | 12-09 15:46 | 1378 | 3 | 0 | 69 | 35 | -0.10 | yes |
| EUR/USD | 12-09 15:46 | 1378 | 4 | 0 | 68 | 35 | -0.28 | yes |
| EUR/GBP | 12-09 15:46 | 1378 | 3 | 0 | 64 | 27 | -0.92 |  |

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
- Bitcoin 15m: long +2.51%
- Bitcoin 15m: long -2.59%
- Bitcoin 15m: long -2.55%
- Bitcoin 15m: long -2.41%
- Bitcoin 15m: long +2.67%
- USD/JPY: long +0.14%
- USD/JPY: long +0.11%
- USD/JPY: long +0.13%
- USD/JPY: long +0.12%
- USD/JPY: long -0.06%
- USD/JPY totals: long 40 trades -0.54%, short 33 trades -0.46%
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
- EUR/GBP: long -0.05%
- EUR/GBP: short -0.06%
- EUR/GBP: long -0.09%
- EUR/GBP: short -0.01%
- EUR/GBP: short +0.09%
- EUR/GBP totals: long 37 trades -0.77%, short 27 trades -0.15%

## Account (latest hourly snapshot)
- 2026-12-09 14:55 UTC AlpacaCrypto: balance 929.83, equity 975.89, free 929.83
- 2026-12-09 15:13 UTC Oanda: balance 694.5963, equity 699.5313, free 14.1278

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-09 11:15,GBP/USD,sell,broker,,1.30166,,,,,filled,closed by broker stop/TP; P/L -5.1500
- 2026-12-09 11:15,EUR/GBP,short,4261,0.83436,0.83432,-0.0048,5000.0,,5000,filled,conf 3
- 2026-12-09 12:37,Bitcoin 15m,sell,df7f6e48-4b2d-410a-9769-86ccb85d3cff,49076.03,49071.951,-0.0083,0.000924771,0.000924771,,filled,TAKE PROFIT (3.1%)
- 2026-12-09 13:05,EUR/USD,buy,4267,1.08816,1.0882,0.0037,5000.0,,5000,filled,conf 4
- 2026-12-09 14:19,GBP/USD,buy,4275,1.30511,1.30518,0.0054,5000.0,,5000,filled,conf 4
- 2026-12-09 14:19,EUR/GBP,cover,broker,,0.83357,,,,,filled,closed by broker stop/TP; P/L 4.8453
- 2026-12-09 15:45,USD/JPY,sell,4281,161.11,161.103,-0.0043,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-09 15:46,Bitcoin 15m,buy,a8cd0956-0333-4135-8f9d-994ac4ba830c,50634.65,50653.472,0.0372,0.000871015,,45,filled,conf 3

## Recent Gemini decisions
- 2026-12-09 10:05,USD/JPY,buy,long,161.211,0.013,161.1948,161.1418,161.0141,59.9,0.07,3,4,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Strong EMA alignment offset by flat mome
- 2026-12-09 11:15,EUR/GBP,short,short,0.83436,0.0001,0.834328,0.834352,0.834495,49.4,0.000251,3,3,a 0.09% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Weak momentum with R
- 2026-12-09 13:05,EUR/USD,buy,long,1.08816,0.00014,1.087176,1.086816,1.086515,70.5,0.000489,2,4,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Strong uptrend momentum offset by 
- 2026-12-09 14:19,GBP/USD,buy,long,1.30511,0.00016,1.304535,1.303666,1.302692,66.7,0.000666,3,4,+0.15% (take profit) or -0.10% (stop loss); set from recent volatility,Strong uptrend across EMAs; but RS
- 2026-12-09 15:46,Bitcoin 15m,buy,long,50634.65,9.4,50279.604,49694.446,48879.252,81.9,329.194,2,3,+3.00% (take profit) or -2.00% (stop loss),Extremely overbought RSI at 81.9 creates high short-term pu

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-09 15:44 price 50669.33 no_trade max 3 open positions reached
- Bitcoin 15m 12-09 15:45 price 50633.65 no_trade max 3 open positions reached
- Bitcoin 15m 12-09 15:46 price 50634.65 buy conf 3: Extremely overbought RSI at 81.9 creates high short-term pullback risk
- USD/JPY 12-09 15:44 price 161.146 holding -0.0%
- USD/JPY 12-09 15:45 price 161.11 sell SIGNAL EXIT; score 0/3 (-0.1%)
- USD/JPY 12-09 15:46 price 161.11 no_trade re-entry cooldown
- GBP/USD 12-09 15:44 price 1.30503 holding -0.0%
- GBP/USD 12-09 15:45 price 1.30482 holding -0.0%
- GBP/USD 12-09 15:46 price 1.30482 holding -0.0%
- EUR/USD 12-09 15:44 price 1.08859 holding 0.0%
- EUR/USD 12-09 15:45 price 1.08832 holding 0.0%
- EUR/USD 12-09 15:46 price 1.08832 holding 0.0%
- EUR/GBP 12-09 15:44 price 0.83416 no_trade re-entry cooldown
- EUR/GBP 12-09 15:45 price 0.83407 no_trade re-entry cooldown
- EUR/GBP 12-09 15:46 price 0.83407 no_trade re-entry cooldown
