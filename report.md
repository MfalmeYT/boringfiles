# Bot report (generated 2026-12-22 20:57 UTC)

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
| Bitcoin 15m | 12-22 20:57 | 1238 | 3 | 0 | 24 | 33 | -18.89 |  |
| USD/JPY | 12-22 20:57 | 1238 | 0 | 1238 | 98 | 31 | -1.42 |  |
| GBP/USD | 12-22 20:57 | 1238 | 0 | 1238 | 95 | 36 | -0.29 |  |
| EUR/USD | 12-22 20:57 | 1238 | 0 | 1238 | 93 | 41 | +0.95 |  |
| EUR/GBP | 12-22 20:57 | 1238 | 0 | 1238 | 90 | 29 | -1.22 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1235 USD/JPY: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1235 EUR/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1233 GBP/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1233 EUR/GBP: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x5 GBP/USD: OANDA position 520: temporary gateway error (HTML page)
- x5 EUR/GBP: OANDA position 520: temporary gateway error (HTML page)
- x3 USD/JPY: OANDA position 520: temporary gateway error (HTML page)
- x3 EUR/USD: OANDA position 520: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 4936; request IDs for OANDA support: 97613235074988682, 115627633881311913, 115627634271521127, 79598837538845728, 115627634850546819, 115627635161045503, 115627635475738539, 115627635786237024, 115627636084152906, 115627636659002565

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
- 2026-12-22 20:19 UTC AlpacaCrypto: balance 880.98, equity 969.18, free 880.98

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-19 03:30,Bitcoin 15m,buy,5d166fe6-b480-4f8a-aebb-df38297a115d,46846.5105,46881.35,0.0744,0.000941483,,45,filled,conf 4
- 2026-12-20 22:33,Bitcoin 15m,sell,2c256f57-52dc-451b-960f-ba5291453880,45874.952,45945.5125,0.1538,0.000939129,0.000939129,,filled,STOP LOSS (-2.1%)
- 2026-12-22 03:12,Bitcoin 15m,buy,b2130d4b-e0d1-4f57-96a1-c4882b940b45,45665.29,45708.4,0.0944,0.000965404,,45,filled,conf 4
- 2026-12-22 03:13,Bitcoin 15m,sell,ac81e353-9d63-41dc-9995-bf62c63c8f8c,45691.3905,45676.31,-0.033,0.00096299,0.00096299,,filled,TIME STOP (72h; -0.0%)
- 2026-12-22 05:15,Bitcoin 15m,buy,c579a3c6-9b79-4900-91f2-d8e38b09c024,45598.133,45603.9,0.0126,0.000967815,,45,filled,conf 4
- 2026-12-22 06:02,Bitcoin 15m,sell,f9eea6c9-b369-4f28-bb9f-bfd5b70b3315,44678.655,44648.9,-0.0666,0.000965395,0.000965395,,filled,STOP LOSS (-2.0%)
- 2026-12-22 19:55,Bitcoin 15m,buy,12747f98-b21f-42cc-b660-307c4555c957,45460.54,45431.2,-0.0645,0.000971399,,45,filled,conf 5
- 2026-12-22 20:52,Bitcoin 15m,sell,a96b3f83-4945-477f-a01c-65fc9a9ad5e7,46987.8585,46887.8,-0.2129,0.00096897,0.00096897,,filled,TAKE PROFIT (3.4%)

## Recent Gemini decisions
- 2026-12-19 03:30,Bitcoin 15m,buy,long,46846.51,18.765,46738.509,46426.943,45911.036,65.1,272.256,3,4,+3.00% (take profit) or -2.00% (stop loss),Bullish EMA alignment and RSI support uptrend; but conso
- 2026-12-22 03:12,Bitcoin 15m,buy,long,45665.29,10.8,45268.01,45097.59,45049.512,71.4,187.922,2,4,+3.00% (take profit) or -2.00% (stop loss),Strong uptrend across EMAs; though RSI is slightly overbough
- 2026-12-22 05:15,Bitcoin 15m,buy,long,45598.13,12.066,45585.759,45399.547,45213.139,61.3,179.377,3,4,+3.00% (take profit) or -2.00% (stop loss),Bullish EMA alignment and healthy RSI support mild upwar
- 2026-12-22 19:55,Bitcoin 15m,buy,long,45460.54,12.477,45248.034,45236.155,45230.919,58.8,180.887,3,5,+3.00% (take profit) or -2.00% (stop loss),Fresh bullish EMA crossover with strong upward momentum 
- 2026-12-22 20:54,Bitcoin 15m,gemini_hold,long,46955.47,18.17,45996.564,45617.945,45404.559,82.3,292.375,2,2,+3.00% (take profit) or -2.00% (stop loss),RSI extremely overbought at 82.3 after strong exh

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-22 20:54 price 46955.47 gemini_hold conf 2: RSI extremely overbought at 82.3 after strong exhausted upward spike
- Bitcoin 15m 12-22 20:55 price 46974.01 no_trade re-entry cooldown
- Bitcoin 15m 12-22 20:57 price 46882 no_trade re-entry cooldown
- USD/JPY 12-22 20:53 price  error OANDA position 401 [req 115627635656165084]: {"errorMessage":"Insufficient authorization t
- USD/JPY 12-22 20:54 price  error OANDA position 401 [req 115627635962466049]: {"errorMessage":"Insufficient authorization t
- USD/JPY 12-22 20:57 price  error OANDA position 401 [req 61584441012495515]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-22 20:53 price  error OANDA position 401 [req 61584440177616581]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-22 20:55 price  error OANDA position 401 [req 61584440475485623]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-22 20:57 price  error OANDA position 401 [req 97613238066104415]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-22 20:54 price  error OANDA position 401 [req 79598838726121068]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-22 20:55 price  error OANDA position 401 [req 115627636042192235]: {"errorMessage":"Insufficient authorization t
- EUR/USD 12-22 20:57 price  error OANDA position 401 [req 115627636617043405]: {"errorMessage":"Insufficient authorization t
- EUR/GBP 12-22 20:54 price  error OANDA position 401 [req 115627635786237024]: {"errorMessage":"Insufficient authorization t
- EUR/GBP 12-22 20:55 price  error OANDA position 401 [req 115627636084152906]: {"errorMessage":"Insufficient authorization t
- EUR/GBP 12-22 20:57 price  error OANDA position 401 [req 115627636659002565]: {"errorMessage":"Insufficient authorization t
