# Bot report (generated 2026-12-12 19:48 UTC)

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
| Bitcoin 15m | 12-12 19:48 | 1379 | 1 | 25 | 16 | 25 | -19.52 | yes |
| USD/JPY | 12-11 22:33 | 130 | 0 | 1 | 81 | 32 | -1.20 |  |
| GBP/USD | 12-11 22:34 | 130 | 0 | 1 | 77 | 34 | -0.29 |  |
| EUR/USD | 12-11 22:34 | 130 | 0 | 1 | 76 | 36 | -0.51 |  |
| EUR/GBP | 12-11 22:34 | 130 | 0 | 1 | 72 | 26 | -1.14 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x17 Bitcoin 15m: HTTPSConnectionPool(host='paper-api.alpaca.markets'; port=443): Max retries exceeded with url: /v2/p
- x8 Bitcoin 15m: Alpaca position 503: {"message": "service temporary unavailable."} 
- x1 USD/JPY: OANDA position 504: temporary gateway error (HTML page)
- x1 GBP/USD: OANDA position 504: temporary gateway error (HTML page)
- x1 EUR/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1 EUR/GBP: OANDA position 503 [req #]: {"errorMessage":"Unable to service request; please try again later."}

## OANDA 401 errors, last 24h
- count: 1; request IDs for OANDA support: 115623674773504450

## Latest closed trades
- Bitcoin 15m: long -2.41%
- Bitcoin 15m: long +2.67%
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long -2.70%
- USD/JPY: long -0.13%
- USD/JPY: long -0.11%
- USD/JPY: short -0.04%
- USD/JPY: short +0.13%
- USD/JPY: short -0.04%
- USD/JPY totals: long 44 trades -0.74%, short 37 trades -0.45%
- GBP/USD: long -0.11%
- GBP/USD: short +0.32%
- GBP/USD: short -0.11%
- GBP/USD: long -0.14%
- GBP/USD: short -0.02%
- GBP/USD totals: long 37 trades -1.13%, short 40 trades +0.84%
- EUR/USD: short +0.17%
- EUR/USD: short -0.14%
- EUR/USD: short +0.05%
- EUR/USD: long -0.14%
- EUR/USD: short +0.13%
- EUR/USD totals: long 39 trades -0.93%, short 37 trades +0.42%
- EUR/GBP: short -0.06%
- EUR/GBP: long -0.09%
- EUR/GBP: short -0.00%
- EUR/GBP: long +0.09%
- EUR/GBP: short +0.02%
- EUR/GBP totals: long 40 trades -0.81%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-12 18:53 UTC AlpacaCrypto: balance 882.42, equity 972.19, free 882.42
- 2026-12-12 18:58 UTC Oanda: balance 585.6077, equity 585.6077, free 585.6077

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-11 13:52,EUR/GBP,short,4667,0.83505,0.83498,-0.0084,5000.0,,5000,filled,conf 4
- 2026-12-11 14:56,EUR/USD,short,4675,1.07996,1.07858,-0.1278,2500.0,,2500,filled,conf 4
- 2026-12-11 16:00,USD/JPY,cover,4681,161.288,161.291,0.0019,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-11 16:38,GBP/USD,short,4687,1.29161,1.29205,0.0341,2500.0,,2500,filled,conf 4
- 2026-12-11 21:30,GBP/USD,cover,4693,1.29188,1.29204,0.0124,2500.0,2500.0,,filled,WEEKEND FLATTEN (0.0%)
- 2026-12-11 21:30,EUR/USD,cover,4697,1.07855,1.07868,0.0121,2500.0,2500.0,,filled,WEEKEND FLATTEN (0.0%)
- 2026-12-11 21:30,EUR/GBP,cover,4701,0.83488,0.83492,0.0048,5000.0,5000.0,,filled,WEEKEND FLATTEN (0.0%)
- 2026-12-12 00:06,Bitcoin 15m,buy,7c79e624-53b5-4295-afb7-1c9b4656581b,47277.703,47265.416,-0.026,0.000933563,,45,filled,conf 4

## Recent Gemini decisions
- 2026-12-11 12:04,USD/JPY,short,short,161.23,0.015,161.2146,161.2484,161.351,45.0,0.0964,3,4,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Favorable indicator align
- 2026-12-11 13:52,EUR/GBP,short,short,0.83505,0.0001,0.835204,0.835287,0.835037,46.0,0.000373,2,4,a 0.13% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Fresh EMA crossover 
- 2026-12-11 14:56,EUR/USD,short,short,1.07996,0.00016,1.080976,1.081398,1.080701,36.3,0.000794,3,4,a 0.22% fall (take profit) or a 0.15% rise (stop loss); set from recent volatility,Strong downtrend in
- 2026-12-11 16:38,GBP/USD,short,short,1.29161,0.00014,1.292798,1.293662,1.293753,32.3,0.000896,3,4,a 0.21% fall (take profit) or a 0.14% rise (stop loss); set from recent volatility,Strong downtrend in
- 2026-12-12 00:06,Bitcoin 15m,buy,long,47277.7,8.9,46908.17,46787.942,46719.454,70.4,189.02,2,4,+3.00% (take profit) or -2.00% (stop loss),Strong uptrend across EMAs; but RSI is overbought at 70.4

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-12 19:43 price  error HTTPSConnectionPool(host='paper-api.alpaca.markets'; port=443): Max retries exceeded with 
- Bitcoin 15m 12-12 19:44 price  error HTTPSConnectionPool(host='paper-api.alpaca.markets'; port=443): Max retries exceeded with 
- Bitcoin 15m 12-12 19:48 price  error HTTPSConnectionPool(host='paper-api.alpaca.markets'; port=443): Max retries exceeded with 
- USD/JPY 12-11 21:57 price 161.384 no_trade no new entries before weekend
- USD/JPY 12-11 21:58 price 161.384 no_trade no new entries before weekend
- USD/JPY 12-11 22:33 price  error OANDA position 504: temporary gateway error (HTML page)
- GBP/USD 12-11 21:57 price 1.29176 no_trade no new entries before weekend
- GBP/USD 12-11 21:58 price 1.29176 no_trade no new entries before weekend
- GBP/USD 12-11 22:34 price  error OANDA position 504: temporary gateway error (HTML page)
- EUR/USD 12-11 21:57 price 1.07844 no_trade no new entries before weekend
- EUR/USD 12-11 21:58 price 1.07844 no_trade no new entries before weekend
- EUR/USD 12-11 22:34 price  error OANDA position 401 [req 115623674773504450]: {"errorMessage":"Insufficient authorization t
- EUR/GBP 12-11 21:57 price 0.83487 no_trade no new entries before weekend
- EUR/GBP 12-11 21:58 price 0.83487 no_trade no new entries before weekend
- EUR/GBP 12-11 22:34 price  error OANDA position 503 [req 61580479300155696]: {"errorMessage":"Unable to service request; pl
