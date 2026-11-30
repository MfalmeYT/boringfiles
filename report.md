# Bot report (generated 2026-11-30 13:18 UTC)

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
| Bitcoin 15m | 11-30 13:18 | 1440 | 1 | 0 | 6 | 33 | -4.29 | yes |
| USD/JPY | 11-30 13:18 | 859 | 3 | 0 | 51 | 31 | -0.89 |  |
| GBP/USD | 11-30 13:18 | 859 | 3 | 0 | 44 | 32 | -0.05 | yes |
| EUR/USD | 11-30 13:18 | 859 | 3 | 1 | 46 | 41 | +0.43 | yes |
| EUR/GBP | 11-30 13:18 | 859 | 2 | 0 | 45 | 27 | -0.72 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1 EUR/USD: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long +3.03%
- Bitcoin 15m: long -2.51%
- Bitcoin 15m: long -2.45%
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- USD/JPY: long -0.06%
- USD/JPY: long +0.01%
- USD/JPY: short -0.04%
- USD/JPY: short -0.09%
- USD/JPY: long -0.08%
- USD/JPY totals: long 25 trades -0.56%, short 26 trades -0.33%
- GBP/USD: long -0.02%
- GBP/USD: long -0.05%
- GBP/USD: short +0.12%
- GBP/USD: long -0.06%
- GBP/USD: short +0.14%
- GBP/USD totals: long 22 trades -0.38%, short 22 trades +0.33%
- EUR/USD: long +0.13%
- EUR/USD: short +0.20%
- EUR/USD: short +0.05%
- EUR/USD: short +0.08%
- EUR/USD: short -0.04%
- EUR/USD totals: long 26 trades -0.38%, short 20 trades +0.81%
- EUR/GBP: short -0.04%
- EUR/GBP: short +0.07%
- EUR/GBP: short +0.01%
- EUR/GBP: short +0.10%
- EUR/GBP: long -0.04%
- EUR/GBP totals: long 26 trades -0.52%, short 19 trades -0.20%

## Account (latest hourly snapshot)
- 2026-11-30 12:32 UTC AlpacaCrypto: balance 889.37, equity 978.1, free 889.37
- 2026-11-30 12:55 UTC Oanda: balance 675.1979, equity 672.4965, free 95.9815

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-11-30 08:03,GBP/USD,cover,broker,,1.30678,,,,,filled,closed by broker stop/TP; P/L 4.3250
- 2026-11-30 08:03,EUR/GBP,buy,2827,0.8349,0.83505,0.018,5000.0,,5000,filled,conf 4
- 2026-11-30 08:44,USD/JPY,buy,2835,159.68,159.706,0.0163,5000.0,,5000,filled,conf 4
- 2026-11-30 08:44,EUR/GBP,sell,broker,,0.83456,,,,,filled,closed by broker stop/TP; P/L -3.2366
- 2026-11-30 09:15,EUR/USD,cover,2841,1.09244,1.09252,0.0073,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-11-30 11:03,GBP/USD,short,2845,1.30626,1.30631,0.0038,5000.0,,5000,filled,conf 4
- 2026-11-30 13:18,USD/JPY,sell,broker,,159.558,,,,,filled,closed by broker stop/TP; P/L -4.6840
- 2026-11-30 13:18,EUR/USD,short,2851,1.08958,1.08992,0.0312,10000.0,,10000,filled,conf 4

## Recent Gemini decisions
- 2026-11-30 05:43,EUR/USD,short,short,1.09196,0.00015,1.091995,1.092078,1.092814,46.2,0.000437,3,4,a 0.12% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Downtrend alignment
- 2026-11-30 08:03,EUR/GBP,buy,long,0.8349,0.00013,0.834702,0.834616,0.834696,62.9,0.00023,3,4,+0.08% (take profit) or -0.06% (stop loss); set from recent volatility,Bullish EMA alignment and strong RSI
- 2026-11-30 08:44,USD/JPY,buy,long,159.68,0.015,159.6482,159.6045,159.5594,59.0,0.0737,3,4,+0.14% (take profit) or -0.09% (stop loss); set from recent volatility,Full bullish EMA alignment and healthy 
- 2026-11-30 11:03,GBP/USD,short,short,1.30626,0.00018,1.30697,1.307497,1.308234,36.7,0.000758,3,4,a 0.17% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Strong downtrend int
- 2026-11-30 13:18,EUR/USD,short,short,1.08958,0.00017,1.090281,1.090699,1.09144,32.9,0.000616,3,4,a 0.17% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,Strong downtrend int

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 11-30 13:16 price 59559.6 holding -0.3%
- Bitcoin 15m 11-30 13:17 price 59536.95 holding -0.3%
- Bitcoin 15m 11-30 13:18 price 59556.43 holding -0.3%
- USD/JPY 11-30 13:16 price 159.626 holding -0.1%
- USD/JPY 11-30 13:17 price 159.626 holding -0.1%
- USD/JPY 11-30 13:18 price 159.558 sell closed by broker stop/TP; P/L -4.6840
- GBP/USD 11-30 13:16 price 1.30478 holding SHORT 0.1%
- GBP/USD 11-30 13:17 price 1.30478 holding SHORT 0.1%
- GBP/USD 11-30 13:18 price 1.30478 holding SHORT 0.1%
- EUR/USD 11-30 13:16 price  error OANDA candles 504: temporary gateway error (HTML page)
- EUR/USD 11-30 13:17 price 1.08958 no_trade max 3 open positions reached
- EUR/USD 11-30 13:18 price 1.08958 short conf 4: Strong downtrend intact; but low RSI increases risk of brief bounce
- EUR/GBP 11-30 13:16 price 0.83508 no_trade max 3 open positions reached
- EUR/GBP 11-30 13:17 price 0.83508 no_trade max 3 open positions reached
- EUR/GBP 11-30 13:18 price 0.83508 no_trade max 3 open positions reached
