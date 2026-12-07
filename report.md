# Bot report (generated 2026-12-07 18:31 UTC)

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
| Bitcoin 15m | 12-07 18:31 | 1440 | 2 | 0 | 10 | 30 | -9.47 | yes |
| USD/JPY | 12-07 18:31 | 1172 | 3 | 2 | 67 | 30 | -1.37 |  |
| GBP/USD | 12-07 18:31 | 1172 | 4 | 2 | 63 | 33 | -0.08 |  |
| EUR/USD | 12-07 18:31 | 1172 | 4 | 0 | 61 | 39 | +0.10 | yes |
| EUR/GBP | 12-07 18:31 | 1172 | 2 | 1 | 58 | 28 | -0.71 | yes |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x2 USD/JPY: OANDA candles 504: temporary gateway error (HTML page)
- x2 GBP/USD: OANDA candles 504: temporary gateway error (HTML page)
- x1 EUR/GBP: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long +2.51%
- Bitcoin 15m: long -2.59%
- USD/JPY: long -0.12%
- USD/JPY: short -0.03%
- USD/JPY: long -0.04%
- USD/JPY: long -0.08%
- USD/JPY: short +0.16%
- USD/JPY totals: long 34 trades -0.91%, short 33 trades -0.46%
- GBP/USD: long -0.02%
- GBP/USD: short -0.02%
- GBP/USD: long -0.07%
- GBP/USD: long -0.13%
- GBP/USD: short -0.05%
- GBP/USD totals: long 30 trades -0.62%, short 33 trades +0.54%
- EUR/USD: short -0.25%
- EUR/USD: long -0.11%
- EUR/USD: short -0.07%
- EUR/USD: short -0.03%
- EUR/USD: long +0.16%
- EUR/USD totals: long 32 trades -0.43%, short 29 trades +0.53%
- EUR/GBP: short -0.00%
- EUR/GBP: long +0.08%
- EUR/GBP: long +0.09%
- EUR/GBP: short -0.08%
- EUR/GBP: short -0.01%
- EUR/GBP totals: long 34 trades -0.54%, short 24 trades -0.17%

## Account (latest hourly snapshot)
- 2026-12-07 17:41 UTC AlpacaCrypto: balance 930.98, equity 976.69, free 930.98
- 2026-12-07 17:59 UTC Oanda: balance 728.0124, equity 729.8822, free 24.4702

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-07 12:28,Bitcoin 15m,sell,3c486563-ca44-4335-86aa-13c7e5ae5ad9,47198.9705,47115.3,-0.1773,0.000913254,0.000913254,,filled,STOP LOSS (-2.1%)
- 2026-12-07 12:29,GBP/USD,buy,4006,1.29982,1.29954,-0.0215,2500.0,,2500,filled,conf 3
- 2026-12-07 13:00,GBP/USD,sell,broker,,1.29816,,,,,filled,closed by broker stop/TP; P/L -3.4500
- 2026-12-07 14:44,EUR/USD,buy,4014,1.08633,1.08635,0.0018,5000.0,,5000,filled,conf 4
- 2026-12-07 14:54,USD/JPY,cover,broker,,160.247,,,,,filled,closed by broker stop/TP; P/L 8.2170
- 2026-12-07 16:00,GBP/USD,short,4022,1.29947,1.29934,-0.01,5000.0,,5000,filled,conf 3
- 2026-12-07 18:30,GBP/USD,cover,4028,1.30018,1.30028,0.0077,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-07 18:31,Bitcoin 15m,buy,223b8c18-abba-4e86-8673-0971e51f115c,48079.405,48071.16,-0.0171,0.000917476,,45,filled,conf 4

## Recent Gemini decisions
- 2026-12-07 11:44,EUR/GBP,buy,long,0.83621,0.00011,0.835428,0.834707,0.834154,85.9,0.000316,2,2,+0.11% (take profit) or -0.08% (stop loss); set from recent volatility,RSI at 85.9 indicates an overbough
- 2026-12-07 12:29,GBP/USD,buy,long,1.29982,0.00015,1.300115,1.299999,1.299465,49.3,0.000716,3,3,+0.17% (take profit) or -0.11% (stop loss); set from recent volatility,Price below fast EMAs and RSI neut
- 2026-12-07 14:44,EUR/USD,buy,long,1.08633,0.00014,1.086668,1.086246,1.085095,54.6,0.000645,3,4,+0.18% (take profit) or -0.12% (stop loss); set from recent volatility,Bullish trend alignment offset by 
- 2026-12-07 16:00,GBP/USD,short,short,1.29947,0.00014,1.299344,1.299386,1.299401,50.6,0.000825,2,3,a 0.19% fall (take profit) or a 0.13% rise (stop loss); set from recent volatility,Price sits above EM
- 2026-12-07 18:31,Bitcoin 15m,buy,long,48079.4,11.19,47680.91,47477.038,47376.533,61.4,405.786,3,4,+3.00% (take profit) or -2.00% (stop loss),Strong EMA alignment and RSI support upward trend despite m

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-07 18:29 price 48151.41 no_trade max 3 open positions reached
- Bitcoin 15m 12-07 18:30 price 48117.56 no_trade max 3 open positions reached
- Bitcoin 15m 12-07 18:31 price 48079.4 buy conf 4: Strong EMA alignment and RSI support upward trend despite minor pullbacks.
- USD/JPY 12-07 18:29 price 160.33 no_trade max 3 open positions reached
- USD/JPY 12-07 18:30 price 160.295 no_trade max 3 open positions reached
- USD/JPY 12-07 18:31 price 160.295 no_trade max 3 open positions reached
- GBP/USD 12-07 18:29 price 1.29973 holding SHORT -0.0%
- GBP/USD 12-07 18:30 price 1.30018 cover SIGNAL EXIT; score 0/3 (-0.1%)
- GBP/USD 12-07 18:31 price 1.30018 no_trade re-entry cooldown
- EUR/USD 12-07 18:29 price 1.08694 holding 0.1%
- EUR/USD 12-07 18:30 price 1.08741 holding 0.1%
- EUR/USD 12-07 18:31 price 1.08741 holding 0.1%
- EUR/GBP 12-07 18:29 price 0.83628 holding -0.0%
- EUR/GBP 12-07 18:30 price 0.83634 holding 0.0%
- EUR/GBP 12-07 18:31 price 0.83634 holding 0.0%
