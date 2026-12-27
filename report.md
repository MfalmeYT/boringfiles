# Bot report (generated 2026-12-27 12:34 UTC)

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
| Bitcoin 15m | 12-27 12:33 | 1295 | 2 | 0 | 30 | 30 | -24.76 | yes |
| USD/JPY | 12-27 12:33 | 1294 | 0 | 1294 | 98 | 31 | -1.42 |  |
| GBP/USD | 12-27 12:33 | 1294 | 0 | 1294 | 95 | 36 | -0.29 |  |
| EUR/USD | 12-27 12:33 | 1295 | 0 | 1295 | 93 | 41 | +0.95 |  |
| EUR/GBP | 12-27 12:33 | 1295 | 0 | 1295 | 90 | 29 | -1.22 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1294 GBP/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1294 EUR/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1293 USD/JPY: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1293 EUR/GBP: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1 USD/JPY: HTTPSConnectionPool(host='api-fxpractice.oanda.com'; port=443): Read timed out. (read timeout=20)
- x1 EUR/USD: OANDA position 520: temporary gateway error (HTML page)
- x1 EUR/GBP: OANDA position 520: temporary gateway error (HTML page)
- x1 EUR/GBP: HTTPSConnectionPool(host='api-fxpractice.oanda.com'; port=443): Read timed out. (read timeout=20)

## OANDA 401 errors, last 24h
- count: 5174; request IDs for OANDA support: 115629318897917332, 115629319187414000, 115629319460125343, 115629319741229970, 115629320072683103, 115629320399940509, 115629320718804499, 61586125466253955, 115629321281021032, 115629321822259560

## Latest closed trades
- Bitcoin 15m: long -2.18%
- Bitcoin 15m: long +2.90%
- Bitcoin 15m: long -2.38%
- Bitcoin 15m: long -1.22%
- Bitcoin 15m: long -0.49%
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
- 2026-12-27 11:42 UTC AlpacaCrypto: balance 923.27, equity 967.91, free 923.27

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-24 13:02,Bitcoin 15m,sell,8b103bc4-e1a0-4426-9436-54f3900429bc,48635.6165,48628.02,-0.0156,0.000935551,0.000935551,,filled,TAKE PROFIT (3.3%)
- 2026-12-24 15:03,Bitcoin 15m,buy,9d931d7f-6d7c-47b9-bb25-2e610be9b76c,49097.027,49167.93,0.1444,0.000897371,,45,filled,conf 3
- 2026-12-24 20:18,Bitcoin 15m,sell,cbcc6c56-2b35-4e88-8ffc-8a47fd850aee,48174.655,48239.08,0.1337,0.000895127,0.000895127,,filled,STOP LOSS (-2.0%)
- 2026-12-24 22:31,Bitcoin 15m,buy,b4f9f6d8-da0c-429c-9567-cd27c5892c0f,49402.355,49447.0,0.0904,0.000892701,,45,filled,conf 5
- 2026-12-26 22:31,Bitcoin 15m,sell,d5e7e2cc-e252-40a0-8d82-24f185499a0b,49048.393,48994.92,-0.109,0.000890469,0.000890469,,filled,TIME STOP (48h; -0.8%)
- 2026-12-27 00:32,Bitcoin 15m,buy,69b79407-6e1e-4540-9957-72f13baf69bf,49393.66,49422.93,0.0593,0.000893021,,45,filled,conf 5
- 2026-12-27 00:33,Bitcoin 15m,sell,4a5e828e-20d5-4933-bd1a-fa5574d9439d,49398.525,49403.55,0.0102,0.000890788,0.000890788,,filled,TIME STOP (50h; -0.0%)
- 2026-12-27 12:33,Bitcoin 15m,buy,88de258a-8078-4ca8-bc63-054c35dbdf60,49691.67,49714.5,0.0459,0.00088753,,45,filled,conf 3

## Recent Gemini decisions
- 2026-12-24 13:04,Bitcoin 15m,gemini_hold,long,48705.79,15.227,48390.29,48194.124,47835.151,83.3,168.337,2,2,+3.00% (take profit) or -2.00% (stop loss),Extremely overbought RSI at 83.3 signals an exhau
- 2026-12-24 15:03,Bitcoin 15m,buy,long,49097.03,22.64,48663.67,48442.475,48043.86,78.1,226.923,2,3,+3.00% (take profit) or -2.00% (stop loss),RSI overbought at 78.1 increases risk of short-term pullbac
- 2026-12-24 22:31,Bitcoin 15m,buy,long,49402.36,11.1,48864.131,48790.006,48639.725,66.3,262.808,3,5,+3.00% (take profit) or -2.00% (stop loss),Strong momentum; fresh EMA crossover; and healthy RSI supp
- 2026-12-27 00:32,Bitcoin 15m,buy,long,49393.66,8.313,49325.91,49314.792,49320.621,55.8,114.549,3,5,+3.00% (take profit) or -2.00% (stop loss),Bullish EMA crossover with price holding above all key mov
- 2026-12-27 12:33,Bitcoin 15m,buy,long,49691.67,9.959,49768.652,49697.517,49547.365,51.9,146.914,3,3,+3.00% (take profit) or -2.00% (stop loss),Price sits below EMA9 and EMA21 despite overall bullish t

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-27 12:30 price 49693.62 no_trade paused after 3 losses in a row
- Bitcoin 15m 12-27 12:31 price 49711.29 no_trade paused after 3 losses in a row
- Bitcoin 15m 12-27 12:33 price 49691.67 buy conf 3: Price sits below EMA9 and EMA21 despite overall bullish trend
- USD/JPY 12-27 12:30 price  error OANDA position 401 [req 115629320878237492]: {"errorMessage":"Insufficient authorization t
- USD/JPY 12-27 12:31 price  error OANDA position 401 [req 115629321171933249]: {"errorMessage":"Insufficient authorization t
- USD/JPY 12-27 12:33 price  error OANDA position 401 [req 115629321713173443]: {"errorMessage":"Insufficient authorization t
- GBP/USD 12-27 12:30 price  error OANDA position 401 [req 115629320915999874]: {"errorMessage":"Insufficient authorization t
- GBP/USD 12-27 12:31 price  error OANDA position 401 [req 61586125680214438]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-27 12:33 price  error OANDA position 401 [req 115629321750933828]: {"errorMessage":"Insufficient authorization t
- EUR/USD 12-27 12:30 price  error OANDA position 401 [req 61586125424301410]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-27 12:31 price  error OANDA position 401 [req 61586125717972278]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-27 12:33 price  error OANDA position 401 [req 61586126259165806]: {"errorMessage":"Insufficient authorization to
- EUR/GBP 12-27 12:30 price  error OANDA position 401 [req 61586125466253955]: {"errorMessage":"Insufficient authorization to
- EUR/GBP 12-27 12:31 price  error OANDA position 401 [req 115629321281021032]: {"errorMessage":"Insufficient authorization t
- EUR/GBP 12-27 12:33 price  error OANDA position 401 [req 115629321822259560]: {"errorMessage":"Insufficient authorization t
