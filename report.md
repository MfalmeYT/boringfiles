# Bot report (generated 2026-12-29 15:58 UTC)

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
| Bitcoin 15m | 12-29 15:58 | 1252 | 1 | 0 | 32 | 28 | -29.77 |  |
| USD/JPY | 12-29 15:58 | 1252 | 0 | 1252 | 98 | 31 | -1.42 |  |
| GBP/USD | 12-29 15:58 | 1252 | 0 | 1252 | 95 | 36 | -0.29 |  |
| EUR/USD | 12-29 15:58 | 1252 | 0 | 1252 | 93 | 41 | +0.95 |  |
| EUR/GBP | 12-29 15:58 | 1252 | 0 | 1252 | 90 | 29 | -1.22 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1252 USD/JPY: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1252 GBP/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1251 EUR/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1251 EUR/GBP: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1 EUR/USD: OANDA position 520: temporary gateway error (HTML page)
- x1 EUR/GBP: HTTPSConnectionPool(host='api-fxpractice.oanda.com'; port=443): Read timed out. (read timeout=20)

## OANDA 401 errors, last 24h
- count: 5006; request IDs for OANDA support: 115630095359423526, 115630095640554402, 115630095909095490, 115630096190233619, 97615697962110608, 115630096744116169, 115630097021052806, 61586901770484528, 79601300562727927, 115630098120428620

## Latest closed trades
- Bitcoin 15m: long -2.38%
- Bitcoin 15m: long -1.22%
- Bitcoin 15m: long -0.49%
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.55%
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
- 2026-12-29 15:16 UTC AlpacaCrypto: balance 878.02, equity 965.2, free 878.02

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-24 22:31,Bitcoin 15m,buy,b4f9f6d8-da0c-429c-9567-cd27c5892c0f,49402.355,49447.0,0.0904,0.000892701,,45,filled,conf 5
- 2026-12-26 22:31,Bitcoin 15m,sell,d5e7e2cc-e252-40a0-8d82-24f185499a0b,49048.393,48994.92,-0.109,0.000890469,0.000890469,,filled,TIME STOP (48h; -0.8%)
- 2026-12-27 00:32,Bitcoin 15m,buy,69b79407-6e1e-4540-9957-72f13baf69bf,49393.66,49422.93,0.0593,0.000893021,,45,filled,conf 5
- 2026-12-27 00:33,Bitcoin 15m,sell,4a5e828e-20d5-4933-bd1a-fa5574d9439d,49398.525,49403.55,0.0102,0.000890788,0.000890788,,filled,TIME STOP (50h; -0.0%)
- 2026-12-27 12:33,Bitcoin 15m,buy,88de258a-8078-4ca8-bc63-054c35dbdf60,49691.67,49714.5,0.0459,0.00088753,,45,filled,conf 3
- 2026-12-28 01:53,Bitcoin 15m,sell,d4220f62-d4a6-4338-b5f9-9353eb1f5d3b,48716.94,48701.845,-0.031,0.000885311,0.000885311,,filled,STOP LOSS (-2.0%)
- 2026-12-28 23:31,Bitcoin 15m,buy,b77830fc-11b4-4a52-b9d5-9e82ed4a8b52,49027.235,49052.21,0.0509,0.000899827,,45,filled,conf 5
- 2026-12-29 15:22,Bitcoin 15m,sell,f90cff0d-3230-4d95-b275-de48e2716fd9,48019.972,48011.162,-0.0183,0.000897577,0.000897577,,filled,STOP LOSS (-2.1%)

## Recent Gemini decisions
- 2026-12-24 15:03,Bitcoin 15m,buy,long,49097.03,22.64,48663.67,48442.475,48043.86,78.1,226.923,2,3,+3.00% (take profit) or -2.00% (stop loss),RSI overbought at 78.1 increases risk of short-term pullbac
- 2026-12-24 22:31,Bitcoin 15m,buy,long,49402.36,11.1,48864.131,48790.006,48639.725,66.3,262.808,3,5,+3.00% (take profit) or -2.00% (stop loss),Strong momentum; fresh EMA crossover; and healthy RSI supp
- 2026-12-27 00:32,Bitcoin 15m,buy,long,49393.66,8.313,49325.91,49314.792,49320.621,55.8,114.549,3,5,+3.00% (take profit) or -2.00% (stop loss),Bullish EMA crossover with price holding above all key mov
- 2026-12-27 12:33,Bitcoin 15m,buy,long,49691.67,9.959,49768.652,49697.517,49547.365,51.9,146.914,3,3,+3.00% (take profit) or -2.00% (stop loss),Price sits below EMA9 and EMA21 despite overall bullish t
- 2026-12-28 23:31,Bitcoin 15m,buy,long,49027.24,7.21,48740.101,48652.186,48574.002,68.7,169.327,3,5,+3.00% (take profit) or -2.00% (stop loss),Strong bullish alignment; price momentum; and high trend i

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-29 15:55 price 48219.57 no_trade score below 2
- Bitcoin 15m 12-29 15:56 price 48272.6 no_trade score below 2
- Bitcoin 15m 12-29 15:58 price 48255.42 no_trade score below 2
- USD/JPY 12-29 15:54 price  error OANDA position 401 [req 79601300168326296]: {"errorMessage":"Insufficient authorization to
- USD/JPY 12-29 15:56 price  error OANDA position 401 [req 115630097470033516]: {"errorMessage":"Insufficient authorization t
- USD/JPY 12-29 15:58 price  error OANDA position 401 [req 79601300990688601]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-29 15:55 price  error OANDA position 401 [req 61586901690771616]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-29 15:56 price  error OANDA position 401 [req 79601300491400927]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-29 15:58 price  error OANDA position 401 [req 115630098044899330]: {"errorMessage":"Insufficient authorization t
- EUR/USD 12-29 15:55 price  error OANDA position 401 [req 115630097256032094]: {"errorMessage":"Insufficient authorization t
- EUR/USD 12-29 15:56 price  error OANDA position 401 [req 79601300529161956]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-29 15:58 price  error OANDA position 401 [req 115630098082664331]: {"errorMessage":"Insufficient authorization t
- EUR/GBP 12-29 15:55 price  error OANDA position 401 [req 61586901770484528]: {"errorMessage":"Insufficient authorization to
- EUR/GBP 12-29 15:56 price  error OANDA position 401 [req 79601300562727927]: {"errorMessage":"Insufficient authorization to
- EUR/GBP 12-29 15:58 price  error OANDA position 401 [req 115630098120428620]: {"errorMessage":"Insufficient authorization t
