# Bot report (generated 2026-12-07 01:02 UTC)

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
| Bitcoin 15m | 12-07 01:02 | 1439 | 1 | 0 | 8 | 25 | -9.39 | yes |
| USD/JPY | 12-07 01:02 | 123 | 1 | 0 | 64 | 30 | -1.41 | yes |
| GBP/USD | 12-07 01:02 | 123 | 1 | 0 | 59 | 36 | +0.19 | yes |
| EUR/USD | 12-07 01:02 | 123 | 1 | 0 | 59 | 39 | -0.02 |  |
| EUR/GBP | 12-07 01:02 | 123 | 0 | 0 | 57 | 28 | -0.70 |  |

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
- USD/JPY: short -0.11%
- USD/JPY: long +0.15%
- USD/JPY: short -0.08%
- USD/JPY: long -0.12%
- USD/JPY: short -0.03%
- USD/JPY totals: long 32 trades -0.79%, short 32 trades -0.62%
- GBP/USD: long -0.10%
- GBP/USD: long -0.07%
- GBP/USD: short +0.11%
- GBP/USD: short -0.14%
- GBP/USD: long -0.02%
- GBP/USD totals: long 28 trades -0.42%, short 31 trades +0.61%
- EUR/USD: long -0.11%
- EUR/USD: short +0.17%
- EUR/USD: short -0.25%
- EUR/USD: long -0.11%
- EUR/USD: short -0.07%
- EUR/USD totals: long 31 trades -0.58%, short 28 trades +0.57%
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.00%
- EUR/GBP: long +0.08%
- EUR/GBP: long +0.09%
- EUR/GBP: short -0.08%
- EUR/GBP totals: long 34 trades -0.54%, short 23 trades -0.16%

## Account (latest hourly snapshot)
- 2026-12-07 00:17 UTC Oanda: balance 729.7596, equity 721.8641, free 5.3641
- 2026-12-07 00:58 UTC AlpacaCrypto: balance 887, equity 977.9, free 887

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-04 21:30,USD/JPY,cover,3878,160.691,160.696,0.0031,1250.0,1250.0,,filled,WEEKEND FLATTEN (-0.0%)
- 2026-12-04 21:30,GBP/USD,sell,3882,1.29898,1.29879,-0.0146,10000.0,10000.0,,filled,WEEKEND FLATTEN (0.1%)
- 2026-12-04 21:30,EUR/USD,sell,3886,1.0829,1.08285,-0.0046,1250.0,1250.0,,filled,WEEKEND FLATTEN (-0.1%)
- 2026-12-06 13:01,Bitcoin 15m,buy,e09ba819-b835-419d-8144-fab84e674807,46281.0545,46240.6,-0.0874,0.000954111,,45,filled,conf 4
- 2026-12-06 23:03,USD/JPY,buy,3888,160.691,160.736,0.028,10000.0,,10000,filled,conf 4
- 2026-12-06 23:03,EUR/USD,short,3892,1.08225,1.08209,-0.0148,10000.0,,10000,filled,conf 4
- 2026-12-07 01:02,GBP/USD,short,3902,1.29868,1.29879,0.0085,2500.0,,2500,filled,conf 3
- 2026-12-07 01:02,EUR/USD,cover,broker,,1.08306,,,,,filled,closed by broker stop/TP; P/L -9.7000

## Recent Gemini decisions
- 2026-12-06 12:46,Bitcoin 15m,gemini_hold,long,46993.97,10.291,45770.462,45065.217,44389.179,85.3,427.258,2,2,+3.00% (take profit) or -2.00% (stop loss),Extremely overbought RSI 85.3 after parabolic mo
- 2026-12-06 13:01,Bitcoin 15m,buy,long,46281.05,14.004,45785.449,45130.694,44431.0,69.7,442.848,3,4,+3.00% (take profit) or -2.00% (stop loss),Strong uptrend intact despite recent mild pull-back from p
- 2026-12-06 23:03,USD/JPY,buy,long,160.691,0.035,160.688,160.6804,160.7214,50.7,0.0586,2,4,+0.11% (take profit) or -0.07% (stop loss); set from recent volatility,Short-term momentum is bullish; but lon
- 2026-12-06 23:03,EUR/USD,short,short,1.08225,0.00035,1.082468,1.082683,1.082451,42.9,0.000487,3,4,a 0.13% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Downtrend intact wi
- 2026-12-07 01:02,GBP/USD,short,short,1.29868,0.00032,1.29863,1.298724,1.298326,49.6,0.000493,2,3,a 0.11% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Mixed EMAs; neutral 

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-07 01:00 price 46161.86 holding -0.2%
- Bitcoin 15m 12-07 01:01 price 46138.51 holding -0.2%
- Bitcoin 15m 12-07 01:02 price 46030.32 holding -0.5%
- USD/JPY 12-07 01:00 price 160.758 holding 0.0%
- USD/JPY 12-07 01:01 price 160.758 holding 0.0%
- USD/JPY 12-07 01:02 price 160.758 holding 0.0%
- GBP/USD 12-07 01:00 price 1.29868 no_trade max 3 open positions reached
- GBP/USD 12-07 01:01 price 1.29868 no_trade max 3 open positions reached
- GBP/USD 12-07 01:02 price 1.29868 short conf 3: Mixed EMAs; neutral RSI; and flat recent price action show no trend. | 2500 units 
- EUR/USD 12-07 01:00 price 1.08258 holding SHORT -0.0%
- EUR/USD 12-07 01:01 price 1.08258 holding SHORT -0.0%
- EUR/USD 12-07 01:02 price 1.08306 cover closed by broker stop/TP; P/L -9.7000
- EUR/GBP 12-07 01:00 price 0.8336 no_trade max 3 open positions reached
- EUR/GBP 12-07 01:01 price 0.8336 no_trade max 3 open positions reached
- EUR/GBP 12-07 01:02 price 0.8336 no_trade max 3 open positions reached
