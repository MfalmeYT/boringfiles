# Bot report (generated 2026-12-07 01:07 UTC)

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
| Bitcoin 15m | 12-07 01:07 | 1439 | 1 | 0 | 8 | 25 | -9.39 | yes |
| USD/JPY | 12-07 01:07 | 128 | 1 | 0 | 65 | 29 | -1.46 |  |
| GBP/USD | 12-07 01:07 | 128 | 1 | 0 | 59 | 36 | +0.19 | yes |
| EUR/USD | 12-07 01:07 | 128 | 1 | 0 | 59 | 39 | -0.02 |  |
| EUR/GBP | 12-07 01:07 | 128 | 1 | 0 | 57 | 28 | -0.70 | yes |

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
- USD/JPY: long +0.15%
- USD/JPY: short -0.08%
- USD/JPY: long -0.12%
- USD/JPY: short -0.03%
- USD/JPY: long -0.04%
- USD/JPY totals: long 33 trades -0.83%, short 32 trades -0.62%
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
- 2026-12-04 21:30,EUR/USD,sell,3886,1.0829,1.08285,-0.0046,1250.0,1250.0,,filled,WEEKEND FLATTEN (-0.1%)
- 2026-12-06 13:01,Bitcoin 15m,buy,e09ba819-b835-419d-8144-fab84e674807,46281.0545,46240.6,-0.0874,0.000954111,,45,filled,conf 4
- 2026-12-06 23:03,USD/JPY,buy,3888,160.691,160.736,0.028,10000.0,,10000,filled,conf 4
- 2026-12-06 23:03,EUR/USD,short,3892,1.08225,1.08209,-0.0148,10000.0,,10000,filled,conf 4
- 2026-12-07 01:02,GBP/USD,short,3902,1.29868,1.29879,0.0085,2500.0,,2500,filled,conf 3
- 2026-12-07 01:02,EUR/USD,cover,broker,,1.08306,,,,,filled,closed by broker stop/TP; P/L -9.7000
- 2026-12-07 01:07,USD/JPY,sell,broker,,160.62,,,,,filled,closed by broker stop/TP; P/L -7.2936
- 2026-12-07 01:07,EUR/GBP,short,3908,0.8336,0.8337,0.012,10000.0,,10000,filled,conf 3

## Recent Gemini decisions
- 2026-12-06 13:01,Bitcoin 15m,buy,long,46281.05,14.004,45785.449,45130.694,44431.0,69.7,442.848,3,4,+3.00% (take profit) or -2.00% (stop loss),Strong uptrend intact despite recent mild pull-back from p
- 2026-12-06 23:03,USD/JPY,buy,long,160.691,0.035,160.688,160.6804,160.7214,50.7,0.0586,2,4,+0.11% (take profit) or -0.07% (stop loss); set from recent volatility,Short-term momentum is bullish; but lon
- 2026-12-06 23:03,EUR/USD,short,short,1.08225,0.00035,1.082468,1.082683,1.082451,42.9,0.000487,3,4,a 0.13% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Downtrend intact wi
- 2026-12-07 01:02,GBP/USD,short,short,1.29868,0.00032,1.29863,1.298724,1.298326,49.6,0.000493,2,3,a 0.11% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Mixed EMAs; neutral 
- 2026-12-07 01:07,EUR/GBP,short,short,0.8336,0.00017,0.833533,0.833535,0.833714,51.3,0.000264,3,3,a 0.10% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Flat EMAs and neutra

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-07 01:05 price 45884.04 holding -0.8%
- Bitcoin 15m 12-07 01:06 price 45901.56 holding -0.7%
- Bitcoin 15m 12-07 01:07 price 45990.83 holding -0.5%
- USD/JPY 12-07 01:05 price 160.758 holding 0.0%
- USD/JPY 12-07 01:06 price 160.758 holding 0.0%
- USD/JPY 12-07 01:07 price 160.62 sell closed by broker stop/TP; P/L -7.2936
- GBP/USD 12-07 01:05 price 1.29868 holding SHORT 0.0%
- GBP/USD 12-07 01:06 price 1.29868 holding SHORT 0.0%
- GBP/USD 12-07 01:07 price 1.29868 holding SHORT 0.0%
- EUR/USD 12-07 01:05 price 1.08258 no_trade re-entry cooldown
- EUR/USD 12-07 01:06 price 1.08258 no_trade re-entry cooldown
- EUR/USD 12-07 01:07 price 1.08258 no_trade re-entry cooldown
- EUR/GBP 12-07 01:05 price 0.8336 no_trade max 3 open positions reached
- EUR/GBP 12-07 01:06 price 0.8336 no_trade max 3 open positions reached
- EUR/GBP 12-07 01:07 price 0.8336 short conf 3: Flat EMAs and neutral RSI offer no directional edge for short.
