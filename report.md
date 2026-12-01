# Bot report (generated 2026-12-01 11:07 UTC)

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
| Bitcoin 15m | 12-01 11:07 | 1439 | 1 | 0 | 7 | 29 | -6.75 | yes |
| USD/JPY | 12-01 11:07 | 1378 | 4 | 0 | 54 | 30 | -1.08 | yes |
| GBP/USD | 12-01 11:07 | 1378 | 3 | 0 | 48 | 33 | +0.09 |  |
| EUR/USD | 12-01 11:07 | 1378 | 4 | 1 | 49 | 43 | +0.59 | yes |
| EUR/GBP | 12-01 11:07 | 1378 | 3 | 0 | 48 | 25 | -0.81 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1 EUR/USD: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long -2.51%
- Bitcoin 15m: long -2.45%
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- USD/JPY: short -0.09%
- USD/JPY: long -0.08%
- USD/JPY: long -0.08%
- USD/JPY: short -0.03%
- USD/JPY: long -0.08%
- USD/JPY totals: long 27 trades -0.72%, short 27 trades -0.36%
- GBP/USD: short +0.14%
- GBP/USD: short +0.17%
- GBP/USD: short -0.07%
- GBP/USD: long +0.15%
- GBP/USD: long -0.11%
- GBP/USD totals: long 24 trades -0.33%, short 24 trades +0.43%
- EUR/USD: short +0.08%
- EUR/USD: short -0.04%
- EUR/USD: short +0.14%
- EUR/USD: short -0.12%
- EUR/USD: long +0.13%
- EUR/USD totals: long 27 trades -0.25%, short 22 trades +0.84%
- EUR/GBP: short +0.10%
- EUR/GBP: long -0.04%
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.02%
- EUR/GBP totals: long 28 trades -0.60%, short 20 trades -0.21%

## Account (latest hourly snapshot)
- 2026-12-01 10:10 UTC AlpacaCrypto: balance 888.18, equity 977.69, free 888.18
- 2026-12-01 10:33 UTC Oanda: balance 696.8976, equity 695.1976, free 476.6896

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-01 07:39,GBP/USD,sell,broker,,1.30585,,,,,filled,closed by broker stop/TP; P/L 9.3000
- 2026-12-01 07:39,EUR/GBP,buy,2944,0.8348,0.83501,0.0252,5000.0,,5000,filled,conf 4
- 2026-12-01 07:45,USD/JPY,sell,broker,,159.741,,,,,filled,closed by broker stop/TP; P/L -3.2561
- 2026-12-01 07:50,EUR/GBP,sell,broker,,0.83467,,,,,filled,closed by broker stop/TP; P/L -2.2434
- 2026-12-01 10:32,EUR/USD,buy,2952,1.0925,1.09256,0.0055,10000.0,,10000,filled,conf 2
- 2026-12-01 10:39,GBP/USD,buy,2958,1.30904,1.30882,-0.0168,5000.0,,5000,filled,conf 2
- 2026-12-01 11:07,USD/JPY,short,2966,159.771,159.769,-0.0013,5000.0,,5000,filled,conf 3
- 2026-12-01 11:07,GBP/USD,sell,broker,,1.30757,,,,,filled,closed by broker stop/TP; P/L -6.2500

## Recent Gemini decisions
- 2026-12-01 07:32,USD/JPY,buy,long,159.868,0.014,159.869,159.7959,159.719,65.3,0.0511,3,4,+0.10% (take profit) or -0.06% (stop loss); set from recent volatility,Uptrend intact despite minor pullback; R
- 2026-12-01 07:39,EUR/GBP,buy,long,0.8348,0.00012,0.8346,0.83458,0.834637,61.0,0.000169,3,4,+0.06% (take profit) or -0.04% (stop loss); set from recent volatility,Fresh bullish crossover with upward mo
- 2026-12-01 10:32,EUR/USD,buy,long,1.0925,0.00015,1.091612,1.090839,1.090003,79.9,0.000493,2,2,+0.14% (take profit) or -0.09% (stop loss); set from recent volatility,RSI overbought at 79.9 indicates an
- 2026-12-01 10:39,GBP/USD,buy,long,1.30904,0.00016,1.30791,1.30694,1.305923,81.7,0.000614,2,2,+0.14% (take profit) or -0.09% (stop loss); set from recent volatility,RSI at 81.7 indicates an overbought;
- 2026-12-01 11:07,USD/JPY,short,short,159.771,0.015,159.7716,159.7763,159.7418,50.1,0.0635,2,3,a 0.12% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Price above 50 EMA and 

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-01 11:05 price 61308.74 holding 1.7%
- Bitcoin 15m 12-01 11:06 price 61342.39 holding 1.8%
- Bitcoin 15m 12-01 11:07 price 61352.82 holding 1.8%
- USD/JPY 12-01 11:05 price 159.771 no_trade max 3 open positions reached
- USD/JPY 12-01 11:06 price 159.771 no_trade max 3 open positions reached
- USD/JPY 12-01 11:07 price 159.771 short conf 3: Price above 50 EMA and RSI neutral signal a coin flip | 5000 units (reduced for ma
- GBP/USD 12-01 11:05 price 1.3081 holding -0.1%
- GBP/USD 12-01 11:06 price 1.3081 holding -0.1%
- GBP/USD 12-01 11:07 price 1.30757 sell closed by broker stop/TP; P/L -6.2500
- EUR/USD 12-01 11:05 price 1.09204 holding -0.0%
- EUR/USD 12-01 11:06 price 1.09204 holding -0.0%
- EUR/USD 12-01 11:07 price 1.09204 holding -0.0%
- EUR/GBP 12-01 11:05 price 0.83485 no_trade max 3 open positions reached
- EUR/GBP 12-01 11:06 price 0.83485 no_trade max 3 open positions reached
- EUR/GBP 12-01 11:07 price 0.83485 no_trade max 3 open positions reached
