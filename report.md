# Bot report (generated 2026-12-24 03:53 UTC)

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
| Bitcoin 15m | 12-24 03:52 | 1177 | 1 | 0 | 26 | 31 | -23.57 | yes |
| USD/JPY | 12-24 03:52 | 1176 | 0 | 1176 | 98 | 31 | -1.42 |  |
| GBP/USD | 12-24 03:52 | 1177 | 0 | 1177 | 95 | 36 | -0.29 |  |
| EUR/USD | 12-24 03:52 | 1177 | 0 | 1177 | 93 | 41 | +0.95 |  |
| EUR/GBP | 12-24 03:52 | 1177 | 0 | 1177 | 90 | 29 | -1.22 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1170 GBP/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1170 EUR/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1170 EUR/GBP: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1167 USD/JPY: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x8 USD/JPY: OANDA position 520: temporary gateway error (HTML page)
- x7 EUR/USD: OANDA position 520: temporary gateway error (HTML page)
- x6 GBP/USD: OANDA position 520: temporary gateway error (HTML page)
- x6 EUR/GBP: OANDA position 520: temporary gateway error (HTML page)
- x1 USD/JPY: HTTPSConnectionPool(host='api-fxpractice.oanda.com'; port=443): Read timed out. (read timeout=20)
- x1 GBP/USD: HTTPSConnectionPool(host='api-fxpractice.oanda.com'; port=443): Read timed out. (read timeout=20)

## OANDA 401 errors, last 24h
- count: 4677; request IDs for OANDA support: 97613700565062253, 79599302473723963, 97613701442020710, 115628100380838896, 115628100842317294, 115628101295401363, 61584906231758248, 115628102134464033, 79599305553302178, 115628103464378401

## Latest closed trades
- Bitcoin 15m: long -0.44%
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long +2.86%
- Bitcoin 15m: long -2.50%
- Bitcoin 15m: long -2.18%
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
- 2026-12-24 03:26 UTC AlpacaCrypto: balance 879.82, equity 968.33, free 879.82

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-22 06:02,Bitcoin 15m,sell,f9eea6c9-b369-4f28-bb9f-bfd5b70b3315,44678.655,44648.9,-0.0666,0.000965395,0.000965395,,filled,STOP LOSS (-2.0%)
- 2026-12-22 19:55,Bitcoin 15m,buy,12747f98-b21f-42cc-b660-307c4555c957,45460.54,45431.2,-0.0645,0.000971399,,45,filled,conf 5
- 2026-12-22 20:52,Bitcoin 15m,sell,a96b3f83-4945-477f-a01c-65fc9a9ad5e7,46987.8585,46887.8,-0.2129,0.00096897,0.00096897,,filled,TAKE PROFIT (3.4%)
- 2026-12-22 22:52,Bitcoin 15m,buy,f4379397-af81-4dfb-8e3a-99861856b60a,48586.45,48632.0,0.0938,0.000907583,,45,filled,conf 3
- 2026-12-23 00:23,Bitcoin 15m,sell,ab36f810-25f5-41c2-a7c8-33f58e464d8c,47613.22,47521.27,-0.1931,0.000905314,0.000905314,,filled,STOP LOSS (-2.1%)
- 2026-12-23 00:25,Bitcoin 15m,buy,22e3cfba-3f5c-4bd0-a5ee-e666e3d0f431,47475.7225,47632.312,0.3298,0.00092672,,45,filled,conf 4
- 2026-12-23 14:25,Bitcoin 15m,sell,dfca1646-1f8a-40b5-baa0-bfc5cd9835f8,46677.94,46688.826,0.0233,0.000924403,0.000924403,,filled,STOP LOSS (-2.0%)
- 2026-12-23 17:49,Bitcoin 15m,buy,8c4b0f28-622d-4a8b-b6dd-45f781d2aec0,47036.565,47068.22,0.0673,0.000937896,,45,filled,conf 4

## Recent Gemini decisions
- 2026-12-22 19:55,Bitcoin 15m,buy,long,45460.54,12.477,45248.034,45236.155,45230.919,58.8,180.887,3,5,+3.00% (take profit) or -2.00% (stop loss),Fresh bullish EMA crossover with strong upward momentum 
- 2026-12-22 20:54,Bitcoin 15m,gemini_hold,long,46955.47,18.17,45996.564,45617.945,45404.559,82.3,292.375,2,2,+3.00% (take profit) or -2.00% (stop loss),RSI extremely overbought at 82.3 after strong exh
- 2026-12-22 22:52,Bitcoin 15m,buy,long,48586.45,16.372,47915.091,46998.421,46162.179,83.9,449.347,2,3,+3.00% (take profit) or -2.00% (stop loss),Strong uptrend but RSI at 83.9 signals severe overbought
- 2026-12-23 00:25,Bitcoin 15m,buy,long,47475.72,17.565,47880.141,47405.077,46546.099,55.4,421.795,3,4,+3.00% (take profit) or -2.00% (stop loss),Downtrend in recent closes but key EMAs remain bullishly
- 2026-12-23 17:49,Bitcoin 15m,buy,long,47036.57,15.532,46833.44,46830.822,46908.017,57.6,215.851,3,4,+3.00% (take profit) or -2.00% (stop loss),Bullish alignment and RSI support continuation despite EM

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-24 03:47 price 47048.53 holding -0.0%
- Bitcoin 15m 12-24 03:49 price 47032.87 holding -0.1%
- Bitcoin 15m 12-24 03:52 price 47016.84 holding -0.1%
- USD/JPY 12-24 03:46 price  error OANDA position 401 [req 115628101920504322]: {"errorMessage":"Insufficient authorization t
- USD/JPY 12-24 03:48 price  error OANDA position 401 [req 97613703854670642]: {"errorMessage":"Insufficient authorization to
- USD/JPY 12-24 03:52 price  error OANDA position 401 [req 79599306274939726]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-24 03:46 price  error OANDA position 401 [req 115628101979237540]: {"errorMessage":"Insufficient authorization t
- GBP/USD 12-24 03:48 price  error OANDA position 401 [req 79599305440021550]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-24 03:52 price  error OANDA position 401 [req 115628103367886682]: {"errorMessage":"Insufficient authorization t
- EUR/USD 12-24 03:47 price  error OANDA position 401 [req 97613703548371058]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-24 03:48 price  error OANDA position 401 [req 115628102512042037]: {"errorMessage":"Insufficient authorization t
- EUR/USD 12-24 03:52 price  error OANDA position 401 [req 115628103426621018]: {"errorMessage":"Insufficient authorization t
- EUR/GBP 12-24 03:47 price  error OANDA position 401 [req 115628102134464033]: {"errorMessage":"Insufficient authorization t
- EUR/GBP 12-24 03:49 price  error OANDA position 401 [req 79599305553302178]: {"errorMessage":"Insufficient authorization to
- EUR/GBP 12-24 03:52 price  error OANDA position 401 [req 115628103464378401]: {"errorMessage":"Insufficient authorization t
