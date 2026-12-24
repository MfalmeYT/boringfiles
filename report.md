# Bot report (generated 2026-12-24 22:31 UTC)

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
| Bitcoin 15m | 12-24 22:31 | 934 | 2 | 0 | 28 | 32 | -23.05 | yes |
| USD/JPY | 12-24 22:30 | 933 | 0 | 933 | 98 | 31 | -1.42 |  |
| GBP/USD | 12-24 22:30 | 934 | 0 | 934 | 95 | 36 | -0.29 |  |
| EUR/USD | 12-24 22:30 | 934 | 0 | 934 | 93 | 41 | +0.95 |  |
| EUR/GBP | 12-24 22:31 | 934 | 0 | 934 | 90 | 29 | -1.22 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x933 GBP/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x932 EUR/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x931 USD/JPY: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x929 EUR/GBP: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x4 EUR/GBP: OANDA position 520: temporary gateway error (HTML page)
- x2 EUR/USD: OANDA position 520: temporary gateway error (HTML page)
- x1 USD/JPY: OANDA position 522: temporary gateway error (HTML page)
- x1 USD/JPY: OANDA position 520: temporary gateway error (HTML page)
- x1 GBP/USD: HTTPSConnectionPool(host='api-fxpractice.oanda.com'; port=443): Read timed out. (read timeout=20)
- x1 EUR/GBP: HTTPSConnectionPool(host='api-fxpractice.oanda.com'; port=443): Read timed out. (read timeout=20)

## OANDA 401 errors, last 24h
- count: 3725; request IDs for OANDA support: 61585185329912626, 61585185770424176, 115628381748899159, 97613983624373740, 61585187041610870, 115628382999346499, 79599586335391294, 61585188262472559, 61585188715573525, 79599587929256124

## Latest closed trades
- Bitcoin 15m: long +2.86%
- Bitcoin 15m: long -2.50%
- Bitcoin 15m: long -2.18%
- Bitcoin 15m: long +2.90%
- Bitcoin 15m: long -2.38%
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
- 2026-12-24 21:38 UTC AlpacaCrypto: balance 924.14, equity 968.68, free 924.14

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-23 00:23,Bitcoin 15m,sell,ab36f810-25f5-41c2-a7c8-33f58e464d8c,47613.22,47521.27,-0.1931,0.000905314,0.000905314,,filled,STOP LOSS (-2.1%)
- 2026-12-23 00:25,Bitcoin 15m,buy,22e3cfba-3f5c-4bd0-a5ee-e666e3d0f431,47475.7225,47632.312,0.3298,0.00092672,,45,filled,conf 4
- 2026-12-23 14:25,Bitcoin 15m,sell,dfca1646-1f8a-40b5-baa0-bfc5cd9835f8,46677.94,46688.826,0.0233,0.000924403,0.000924403,,filled,STOP LOSS (-2.0%)
- 2026-12-23 17:49,Bitcoin 15m,buy,8c4b0f28-622d-4a8b-b6dd-45f781d2aec0,47036.565,47068.22,0.0673,0.000937896,,45,filled,conf 4
- 2026-12-24 13:02,Bitcoin 15m,sell,8b103bc4-e1a0-4426-9436-54f3900429bc,48635.6165,48628.02,-0.0156,0.000935551,0.000935551,,filled,TAKE PROFIT (3.3%)
- 2026-12-24 15:03,Bitcoin 15m,buy,9d931d7f-6d7c-47b9-bb25-2e610be9b76c,49097.027,49167.93,0.1444,0.000897371,,45,filled,conf 3
- 2026-12-24 20:18,Bitcoin 15m,sell,cbcc6c56-2b35-4e88-8ffc-8a47fd850aee,48174.655,48239.08,0.1337,0.000895127,0.000895127,,filled,STOP LOSS (-2.0%)
- 2026-12-24 22:31,Bitcoin 15m,buy,b4f9f6d8-da0c-429c-9567-cd27c5892c0f,49402.355,49447.0,0.0904,0.000892701,,45,filled,conf 5

## Recent Gemini decisions
- 2026-12-23 00:25,Bitcoin 15m,buy,long,47475.72,17.565,47880.141,47405.077,46546.099,55.4,421.795,3,4,+3.00% (take profit) or -2.00% (stop loss),Downtrend in recent closes but key EMAs remain bullishly
- 2026-12-23 17:49,Bitcoin 15m,buy,long,47036.57,15.532,46833.44,46830.822,46908.017,57.6,215.851,3,4,+3.00% (take profit) or -2.00% (stop loss),Bullish alignment and RSI support continuation despite EM
- 2026-12-24 13:04,Bitcoin 15m,gemini_hold,long,48705.79,15.227,48390.29,48194.124,47835.151,83.3,168.337,2,2,+3.00% (take profit) or -2.00% (stop loss),Extremely overbought RSI at 83.3 signals an exhau
- 2026-12-24 15:03,Bitcoin 15m,buy,long,49097.03,22.64,48663.67,48442.475,48043.86,78.1,226.923,2,3,+3.00% (take profit) or -2.00% (stop loss),RSI overbought at 78.1 increases risk of short-term pullbac
- 2026-12-24 22:31,Bitcoin 15m,buy,long,49402.36,11.1,48864.131,48790.006,48639.725,66.3,262.808,3,5,+3.00% (take profit) or -2.00% (stop loss),Strong momentum; fresh EMA crossover; and healthy RSI supp

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-24 22:26 price 49254.82 no_trade short-term trend not up
- Bitcoin 15m 12-24 22:28 price 49306.22 no_trade short-term trend not up
- Bitcoin 15m 12-24 22:31 price 49402.36 buy conf 5: Strong momentum; fresh EMA crossover; and healthy RSI support further upside.
- USD/JPY 12-24 22:25 price  error OANDA position 401 [req 61585188073678112]: {"errorMessage":"Insufficient authorization to
- USD/JPY 12-24 22:27 price  error OANDA position 401 [req 115628384077742737]: {"errorMessage":"Insufficient authorization t
- USD/JPY 12-24 22:30 price  error OANDA position 401 [req 61585189273565873]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-24 22:26 price  error OANDA position 401 [req 61585188107242148]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-24 22:27 price  error OANDA position 401 [req 97613985604394635]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-24 22:30 price  error OANDA position 401 [req 79599587836979135]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-24 22:26 price  error OANDA position 401 [req 115628383737859474]: {"errorMessage":"Insufficient authorization t
- EUR/USD 12-24 22:28 price  error OANDA position 401 [req 97613985658928301]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-24 22:30 price  error OANDA position 401 [req 79599587874728688]: {"errorMessage":"Insufficient authorization to
- EUR/GBP 12-24 22:26 price  error OANDA position 401 [req 61585188262472559]: {"errorMessage":"Insufficient authorization to
- EUR/GBP 12-24 22:28 price  error OANDA position 401 [req 61585188715573525]: {"errorMessage":"Insufficient authorization to
- EUR/GBP 12-24 22:31 price  error OANDA position 401 [req 79599587929256124]: {"errorMessage":"Insufficient authorization to
