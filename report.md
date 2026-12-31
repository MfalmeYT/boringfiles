# Bot report (generated 2026-12-31 22:44 UTC)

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
| Bitcoin 15m | 12-31 22:44 | 1318 | 2 | 0 | 34 | 29 | -29.65 | yes |
| USD/JPY | 12-31 22:43 | 1317 | 0 | 1317 | 98 | 31 | -1.42 |  |
| GBP/USD | 12-31 22:43 | 1317 | 0 | 1317 | 95 | 36 | -0.29 |  |
| EUR/USD | 12-31 22:44 | 1317 | 0 | 1317 | 93 | 41 | +0.95 |  |
| EUR/GBP | 12-31 22:44 | 1318 | 0 | 1318 | 90 | 29 | -1.22 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1318 EUR/GBP: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1317 USD/JPY: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1317 GBP/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1317 EUR/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}

## OANDA 401 errors, last 24h
- count: 5269; request IDs for OANDA support: 115630922342528834, 61587727076072292, 115630922862792637, 61587727587866973, 79602126337458678, 97616525149477577, 115630923907514703, 79602127163968761, 115630924440376068, 115630924960644394

## Latest closed trades
- Bitcoin 15m: long -0.49%
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.55%
- Bitcoin 15m: long +2.57%
- Bitcoin 15m: long -2.45%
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
- 2026-12-31 22:28 UTC AlpacaCrypto: balance 920.96, equity 964.91, free 920.96

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-28 01:53,Bitcoin 15m,sell,d4220f62-d4a6-4338-b5f9-9353eb1f5d3b,48716.94,48701.845,-0.031,0.000885311,0.000885311,,filled,STOP LOSS (-2.0%)
- 2026-12-28 23:31,Bitcoin 15m,buy,b77830fc-11b4-4a52-b9d5-9e82ed4a8b52,49027.235,49052.21,0.0509,0.000899827,,45,filled,conf 5
- 2026-12-29 15:22,Bitcoin 15m,sell,f90cff0d-3230-4d95-b275-de48e2716fd9,48019.972,48011.162,-0.0183,0.000897577,0.000897577,,filled,STOP LOSS (-2.1%)
- 2026-12-30 05:16,Bitcoin 15m,buy,fab64fc9-15cc-4c81-9909-6f87c6b421e5,48663.2,48676.2,0.0267,0.000906044,,45,filled,conf 5
- 2026-12-31 00:21,Bitcoin 15m,sell,69263465-72d7-407f-b84e-c25e2c61dd12,50157.059,50136.56,-0.0409,0.000903778,0.000903778,,filled,TAKE PROFIT (3.0%)
- 2026-12-31 00:22,Bitcoin 15m,buy,121e14d6-ebc6-44a4-b9cb-7fe31c6c4e2d,50222.92,50253.9,0.0617,0.000878005,,45,filled,conf 4
- 2026-12-31 16:29,Bitcoin 15m,sell,c3c2b634-9a1f-48b6-8097-8d514f47d5f0,49245.096,49206.023,-0.0793,0.000875809,0.000875809,,filled,STOP LOSS (-2.0%)
- 2026-12-31 22:44,Bitcoin 15m,buy,11f3c206-a8ca-42c3-92ab-726abc9d883b,49608.65,49639.25,0.0617,0.000889178,,45,filled,conf 4

## Recent Gemini decisions
- 2026-12-27 12:33,Bitcoin 15m,buy,long,49691.67,9.959,49768.652,49697.517,49547.365,51.9,146.914,3,3,+3.00% (take profit) or -2.00% (stop loss),Price sits below EMA9 and EMA21 despite overall bullish t
- 2026-12-28 23:31,Bitcoin 15m,buy,long,49027.24,7.21,48740.101,48652.186,48574.002,68.7,169.327,3,5,+3.00% (take profit) or -2.00% (stop loss),Strong bullish alignment; price momentum; and high trend i
- 2026-12-30 05:16,Bitcoin 15m,buy,long,48663.2,8.685,48180.0,48124.416,48132.633,66.1,211.665,3,5,+3.00% (take profit) or -2.00% (stop loss),Strong breakout above EMAs with bullish crossover and moment
- 2026-12-31 00:22,Bitcoin 15m,buy,long,50222.92,15.46,49755.114,49328.392,48949.331,75.2,279.307,2,4,+3.00% (take profit) or -2.00% (stop loss),Strong uptrend supported by EMAs; though RSI indicates ov
- 2026-12-31 22:44,Bitcoin 15m,buy,long,49608.65,10.007,49420.341,49419.135,49743.215,56.0,174.536,2,4,+3.00% (take profit) or -2.00% (stop loss),Fresh bullish EMA crossover offset by price below 50 EMA

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-31 22:41 price 49583.09 no_trade score below 2
- Bitcoin 15m 12-31 22:42 price 49548.1 no_trade score below 2
- Bitcoin 15m 12-31 22:44 price 49608.65 buy conf 4: Fresh bullish EMA crossover offset by price below 50 EMA resistance
- USD/JPY 12-31 22:40 price  error OANDA position 401 [req 97616525564838890]: {"errorMessage":"Insufficient authorization to
- USD/JPY 12-31 22:41 price  error OANDA position 401 [req 97616525824961905]: {"errorMessage":"Insufficient authorization to
- USD/JPY 12-31 22:43 price  error OANDA position 401 [req 115630924855750165]: {"errorMessage":"Insufficient authorization t
- GBP/USD 12-31 22:40 price  error OANDA position 401 [req 97616525598403845]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-31 22:41 price  error OANDA position 401 [req 97616525858525723]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-31 22:43 price  error OANDA position 401 [req 79602127873001410]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-31 22:40 price  error OANDA position 401 [req 97616525631967982]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-31 22:42 price  error OANDA position 401 [req 115630924402614169]: {"errorMessage":"Insufficient authorization t
- EUR/USD 12-31 22:44 price  error OANDA position 401 [req 115630924922881625]: {"errorMessage":"Insufficient authorization t
- EUR/GBP 12-31 22:41 price  error OANDA position 401 [req 79602127163968761]: {"errorMessage":"Insufficient authorization to
- EUR/GBP 12-31 22:42 price  error OANDA position 401 [req 115630924440376068]: {"errorMessage":"Insufficient authorization t
- EUR/GBP 12-31 22:44 price  error OANDA position 401 [req 115630924960644394]: {"errorMessage":"Insufficient authorization t
