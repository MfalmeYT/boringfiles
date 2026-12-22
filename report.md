# Bot report (generated 2026-12-22 22:52 UTC)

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
| Bitcoin 15m | 12-22 22:52 | 1238 | 4 | 0 | 24 | 33 | -18.89 | yes |
| USD/JPY | 12-22 22:51 | 1238 | 0 | 1238 | 98 | 31 | -1.42 |  |
| GBP/USD | 12-22 22:51 | 1238 | 0 | 1238 | 95 | 36 | -0.29 |  |
| EUR/USD | 12-22 22:51 | 1238 | 0 | 1238 | 93 | 41 | +0.95 |  |
| EUR/GBP | 12-22 22:52 | 1238 | 0 | 1238 | 90 | 29 | -1.22 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1236 EUR/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1236 EUR/GBP: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1235 USD/JPY: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1234 GBP/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x4 GBP/USD: OANDA position 520: temporary gateway error (HTML page)
- x3 USD/JPY: OANDA position 520: temporary gateway error (HTML page)
- x2 EUR/USD: OANDA position 520: temporary gateway error (HTML page)
- x2 EUR/GBP: OANDA position 520: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 4941; request IDs for OANDA support: 97613263919892787, 97613264226199428, 79598866064753168, 79598866362620680, 61584468154588350, 61584468460841538, 97613265761908318, 97613266064011825, 79598867839380990, 97613266945150812

## Latest closed trades
- Bitcoin 15m: long +3.11%
- Bitcoin 15m: long -2.57%
- Bitcoin 15m: long -0.44%
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long +2.86%
- USD/JPY: long -0.05%
- USD/JPY: short +0.12%
- USD/JPY: short -0.05%
- USD/JPY: short -0.05%
- USD/JPY: long +0.21%
- USD/JPY totals: long 53 trades -0.66%, short 45 trades -0.75%
- GBP/USD: short -0.15%
- GBP/USD: long -0.24%
- GBP/USD: long -0.08%
- GBP/USD: long -0.20%
- GBP/USD: long -0.15%
- GBP/USD totals: long 45 trades -2.15%, short 50 trades +1.87%
- EUR/USD: long +0.19%
- EUR/USD: long +0.25%
- EUR/USD: long -0.06%
- EUR/USD: short +0.19%
- EUR/USD: short +0.18%
- EUR/USD totals: long 45 trades -0.26%, short 48 trades +1.21%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.09%
- EUR/GBP: short +0.10%
- EUR/GBP: short -0.06%
- EUR/GBP: short +0.04%
- EUR/GBP totals: long 53 trades -1.14%, short 37 trades -0.08%

## Account (latest hourly snapshot)
- 2026-12-22 22:20 UTC AlpacaCrypto: balance 926.29, equity 970.6, free 926.29

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-20 22:33,Bitcoin 15m,sell,2c256f57-52dc-451b-960f-ba5291453880,45874.952,45945.5125,0.1538,0.000939129,0.000939129,,filled,STOP LOSS (-2.1%)
- 2026-12-22 03:12,Bitcoin 15m,buy,b2130d4b-e0d1-4f57-96a1-c4882b940b45,45665.29,45708.4,0.0944,0.000965404,,45,filled,conf 4
- 2026-12-22 03:13,Bitcoin 15m,sell,ac81e353-9d63-41dc-9995-bf62c63c8f8c,45691.3905,45676.31,-0.033,0.00096299,0.00096299,,filled,TIME STOP (72h; -0.0%)
- 2026-12-22 05:15,Bitcoin 15m,buy,c579a3c6-9b79-4900-91f2-d8e38b09c024,45598.133,45603.9,0.0126,0.000967815,,45,filled,conf 4
- 2026-12-22 06:02,Bitcoin 15m,sell,f9eea6c9-b369-4f28-bb9f-bfd5b70b3315,44678.655,44648.9,-0.0666,0.000965395,0.000965395,,filled,STOP LOSS (-2.0%)
- 2026-12-22 19:55,Bitcoin 15m,buy,12747f98-b21f-42cc-b660-307c4555c957,45460.54,45431.2,-0.0645,0.000971399,,45,filled,conf 5
- 2026-12-22 20:52,Bitcoin 15m,sell,a96b3f83-4945-477f-a01c-65fc9a9ad5e7,46987.8585,46887.8,-0.2129,0.00096897,0.00096897,,filled,TAKE PROFIT (3.4%)
- 2026-12-22 22:52,Bitcoin 15m,buy,f4379397-af81-4dfb-8e3a-99861856b60a,48586.45,48632.0,0.0938,0.000907583,,45,filled,conf 3

## Recent Gemini decisions
- 2026-12-22 03:12,Bitcoin 15m,buy,long,45665.29,10.8,45268.01,45097.59,45049.512,71.4,187.922,2,4,+3.00% (take profit) or -2.00% (stop loss),Strong uptrend across EMAs; though RSI is slightly overbough
- 2026-12-22 05:15,Bitcoin 15m,buy,long,45598.13,12.066,45585.759,45399.547,45213.139,61.3,179.377,3,4,+3.00% (take profit) or -2.00% (stop loss),Bullish EMA alignment and healthy RSI support mild upwar
- 2026-12-22 19:55,Bitcoin 15m,buy,long,45460.54,12.477,45248.034,45236.155,45230.919,58.8,180.887,3,5,+3.00% (take profit) or -2.00% (stop loss),Fresh bullish EMA crossover with strong upward momentum 
- 2026-12-22 20:54,Bitcoin 15m,gemini_hold,long,46955.47,18.17,45996.564,45617.945,45404.559,82.3,292.375,2,2,+3.00% (take profit) or -2.00% (stop loss),RSI extremely overbought at 82.3 after strong exh
- 2026-12-22 22:52,Bitcoin 15m,buy,long,48586.45,16.372,47915.091,46998.421,46162.179,83.9,449.347,2,3,+3.00% (take profit) or -2.00% (stop loss),Strong uptrend but RSI at 83.9 signals severe overbought

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-22 22:48 price 48522.15 no_trade re-entry cooldown
- Bitcoin 15m 12-22 22:49 price 48568.14 no_trade re-entry cooldown
- Bitcoin 15m 12-22 22:52 price 48586.45 buy conf 3: Strong uptrend but RSI at 83.9 signals severe overbought risk
- USD/JPY 12-22 22:48 price  error OANDA position 401 [req 61584468909728052]: {"errorMessage":"Insufficient authorization to
- USD/JPY 12-22 22:49 price  error OANDA position 401 [req 79598867721911191]: {"errorMessage":"Insufficient authorization to
- USD/JPY 12-22 22:51 price  error OANDA position 401 [req 79598868317650246]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-22 22:48 price  error OANDA position 401 [req 79598867470187713]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-22 22:49 price  error OANDA position 401 [req 97613266269607802]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-22 22:51 price  error OANDA position 401 [req 97613266869624119]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-22 22:48 price  error OANDA position 401 [req 61584468997828974]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-22 22:49 price  error OANDA position 401 [req 79598867797427609]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-22 22:51 price  error OANDA position 401 [req 61584469887217656]: {"errorMessage":"Insufficient authorization to
- EUR/GBP 12-22 22:48 price  error OANDA position 401 [req 97613266064011825]: {"errorMessage":"Insufficient authorization to
- EUR/GBP 12-22 22:49 price  error OANDA position 401 [req 79598867839380990]: {"errorMessage":"Insufficient authorization to
- EUR/GBP 12-22 22:52 price  error OANDA position 401 [req 97613266945150812]: {"errorMessage":"Insufficient authorization to
