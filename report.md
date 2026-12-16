# Bot report (generated 2026-12-16 10:00 UTC)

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
| Bitcoin 15m | 12-16 10:00 | 1436 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-16 10:00 | 1377 | 3 | 0 | 91 | 31 | -1.47 |  |
| GBP/USD | 12-16 10:00 | 1377 | 4 | 0 | 86 | 36 | +0.33 | yes |
| EUR/USD | 12-16 10:00 | 1377 | 4 | 0 | 85 | 38 | -0.04 |  |
| EUR/GBP | 12-16 10:00 | 1377 | 5 | 0 | 81 | 26 | -1.33 | yes |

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
- USD/JPY: short -0.03%
- USD/JPY: long -0.08%
- USD/JPY: short -0.09%
- USD/JPY: long +0.08%
- USD/JPY totals: long 49 trades -0.70%, short 42 trades -0.77%
- GBP/USD: short +0.25%
- GBP/USD: short +0.16%
- GBP/USD: short -0.09%
- GBP/USD: long -0.08%
- GBP/USD: short +0.14%
- GBP/USD totals: long 39 trades -1.28%, short 47 trades +1.61%
- EUR/USD: long -0.06%
- EUR/USD: short -0.09%
- EUR/USD: long +0.19%
- EUR/USD: short +0.13%
- EUR/USD: short +0.12%
- EUR/USD totals: long 41 trades -0.81%, short 44 trades +0.77%
- EUR/GBP: long -0.06%
- EUR/GBP: long +0.13%
- EUR/GBP: long -0.11%
- EUR/GBP: long -0.05%
- EUR/GBP: long +0.07%
- EUR/GBP totals: long 49 trades -1.00%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-16 09:02 UTC AlpacaCrypto: balance 926.62, equity 971.25, free 926.62
- 2026-12-16 09:38 UTC Oanda: balance 633.7810, equity 633.7810, free 633.7810

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-16 05:37,EUR/GBP,buy,5439,0.83804,0.838,-0.0048,1250.0,,1250,filled,conf 4
- 2026-12-16 07:00,USD/JPY,buy,5449,162.038,162.014,-0.0148,5000.0,,5000,filled,conf 4
- 2026-12-16 07:00,GBP/USD,cover,broker,,1.28081,,,,,filled,closed by broker stop/TP; P/L 7.9000
- 2026-12-16 07:00,EUR/GBP,sell,broker,,0.83863,,,,,filled,closed by broker stop/TP; P/L 0.9980
- 2026-12-16 08:08,USD/JPY,sell,broker,,162.169,,,,,filled,closed by broker stop/TP; P/L 4.7310
- 2026-12-16 08:16,EUR/USD,cover,broker,,1.07298,,,,,filled,closed by broker stop/TP; P/L 11.1000
- 2026-12-16 10:00,GBP/USD,short,5459,1.27824,1.27817,-0.0055,5000.0,,5000,filled,conf 4
- 2026-12-16 10:00,EUR/GBP,buy,5465,0.83878,0.83882,0.0048,5000.0,,5000,filled,conf 2

## Recent Gemini decisions
- 2026-12-16 05:11,EUR/USD,short,short,1.07422,0.00015,1.074351,1.074885,1.075295,33.4,0.000369,3,4,a 0.10% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Bearish trend align
- 2026-12-16 05:37,EUR/GBP,buy,long,0.83804,0.00011,0.837965,0.837958,0.837856,53.5,0.000196,3,4,+0.07% (take profit) or -0.05% (stop loss); set from recent volatility,Fresh bullish crossover with posit
- 2026-12-16 07:00,USD/JPY,buy,long,162.038,0.013,162.0093,161.9577,161.9015,66.8,0.0508,3,4,+0.09% (take profit) or -0.06% (stop loss); set from recent volatility,Strong uptrend alignment; but high RSI
- 2026-12-16 10:00,GBP/USD,short,short,1.27824,0.00015,1.27813,1.279214,1.280966,33.7,0.000845,3,4,a 0.20% fall (take profit) or a 0.13% rise (stop loss); set from recent volatility,Favorable alignment;
- 2026-12-16 10:00,EUR/GBP,buy,long,0.83878,0.00011,0.839019,0.83888,0.838478,50.0,0.000497,3,2,+0.18% (take profit) or -0.12% (stop loss); set from recent volatility,Downtrend in recent closes with pri

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-16 09:58 price 43803.35 no_trade score below 2
- Bitcoin 15m 12-16 09:59 price 43766.81 no_trade score below 2
- Bitcoin 15m 12-16 10:00 price 43766 no_trade score below 2
- USD/JPY 12-16 09:58 price 162.084 no_trade re-entry cooldown
- USD/JPY 12-16 09:59 price 162.084 no_trade re-entry cooldown
- USD/JPY 12-16 10:00 price 162.064 no_trade re-entry cooldown
- GBP/USD 12-16 09:58 price 1.27821 no_trade re-entry cooldown
- GBP/USD 12-16 09:59 price 1.27821 no_trade re-entry cooldown
- GBP/USD 12-16 10:00 price 1.27824 short conf 4: Favorable alignment; but weak momentum and price bouncing off recent lows. | 5000 
- EUR/USD 12-16 09:58 price 1.07195 no_trade re-entry cooldown
- EUR/USD 12-16 09:59 price 1.07195 no_trade re-entry cooldown
- EUR/USD 12-16 10:00 price 1.07217 no_trade re-entry cooldown
- EUR/GBP 12-16 09:58 price 0.83864 no_trade re-entry cooldown
- EUR/GBP 12-16 09:59 price 0.83864 no_trade re-entry cooldown
- EUR/GBP 12-16 10:00 price 0.83878 buy conf 2: Downtrend in recent closes with price below active EMA resistance | 5000 units (re
