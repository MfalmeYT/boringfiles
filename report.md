# Bot report (generated 2026-11-30 08:03 UTC)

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
| Bitcoin 15m | 11-30 08:03 | 1440 | 1 | 0 | 6 | 33 | -4.29 | yes |
| USD/JPY | 11-30 08:03 | 544 | 2 | 0 | 50 | 32 | -0.81 |  |
| GBP/USD | 11-30 08:03 | 544 | 2 | 0 | 44 | 32 | -0.05 |  |
| EUR/USD | 11-30 08:03 | 544 | 2 | 0 | 45 | 42 | +0.48 | yes |
| EUR/GBP | 11-30 08:03 | 544 | 2 | 0 | 44 | 27 | -0.68 | yes |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- none

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long +3.03%
- Bitcoin 15m: long -2.51%
- Bitcoin 15m: long -2.45%
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- USD/JPY: long +0.11%
- USD/JPY: long -0.06%
- USD/JPY: long +0.01%
- USD/JPY: short -0.04%
- USD/JPY: short -0.09%
- USD/JPY totals: long 24 trades -0.49%, short 26 trades -0.33%
- GBP/USD: long -0.02%
- GBP/USD: long -0.05%
- GBP/USD: short +0.12%
- GBP/USD: long -0.06%
- GBP/USD: short +0.14%
- GBP/USD totals: long 22 trades -0.38%, short 22 trades +0.33%
- EUR/USD: short -0.07%
- EUR/USD: long +0.13%
- EUR/USD: short +0.20%
- EUR/USD: short +0.05%
- EUR/USD: short +0.08%
- EUR/USD totals: long 26 trades -0.38%, short 19 trades +0.86%
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.04%
- EUR/GBP: short +0.07%
- EUR/GBP: short +0.01%
- EUR/GBP: short +0.10%
- EUR/GBP totals: long 25 trades -0.48%, short 19 trades -0.20%

## Account (latest hourly snapshot)
- 2026-11-30 07:37 UTC AlpacaCrypto: balance 889.37, equity 977.9, free 889.37
- 2026-11-30 08:00 UTC Oanda: balance 681.2095, equity 686.5845, free 304.9027

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-11-30 01:01,EUR/USD,cover,broker,,1.09246,,,,,filled,closed by broker stop/TP; P/L 5.0500
- 2026-11-30 02:04,EUR/GBP,cover,broker,,0.83409,,,,,filled,closed by broker stop/TP; P/L 10.2269
- 2026-11-30 02:17,USD/JPY,short,2805,159.428,159.428,0.0,10000.0,,10000,filled,conf 5
- 2026-11-30 02:35,GBP/USD,short,2813,1.30864,1.30851,-0.0099,2500.0,,2500,filled,conf 4
- 2026-11-30 05:43,USD/JPY,cover,broker,,159.574,,,,,filled,closed by broker stop/TP; P/L -9.2412
- 2026-11-30 05:43,EUR/USD,short,2819,1.09196,1.09181,-0.0137,10000.0,,10000,filled,conf 4
- 2026-11-30 08:03,GBP/USD,cover,broker,,1.30678,,,,,filled,closed by broker stop/TP; P/L 4.3250
- 2026-11-30 08:03,EUR/GBP,buy,2827,0.8349,0.83505,0.018,5000.0,,5000,filled,conf 4

## Recent Gemini decisions
- 2026-11-29 23:35,EUR/GBP,short,short,0.83493,0.00012,0.834849,0.834895,0.835085,50.3,0.000265,3,4,a 0.10% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Favorable alignment
- 2026-11-30 02:17,USD/JPY,short,short,159.428,0.014,159.4904,159.5174,159.513,39.6,0.0731,3,5,a 0.14% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Strong downtrend; full i
- 2026-11-30 02:35,GBP/USD,short,short,1.30864,0.00019,1.308287,1.308826,1.309645,45.2,0.000575,3,4,a 0.13% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Favorable EMA align
- 2026-11-30 05:43,EUR/USD,short,short,1.09196,0.00015,1.091995,1.092078,1.092814,46.2,0.000437,3,4,a 0.12% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Downtrend alignment
- 2026-11-30 08:03,EUR/GBP,buy,long,0.8349,0.00013,0.834702,0.834616,0.834696,62.9,0.00023,3,4,+0.08% (take profit) or -0.06% (stop loss); set from recent volatility,Bullish EMA alignment and strong RSI

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 11-30 08:01 price 59625.22 holding -0.2%
- Bitcoin 15m 11-30 08:02 price 59690.66 holding -0.1%
- Bitcoin 15m 11-30 08:03 price 59765.79 holding 0.1%
- USD/JPY 11-30 08:01 price 159.628 no_trade re-entry cooldown
- USD/JPY 11-30 08:02 price 159.628 no_trade re-entry cooldown
- USD/JPY 11-30 08:03 price 159.628 no_trade re-entry cooldown
- GBP/USD 11-30 08:01 price 1.30741 holding SHORT 0.1%
- GBP/USD 11-30 08:02 price 1.30741 holding SHORT 0.1%
- GBP/USD 11-30 08:03 price 1.30678 cover closed by broker stop/TP; P/L 4.3250
- EUR/USD 11-30 08:01 price 1.09152 holding SHORT 0.0%
- EUR/USD 11-30 08:02 price 1.09152 holding SHORT 0.0%
- EUR/USD 11-30 08:03 price 1.09152 holding SHORT 0.0%
- EUR/GBP 11-30 08:01 price 0.8349 no_trade max 3 open positions reached
- EUR/GBP 11-30 08:02 price 0.8349 no_trade max 3 open positions reached
- EUR/GBP 11-30 08:03 price 0.8349 buy conf 4: Bullish EMA alignment and strong RSI; but momentum is currently slowing. | 5000 un
