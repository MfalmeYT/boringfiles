# Bot report (generated 2026-12-02 16:47 UTC)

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
| Bitcoin 15m | 12-02 16:47 | 1438 | 0 | 0 | 7 | 29 | -6.75 | yes |
| USD/JPY | 12-02 16:47 | 1377 | 2 | 0 | 57 | 30 | -1.15 |  |
| GBP/USD | 12-02 16:47 | 1377 | 2 | 1 | 50 | 36 | +0.32 | yes |
| EUR/USD | 12-02 16:47 | 1377 | 3 | 0 | 53 | 40 | +0.28 | yes |
| EUR/GBP | 12-02 16:47 | 1377 | 2 | 0 | 51 | 25 | -0.79 |  |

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
- USD/JPY: short -0.03%
- USD/JPY: long -0.08%
- USD/JPY: short -0.06%
- USD/JPY: long +0.16%
- USD/JPY: long -0.17%
- USD/JPY totals: long 29 trades -0.73%, short 28 trades -0.42%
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
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.02%
- EUR/GBP: long -0.07%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.13%
- EUR/GBP totals: long 30 trades -0.71%, short 21 trades -0.08%

## Account (latest hourly snapshot)
- 2026-12-02 16:03 UTC Oanda: balance 701.8130, equity 708.9313, free 84.8882
- 2026-12-02 16:39 UTC AlpacaCrypto: balance 888.18, equity 976.54, free 888.18

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-02 11:25,GBP/USD,sell,broker,,1.30294,,,,,filled,closed by broker stop/TP; P/L 13.5000
- 2026-12-02 11:25,EUR/GBP,short,3243,0.83408,0.83395,-0.0156,10000.0,,10000,filled,conf 4
- 2026-12-02 13:30,EUR/USD,sell,3249,1.08573,1.08558,-0.0138,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-02 13:31,USD/JPY,buy,3255,161.198,161.185,-0.0081,2500.0,,2500,filled,conf 2
- 2026-12-02 14:40,USD/JPY,sell,broker,,160.925,,,,,filled,closed by broker stop/TP; P/L -4.0794
- 2026-12-02 14:40,GBP/USD,short,3267,1.30196,1.3024,0.0338,1250.0,,1250,filled,conf 4
- 2026-12-02 16:47,EUR/USD,short,3273,1.08406,1.08362,-0.0406,10000.0,,10000,filled,conf 4
- 2026-12-02 16:47,EUR/GBP,cover,broker,,0.83296,,,,,filled,closed by broker stop/TP; P/L 12.7519

## Recent Gemini decisions
- 2026-12-02 10:15,EUR/USD,buy,long,1.08612,0.00014,1.086205,1.086161,1.086285,49.7,0.000545,2,3,+0.15% (take profit) or -0.10% (stop loss); set from recent volatility,Flat EMAs and neutral RSI suggest 
- 2026-12-02 11:25,EUR/GBP,short,short,0.83408,0.00014,0.834275,0.834315,0.834337,44.7,0.000328,3,4,a 0.12% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Fresh crossover and
- 2026-12-02 13:31,USD/JPY,buy,long,161.198,0.017,161.2738,161.2235,161.0317,50.9,0.1317,3,2,+0.25% (take profit) or -0.16% (stop loss); set from recent volatility,Sharp price drop below EMA9 and EMA21 
- 2026-12-02 14:40,GBP/USD,short,short,1.30196,0.00018,1.302021,1.302135,1.302052,48.1,0.000659,3,4,a 0.15% fall (take profit) or a 0.10% rise (stop loss); set from recent volatility,Fresh crossover and
- 2026-12-02 16:47,EUR/USD,short,short,1.08406,0.00015,1.084969,1.085422,1.085777,36.2,0.000815,3,4,a 0.23% fall (take profit) or a 0.15% rise (stop loss); set from recent volatility,Full bearish indica

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-02 16:45 price 59705.4 holding -1.0%
- Bitcoin 15m 12-02 16:46 price 59727.33 holding -0.9%
- Bitcoin 15m 12-02 16:47 price 59679.45 holding -1.0%
- USD/JPY 12-02 16:45 price 160.975 no_trade re-entry cooldown
- USD/JPY 12-02 16:46 price 160.975 no_trade re-entry cooldown
- USD/JPY 12-02 16:47 price 160.975 no_trade re-entry cooldown
- GBP/USD 12-02 16:45 price 1.30117 holding SHORT 0.1%
- GBP/USD 12-02 16:46 price 1.30117 holding SHORT 0.1%
- GBP/USD 12-02 16:47 price 1.30117 holding SHORT 0.1%
- EUR/USD 12-02 16:45 price 1.08406 no_trade max 3 open positions reached
- EUR/USD 12-02 16:46 price 1.08406 no_trade max 3 open positions reached
- EUR/USD 12-02 16:47 price 1.08406 short conf 4: Full bearish indicator alignment; but price is near recent support level
- EUR/GBP 12-02 16:45 price 0.83316 holding SHORT 0.1%
- EUR/GBP 12-02 16:46 price 0.83316 holding SHORT 0.1%
- EUR/GBP 12-02 16:47 price 0.83296 cover closed by broker stop/TP; P/L 12.7519
