# Bot report (generated 2026-12-02 14:36 UTC)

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
| Bitcoin 15m | 12-02 14:36 | 1439 | 0 | 0 | 7 | 29 | -6.75 | yes |
| USD/JPY | 12-02 14:36 | 1378 | 2 | 0 | 56 | 30 | -0.99 | yes |
| GBP/USD | 12-02 14:36 | 1378 | 1 | 1 | 50 | 36 | +0.32 |  |
| EUR/USD | 12-02 14:36 | 1378 | 3 | 0 | 53 | 40 | +0.28 |  |
| EUR/GBP | 12-02 14:36 | 1378 | 2 | 0 | 50 | 24 | -0.93 | yes |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1 GBP/USD: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long -2.51%
- Bitcoin 15m: long -2.45%
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- USD/JPY: long -0.08%
- USD/JPY: short -0.03%
- USD/JPY: long -0.08%
- USD/JPY: short -0.06%
- USD/JPY: long +0.16%
- USD/JPY totals: long 28 trades -0.56%, short 28 trades -0.42%
- GBP/USD: short -0.07%
- GBP/USD: long +0.15%
- GBP/USD: long -0.11%
- GBP/USD: short +0.12%
- GBP/USD: long +0.11%
- GBP/USD totals: long 25 trades -0.23%, short 25 trades +0.54%
- EUR/USD: long +0.13%
- EUR/USD: long -0.09%
- EUR/USD: short -0.14%
- EUR/USD: short -0.04%
- EUR/USD: long -0.04%
- EUR/USD totals: long 29 trades -0.37%, short 24 trades +0.65%
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.02%
- EUR/GBP: long -0.07%
- EUR/GBP: long -0.05%
- EUR/GBP totals: long 30 trades -0.71%, short 20 trades -0.21%

## Account (latest hourly snapshot)
- 2026-12-02 13:42 UTC AlpacaCrypto: balance 888.18, equity 976.96, free 888.18
- 2026-12-02 14:05 UTC Oanda: balance 705.8924, equity 709.6999, free 42.4049

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-02 08:08,EUR/GBP,sell,broker,,0.83417,,,,,filled,closed by broker stop/TP; P/L -1.0517
- 2026-12-02 08:50,USD/JPY,sell,broker,,160.996,,,,,filled,closed by broker stop/TP; P/L 14.9419
- 2026-12-02 10:15,GBP/USD,buy,3227,1.30156,1.30159,0.0023,10000.0,,10000,filled,conf 2
- 2026-12-02 10:15,EUR/USD,buy,3237,1.08612,1.08614,0.0018,1250.0,,1250,filled,conf 3
- 2026-12-02 11:25,GBP/USD,sell,broker,,1.30294,,,,,filled,closed by broker stop/TP; P/L 13.5000
- 2026-12-02 11:25,EUR/GBP,short,3243,0.83408,0.83395,-0.0156,10000.0,,10000,filled,conf 4
- 2026-12-02 13:30,EUR/USD,sell,3249,1.08573,1.08558,-0.0138,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-02 13:31,USD/JPY,buy,3255,161.198,161.185,-0.0081,2500.0,,2500,filled,conf 2

## Recent Gemini decisions
- 2026-12-02 07:55,EUR/GBP,buy,long,0.83458,0.00012,0.834561,0.834414,0.834383,60.0,0.00016,3,4,+0.06% (take profit) or -0.04% (stop loss); set from recent volatility,Bullish alignment and score 3; but 
- 2026-12-02 10:15,GBP/USD,buy,long,1.30156,0.00016,1.301811,1.301808,1.301961,45.0,0.000452,2,2,+0.10% (take profit) or -0.07% (stop loss); set from recent volatility,Downtrending price below all EMAs 
- 2026-12-02 10:15,EUR/USD,buy,long,1.08612,0.00014,1.086205,1.086161,1.086285,49.7,0.000545,2,3,+0.15% (take profit) or -0.10% (stop loss); set from recent volatility,Flat EMAs and neutral RSI suggest 
- 2026-12-02 11:25,EUR/GBP,short,short,0.83408,0.00014,0.834275,0.834315,0.834337,44.7,0.000328,3,4,a 0.12% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Fresh crossover and
- 2026-12-02 13:31,USD/JPY,buy,long,161.198,0.017,161.2738,161.2235,161.0317,50.9,0.1317,3,2,+0.25% (take profit) or -0.16% (stop loss); set from recent volatility,Sharp price drop below EMA9 and EMA21 

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-02 14:34 price 59570.71 holding -1.2%
- Bitcoin 15m 12-02 14:35 price 59459.89 holding -1.4%
- Bitcoin 15m 12-02 14:36 price 59362.82 holding -1.5%
- USD/JPY 12-02 14:34 price 161.12 holding -0.0%
- USD/JPY 12-02 14:35 price 161.12 holding -0.0%
- USD/JPY 12-02 14:36 price 161.12 holding -0.0%
- GBP/USD 12-02 14:34 price 1.30196 no_trade max 3 open positions reached
- GBP/USD 12-02 14:35 price 1.30196 no_trade max 3 open positions reached
- GBP/USD 12-02 14:36 price 1.30196 no_trade max 3 open positions reached
- EUR/USD 12-02 14:34 price 1.08552 no_trade re-entry cooldown
- EUR/USD 12-02 14:35 price 1.08552 no_trade re-entry cooldown
- EUR/USD 12-02 14:36 price 1.08552 no_trade re-entry cooldown
- EUR/GBP 12-02 14:34 price 0.83376 holding SHORT 0.0%
- EUR/GBP 12-02 14:35 price 0.83376 holding SHORT 0.0%
- EUR/GBP 12-02 14:36 price 0.83376 holding SHORT 0.0%
