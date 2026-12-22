# Bot report (generated 2026-12-22 08:58 UTC)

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
| Bitcoin 15m | 12-22 08:58 | 1215 | 2 | 0 | 23 | 30 | -21.75 |  |
| USD/JPY | 12-22 08:57 | 1215 | 0 | 1215 | 98 | 31 | -1.42 |  |
| GBP/USD | 12-22 08:57 | 1215 | 0 | 1215 | 95 | 36 | -0.29 |  |
| EUR/USD | 12-22 08:57 | 1215 | 0 | 1215 | 93 | 41 | +0.95 |  |
| EUR/GBP | 12-22 08:58 | 1215 | 0 | 1215 | 90 | 29 | -1.22 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1204 USD/JPY: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1204 EUR/GBP: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1203 GBP/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1203 EUR/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x11 USD/JPY: OANDA position 520: temporary gateway error (HTML page)
- x11 GBP/USD: OANDA position 520: temporary gateway error (HTML page)
- x11 EUR/USD: OANDA position 520: temporary gateway error (HTML page)
- x10 EUR/GBP: OANDA position 520: temporary gateway error (HTML page)
- x1 GBP/USD: HTTPSConnectionPool(host='api-fxpractice.oanda.com'; port=443): Read timed out. (read timeout=20)
- x1 EUR/USD: HTTPSConnectionPool(host='api-fxpractice.oanda.com'; port=443): Read timed out. (read timeout=20)

## OANDA 401 errors, last 24h
- count: 4814; request IDs for OANDA support: 97613054201970695, 115627452991988279, 115627453273104683, 61584258023312808, 61584258342139418, 115627454137443578, 97613055897076602, 97613056161411576, 115627455039543325, 115627455559824005

## Latest closed trades
- Bitcoin 15m: long -2.69%
- Bitcoin 15m: long +3.11%
- Bitcoin 15m: long -2.57%
- Bitcoin 15m: long -0.44%
- Bitcoin 15m: long -2.52%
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
- 2026-12-22 08:14 UTC AlpacaCrypto: balance 925.11, equity 969.26, free 925.11

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-18 21:30,EUR/GBP,cover,5827,0.83526,0.8353,0.0048,10000.0,10000.0,,filled,WEEKEND FLATTEN (0.0%)
- 2026-12-19 01:30,Bitcoin 15m,sell,721034bc-385d-4251-a09a-b50d8f447abb,46750.346,46637.78,-0.2408,0.000974635,0.000974635,,filled,TAKE PROFIT (3.6%)
- 2026-12-19 03:30,Bitcoin 15m,buy,5d166fe6-b480-4f8a-aebb-df38297a115d,46846.5105,46881.35,0.0744,0.000941483,,45,filled,conf 4
- 2026-12-20 22:33,Bitcoin 15m,sell,2c256f57-52dc-451b-960f-ba5291453880,45874.952,45945.5125,0.1538,0.000939129,0.000939129,,filled,STOP LOSS (-2.1%)
- 2026-12-22 03:12,Bitcoin 15m,buy,b2130d4b-e0d1-4f57-96a1-c4882b940b45,45665.29,45708.4,0.0944,0.000965404,,45,filled,conf 4
- 2026-12-22 03:13,Bitcoin 15m,sell,ac81e353-9d63-41dc-9995-bf62c63c8f8c,45691.3905,45676.31,-0.033,0.00096299,0.00096299,,filled,TIME STOP (72h; -0.0%)
- 2026-12-22 05:15,Bitcoin 15m,buy,c579a3c6-9b79-4900-91f2-d8e38b09c024,45598.133,45603.9,0.0126,0.000967815,,45,filled,conf 4
- 2026-12-22 06:02,Bitcoin 15m,sell,f9eea6c9-b369-4f28-bb9f-bfd5b70b3315,44678.655,44648.9,-0.0666,0.000965395,0.000965395,,filled,STOP LOSS (-2.0%)

## Recent Gemini decisions
- 2026-12-18 16:49,EUR/USD,short,short,1.06855,0.00014,1.068245,1.069088,1.070428,40.5,0.000804,3,4,a 0.23% fall (take profit) or a 0.15% rise (stop loss); set from recent volatility,Weak downtrend mome
- 2026-12-18 20:58,EUR/GBP,short,short,0.83558,0.00011,0.835723,0.835927,0.836527,37.3,0.00029,3,4,a 0.10% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Downtrend intact wit
- 2026-12-19 03:30,Bitcoin 15m,buy,long,46846.51,18.765,46738.509,46426.943,45911.036,65.1,272.256,3,4,+3.00% (take profit) or -2.00% (stop loss),Bullish EMA alignment and RSI support uptrend; but conso
- 2026-12-22 03:12,Bitcoin 15m,buy,long,45665.29,10.8,45268.01,45097.59,45049.512,71.4,187.922,2,4,+3.00% (take profit) or -2.00% (stop loss),Strong uptrend across EMAs; though RSI is slightly overbough
- 2026-12-22 05:15,Bitcoin 15m,buy,long,45598.13,12.066,45585.759,45399.547,45213.139,61.3,179.377,3,4,+3.00% (take profit) or -2.00% (stop loss),Bullish EMA alignment and healthy RSI support mild upwar

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-22 08:54 price 45490.54 no_trade paused after 3 losses in a row
- Bitcoin 15m 12-22 08:56 price 45496.72 no_trade paused after 3 losses in a row
- Bitcoin 15m 12-22 08:58 price 45535.89 no_trade paused after 3 losses in a row
- USD/JPY 12-22 08:54 price  error OANDA position 401 [req 97613056052319770]: {"errorMessage":"Insufficient authorization to
- USD/JPY 12-22 08:55 price  error OANDA position 401 [req 97613056417356549]: {"errorMessage":"Insufficient authorization to
- USD/JPY 12-22 08:57 price  error OANDA position 401 [req 97613056941827506]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-22 08:54 price  error OANDA position 401 [req 115627454594787917]: {"errorMessage":"Insufficient authorization t
- GBP/USD 12-22 08:55 price  error OANDA position 401 [req 61584259432855446]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-22 08:57 price  error OANDA position 401 [req 115627455488495421]: {"errorMessage":"Insufficient authorization t
- EUR/USD 12-22 08:54 price  error OANDA position 401 [req 115627454632549820]: {"errorMessage":"Insufficient authorization t
- EUR/USD 12-22 08:55 price  error OANDA position 401 [req 97613056492879889]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-22 08:57 price  error OANDA position 401 [req 97613057013155757]: {"errorMessage":"Insufficient authorization to
- EUR/GBP 12-22 08:54 price  error OANDA position 401 [req 97613056161411576]: {"errorMessage":"Insufficient authorization to
- EUR/GBP 12-22 08:55 price  error OANDA position 401 [req 115627455039543325]: {"errorMessage":"Insufficient authorization t
- EUR/GBP 12-22 08:58 price  error OANDA position 401 [req 115627455559824005]: {"errorMessage":"Insufficient authorization t
