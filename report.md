# Bot report (generated 2026-12-17 08:19 UTC)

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
| Bitcoin 15m | 12-17 08:19 | 1436 | 1 | 0 | 17 | 29 | -19.32 | yes |
| USD/JPY | 12-17 08:19 | 1375 | 3 | 0 | 94 | 30 | -1.64 |  |
| GBP/USD | 12-17 08:19 | 1375 | 3 | 0 | 88 | 38 | +0.74 | yes |
| EUR/USD | 12-17 08:19 | 1375 | 3 | 0 | 87 | 38 | +0.03 | yes |
| EUR/GBP | 12-17 08:19 | 1375 | 2 | 1 | 83 | 27 | -1.29 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1 EUR/GBP: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long +2.67%
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long -2.70%
- Bitcoin 15m: long +0.20%
- USD/JPY: short -0.09%
- USD/JPY: long +0.08%
- USD/JPY: long -0.10%
- USD/JPY: long -0.02%
- USD/JPY: long -0.05%
- USD/JPY totals: long 52 trades -0.87%, short 42 trades -0.77%
- GBP/USD: short -0.09%
- GBP/USD: long -0.08%
- GBP/USD: short +0.14%
- GBP/USD: short +0.20%
- GBP/USD: short +0.20%
- GBP/USD totals: long 39 trades -1.28%, short 49 trades +2.01%
- EUR/USD: long +0.19%
- EUR/USD: short +0.13%
- EUR/USD: short +0.12%
- EUR/USD: short +0.18%
- EUR/USD: short -0.11%
- EUR/USD totals: long 41 trades -0.81%, short 46 trades +0.84%
- EUR/GBP: long -0.11%
- EUR/GBP: long -0.05%
- EUR/GBP: long +0.07%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.08%
- EUR/GBP totals: long 50 trades -1.05%, short 33 trades -0.25%

## Account (latest hourly snapshot)
- 2026-12-17 07:39 UTC AlpacaCrypto: balance 882.48, equity 972.16, free 882.48
- 2026-12-17 08:15 UTC Oanda: balance 663.8074, equity 660.1700, free 80.3769

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-17 00:30,USD/JPY,sell,5534,162.132,162.127,-0.0031,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-17 00:31,GBP/USD,buy,5542,1.27584,1.27565,-0.0149,1250.0,,1250,filled,conf 3
- 2026-12-17 01:15,EUR/USD,cover,broker,,1.06777,,,,,filled,closed by broker stop/TP; P/L -3.3500
- 2026-12-17 01:26,Bitcoin 15m,buy,aedbf3e8-803c-4ca2-aa28-cec78f7409a2,44633.485,44665.41,0.0715,0.000988323,,45,filled,conf 4
- 2026-12-17 08:00,EUR/GBP,cover,5550,0.83667,0.83672,0.006,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (0.1%)
- 2026-12-17 08:01,USD/JPY,buy,5552,162.168,162.184,0.0099,10000.0,,10000,filled,conf 4
- 2026-12-17 08:19,USD/JPY,sell,broker,,162.082,,,,,filled,closed by broker stop/TP; P/L -6.3558
- 2026-12-17 08:19,EUR/USD,buy,5558,1.06843,1.06883,0.0374,10000.0,,10000,filled,conf 4

## Recent Gemini decisions
- 2026-12-16 18:58,EUR/USD,short,short,1.0666,0.00014,1.067151,1.068234,1.070155,29.9,0.000676,2,2,a 0.19% fall (take profit) or a 0.13% rise (stop loss); set from recent volatility,RSI at 29.9 indicate
- 2026-12-17 00:31,GBP/USD,buy,long,1.27584,0.00018,1.275849,1.275615,1.275988,53.3,0.00059,2,3,+0.14% (take profit) or -0.09% (stop loss); set from recent volatility,Price is capped below EMA50 despite
- 2026-12-17 01:26,Bitcoin 15m,buy,long,44633.49,11.568,44278.624,44028.972,43836.826,74.8,260.491,2,4,+3.00% (take profit) or -2.00% (stop loss),Strong uptrend across EMAs; but overbought RSI suggests 
- 2026-12-17 08:01,USD/JPY,buy,long,162.168,0.012,162.1225,162.1213,162.1267,56.2,0.0526,3,4,+0.10% (take profit) or -0.06% (stop loss); set from recent volatility,Bullish EMA crossover supported by sco
- 2026-12-17 08:19,EUR/USD,buy,long,1.06843,0.00014,1.067947,1.067846,1.067935,61.7,0.000451,3,4,+0.13% (take profit) or -0.08% (stop loss); set from recent volatility,Strong momentum and bullish EMAs; 

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-17 08:17 price 45154.51 holding 1.1%
- Bitcoin 15m 12-17 08:18 price 45153.01 holding 1.1%
- Bitcoin 15m 12-17 08:19 price 45114.24 holding 1.0%
- USD/JPY 12-17 08:17 price 162.122 holding -0.0%
- USD/JPY 12-17 08:18 price 162.122 holding -0.0%
- USD/JPY 12-17 08:19 price 162.082 sell closed by broker stop/TP; P/L -6.3558
- GBP/USD 12-17 08:17 price 1.2766 holding 0.1%
- GBP/USD 12-17 08:18 price 1.2766 holding 0.1%
- GBP/USD 12-17 08:19 price 1.2766 holding 0.1%
- EUR/USD 12-17 08:17 price 1.06843 no_trade max 3 open positions reached
- EUR/USD 12-17 08:18 price 1.06843 no_trade max 3 open positions reached
- EUR/USD 12-17 08:19 price 1.06843 buy conf 4: Strong momentum and bullish EMAs; but price is near local resistance
- EUR/GBP 12-17 08:17 price 0.83692 no_trade re-entry cooldown
- EUR/GBP 12-17 08:18 price 0.83692 no_trade re-entry cooldown
- EUR/GBP 12-17 08:19 price 0.83692 no_trade re-entry cooldown
