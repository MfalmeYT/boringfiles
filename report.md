# Bot report (generated 2026-12-08 03:01 UTC)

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
| Bitcoin 15m | 12-08 03:01 | 1420 | 2 | 0 | 11 | 27 | -12.03 |  |
| USD/JPY | 12-08 03:01 | 1359 | 4 | 2 | 68 | 29 | -1.43 | yes |
| GBP/USD | 12-08 03:01 | 1359 | 4 | 2 | 64 | 34 | +0.02 |  |
| EUR/USD | 12-08 03:01 | 1359 | 3 | 0 | 62 | 39 | +0.10 |  |
| EUR/GBP | 12-08 03:01 | 1359 | 2 | 1 | 59 | 27 | -0.80 | yes |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x2 USD/JPY: OANDA candles 504: temporary gateway error (HTML page)
- x2 GBP/USD: OANDA candles 504: temporary gateway error (HTML page)
- x1 EUR/GBP: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long +2.51%
- Bitcoin 15m: long -2.59%
- Bitcoin 15m: long -2.55%
- USD/JPY: short -0.03%
- USD/JPY: long -0.04%
- USD/JPY: long -0.08%
- USD/JPY: short +0.16%
- USD/JPY: long -0.05%
- USD/JPY totals: long 35 trades -0.96%, short 33 trades -0.46%
- GBP/USD: short -0.02%
- GBP/USD: long -0.07%
- GBP/USD: long -0.13%
- GBP/USD: short -0.05%
- GBP/USD: short +0.10%
- GBP/USD totals: long 30 trades -0.62%, short 34 trades +0.63%
- EUR/USD: long -0.11%
- EUR/USD: short -0.07%
- EUR/USD: short -0.03%
- EUR/USD: long +0.16%
- EUR/USD: long -0.01%
- EUR/USD totals: long 33 trades -0.44%, short 29 trades +0.53%
- EUR/GBP: long +0.08%
- EUR/GBP: long +0.09%
- EUR/GBP: short -0.08%
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.09%
- EUR/GBP totals: long 35 trades -0.63%, short 24 trades -0.17%

## Account (latest hourly snapshot)
- 2026-12-08 02:32 UTC AlpacaCrypto: balance 929.82, equity 975.79, free 929.82
- 2026-12-08 02:50 UTC Oanda: balance 715.4790, equity 713.7257, free 442.0782

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-07 23:00,EUR/GBP,sell,broker,,0.83542,,,,,filled,closed by broker stop/TP; P/L -5.7097
- 2026-12-08 00:01,USD/JPY,sell,broker,,160.275,,,,,filled,closed by broker stop/TP; P/L -6.6795
- 2026-12-08 00:01,GBP/USD,short,4042,1.2998,1.29976,-0.0031,5000.0,,5000,filled,conf 3
- 2026-12-08 00:32,Bitcoin 15m,sell,61c4a8aa-d99b-42cf-8cbe-b263e184591b,47091.9,47044.05,-0.1016,0.000915182,0.000915182,,filled,STOP LOSS (-2.0%)
- 2026-12-08 02:00,EUR/GBP,buy,4048,0.8368,0.83682,0.0024,5000.0,,5000,filled,conf 4
- 2026-12-08 02:10,GBP/USD,cover,broker,,1.29854,,,,,filled,closed by broker stop/TP; P/L 6.1000
- 2026-12-08 02:15,EUR/USD,sell,4056,1.08623,1.0862,-0.0028,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-08 03:01,USD/JPY,buy,4060,160.383,160.384,0.0006,5000.0,,5000,filled,conf 4

## Recent Gemini decisions
- 2026-12-07 18:31,Bitcoin 15m,buy,long,48079.4,11.19,47680.91,47477.038,47376.533,61.4,405.786,3,4,+3.00% (take profit) or -2.00% (stop loss),Strong EMA alignment and RSI support upward trend despite m
- 2026-12-07 23:00,USD/JPY,buy,long,160.362,0.023,160.3639,160.3602,160.3993,49.8,0.053,2,3,+0.10% (take profit) or -0.07% (stop loss); set from recent volatility,Price flat below EMA50 with neutral RSI
- 2026-12-08 00:01,GBP/USD,short,short,1.2998,0.00016,1.299657,1.299661,1.299599,53.0,0.000417,2,3,a 0.10% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Price above EMA50 co
- 2026-12-08 02:00,EUR/GBP,buy,long,0.8368,0.0001,0.836666,0.83654,0.836238,61.6,0.000215,3,4,+0.08% (take profit) or -0.05% (stop loss); set from recent volatility,Solid bullish alignment but low volat
- 2026-12-08 03:01,USD/JPY,buy,long,160.383,0.014,160.3593,160.3455,160.3713,53.9,0.0718,3,4,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Bullish alignment and EMA cross suppor

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-08 02:59 price 46844.05 no_trade score below 2
- Bitcoin 15m 12-08 03:00 price 46798.95 no_trade score below 2
- Bitcoin 15m 12-08 03:01 price 46841.47 no_trade score below 2
- USD/JPY 12-08 02:59 price 160.425 no_trade re-entry cooldown
- USD/JPY 12-08 03:00 price 160.383 no_trade re-entry cooldown
- USD/JPY 12-08 03:01 price 160.383 buy conf 4: Bullish alignment and EMA cross support upside despite recent slight pullback | 50
- GBP/USD 12-08 02:59 price 1.2986 no_trade re-entry cooldown
- GBP/USD 12-08 03:00 price 1.29878 no_trade re-entry cooldown
- GBP/USD 12-08 03:01 price 1.29878 no_trade re-entry cooldown
- EUR/USD 12-08 02:59 price 1.08653 no_trade re-entry cooldown
- EUR/USD 12-08 03:00 price 1.08654 no_trade re-entry cooldown
- EUR/USD 12-08 03:01 price 1.08654 no_trade re-entry cooldown
- EUR/GBP 12-08 02:59 price 0.83668 holding -0.0%
- EUR/GBP 12-08 03:00 price 0.83658 holding -0.0%
- EUR/GBP 12-08 03:01 price 0.83658 holding -0.0%
