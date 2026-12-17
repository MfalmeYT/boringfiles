# Bot report (generated 2026-12-17 12:00 UTC)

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
| Bitcoin 15m | 12-17 12:00 | 1436 | 1 | 0 | 17 | 29 | -19.32 | yes |
| USD/JPY | 12-17 12:00 | 1375 | 3 | 0 | 94 | 30 | -1.64 | yes |
| GBP/USD | 12-17 12:00 | 1375 | 3 | 0 | 89 | 38 | +0.86 | yes |
| EUR/USD | 12-17 12:00 | 1375 | 2 | 0 | 88 | 39 | +0.20 |  |
| EUR/GBP | 12-17 12:00 | 1375 | 2 | 1 | 84 | 27 | -1.19 |  |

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
- GBP/USD: long -0.08%
- GBP/USD: short +0.14%
- GBP/USD: short +0.20%
- GBP/USD: short +0.20%
- GBP/USD: long +0.12%
- GBP/USD totals: long 40 trades -1.15%, short 49 trades +2.01%
- EUR/USD: short +0.13%
- EUR/USD: short +0.12%
- EUR/USD: short +0.18%
- EUR/USD: short -0.11%
- EUR/USD: long +0.17%
- EUR/USD totals: long 42 trades -0.64%, short 46 trades +0.84%
- EUR/GBP: long -0.05%
- EUR/GBP: long +0.07%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.08%
- EUR/GBP: long +0.11%
- EUR/GBP totals: long 51 trades -0.94%, short 33 trades -0.25%

## Account (latest hourly snapshot)
- 2026-12-17 11:12 UTC Oanda: balance 673.3766, equity 673.1209, free 138.0159
- 2026-12-17 11:35 UTC AlpacaCrypto: balance 882.48, equity 972.65, free 882.48

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-17 08:19,USD/JPY,sell,broker,,162.082,,,,,filled,closed by broker stop/TP; P/L -6.3558
- 2026-12-17 08:19,EUR/USD,buy,5558,1.06843,1.06883,0.0374,10000.0,,10000,filled,conf 4
- 2026-12-17 08:35,GBP/USD,sell,broker,,1.27743,,,,,filled,closed by broker stop/TP; P/L 2.2250
- 2026-12-17 09:20,EUR/USD,sell,broker,,1.0702,,,,,filled,closed by broker stop/TP; P/L 13.7000
- 2026-12-17 11:00,EUR/GBP,buy,5566,0.83717,0.83714,-0.0036,10000.0,,10000,filled,conf 4
- 2026-12-17 11:19,USD/JPY,short,5574,161.92,161.906,-0.0086,2500.0,,2500,filled,conf 4
- 2026-12-17 12:00,GBP/USD,buy,5582,1.27852,1.27217,-0.4967,5000.0,,5000,filled,conf 4
- 2026-12-17 12:00,EUR/GBP,sell,broker,,0.83805,,,,,filled,closed by broker stop/TP; P/L 11.4983

## Recent Gemini decisions
- 2026-12-17 08:01,USD/JPY,buy,long,162.168,0.012,162.1225,162.1213,162.1267,56.2,0.0526,3,4,+0.10% (take profit) or -0.06% (stop loss); set from recent volatility,Bullish EMA crossover supported by sco
- 2026-12-17 08:19,EUR/USD,buy,long,1.06843,0.00014,1.067947,1.067846,1.067935,61.7,0.000451,3,4,+0.13% (take profit) or -0.08% (stop loss); set from recent volatility,Strong momentum and bullish EMAs; 
- 2026-12-17 11:00,EUR/GBP,buy,long,0.83717,8e-05,0.837133,0.836898,0.836796,60.3,0.00029,3,4,+0.10% (take profit) or -0.07% (stop loss); set from recent volatility,Bullish alignment and RSI support; bu
- 2026-12-17 11:19,USD/JPY,short,short,161.92,0.014,161.9609,162.0167,162.0697,35.3,0.0575,3,4,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Strong trend alignment o
- 2026-12-17 12:00,GBP/USD,buy,long,1.27852,0.00022,1.278379,1.278002,1.2773,57.7,0.000727,3,4,+0.17% (take profit) or -0.11% (stop loss); set from recent volatility,Bullish EMA alignment and RSI suppor

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-17 11:58 price 45691.06 holding 2.3%
- Bitcoin 15m 12-17 11:59 price 45728.12 holding 2.4%
- Bitcoin 15m 12-17 12:00 price 45709.37 holding 2.3%
- USD/JPY 12-17 11:58 price 161.915 holding SHORT -0.0%
- USD/JPY 12-17 11:59 price 161.915 holding SHORT -0.0%
- USD/JPY 12-17 12:00 price 161.937 holding SHORT -0.0%
- GBP/USD 12-17 11:58 price 1.27846 no_trade max 3 open positions reached
- GBP/USD 12-17 11:59 price 1.27846 no_trade max 3 open positions reached
- GBP/USD 12-17 12:00 price 1.27852 buy conf 4: Bullish EMA alignment and RSI support slight upward bias despite sideways consolid
- EUR/USD 12-17 11:58 price 1.07015 no_trade re-entry cooldown
- EUR/USD 12-17 11:59 price 1.07015 no_trade re-entry cooldown
- EUR/USD 12-17 12:00 price 1.07022 no_trade re-entry cooldown
- EUR/GBP 12-17 11:58 price 0.83706 holding -0.0%
- EUR/GBP 12-17 11:59 price 0.83706 holding -0.0%
- EUR/GBP 12-17 12:00 price 0.83805 sell closed by broker stop/TP; P/L 11.4983
