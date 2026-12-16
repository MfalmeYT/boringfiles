# Bot report (generated 2026-12-16 11:52 UTC)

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
| Bitcoin 15m | 12-16 11:52 | 1438 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-16 11:52 | 1379 | 4 | 0 | 91 | 31 | -1.47 | yes |
| GBP/USD | 12-16 11:52 | 1379 | 4 | 0 | 87 | 37 | +0.53 |  |
| EUR/USD | 12-16 11:52 | 1379 | 5 | 0 | 85 | 38 | -0.04 | yes |
| EUR/GBP | 12-16 11:52 | 1379 | 4 | 0 | 81 | 26 | -1.33 | yes |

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
- Bitcoin 15m: long +2.67%
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long -2.70%
- Bitcoin 15m: long +0.20%
- USD/JPY: short -0.04%
- USD/JPY: short -0.03%
- USD/JPY: long -0.08%
- USD/JPY: short -0.09%
- USD/JPY: long +0.08%
- USD/JPY totals: long 49 trades -0.70%, short 42 trades -0.77%
- GBP/USD: short +0.16%
- GBP/USD: short -0.09%
- GBP/USD: long -0.08%
- GBP/USD: short +0.14%
- GBP/USD: short +0.20%
- GBP/USD totals: long 39 trades -1.28%, short 48 trades +1.81%
- EUR/USD: long -0.06%
- EUR/USD: short -0.09%
- EUR/USD: long +0.19%
- EUR/USD: short +0.13%
- EUR/USD: short +0.12%
- EUR/USD totals: long 41 trades -0.81%, short 44 trades +0.77%
- EUR/GBP: long -0.06%
- EUR/GBP: long +0.13%
- EUR/GBP: long -0.11%
- EUR/GBP: long -0.05%
- EUR/GBP: long +0.07%
- EUR/GBP totals: long 49 trades -1.00%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-16 11:00 UTC AlpacaCrypto: balance 926.62, equity 971.08, free 926.62
- 2026-12-16 11:36 UTC Oanda: balance 633.7810, equity 641.5856, free 1.4621

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-16 07:00,EUR/GBP,sell,broker,,0.83863,,,,,filled,closed by broker stop/TP; P/L 0.9980
- 2026-12-16 08:08,USD/JPY,sell,broker,,162.169,,,,,filled,closed by broker stop/TP; P/L 4.7310
- 2026-12-16 08:16,EUR/USD,cover,broker,,1.07298,,,,,filled,closed by broker stop/TP; P/L 11.1000
- 2026-12-16 10:00,GBP/USD,short,5459,1.27824,1.27817,-0.0055,5000.0,,5000,filled,conf 4
- 2026-12-16 10:00,EUR/GBP,buy,5465,0.83878,0.83882,0.0048,5000.0,,5000,filled,conf 2
- 2026-12-16 11:16,EUR/USD,short,5481,1.07046,1.07032,-0.0131,2500.0,,2500,filled,conf 2
- 2026-12-16 11:52,USD/JPY,buy,5489,162.048,162.011,-0.0228,5000.0,,5000,filled,conf 2
- 2026-12-16 11:52,GBP/USD,cover,broker,,1.27563,,,,,filled,closed by broker stop/TP; P/L 12.7000

## Recent Gemini decisions
- 2026-12-16 07:00,USD/JPY,buy,long,162.038,0.013,162.0093,161.9577,161.9015,66.8,0.0508,3,4,+0.09% (take profit) or -0.06% (stop loss); set from recent volatility,Strong uptrend alignment; but high RSI
- 2026-12-16 10:00,GBP/USD,short,short,1.27824,0.00015,1.27813,1.279214,1.280966,33.7,0.000845,3,4,a 0.20% fall (take profit) or a 0.13% rise (stop loss); set from recent volatility,Favorable alignment;
- 2026-12-16 10:00,EUR/GBP,buy,long,0.83878,0.00011,0.839019,0.83888,0.838478,50.0,0.000497,3,2,+0.18% (take profit) or -0.12% (stop loss); set from recent volatility,Downtrend in recent closes with pri
- 2026-12-16 11:16,EUR/USD,short,short,1.07046,0.00014,1.071513,1.072383,1.073559,23.3,0.000589,2,2,a 0.17% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,RSI at 23.3 indicat
- 2026-12-16 11:52,USD/JPY,buy,long,162.048,0.014,162.0817,162.066,162.0015,49.5,0.0615,3,2,+0.11% (take profit) or -0.08% (stop loss); set from recent volatility,Price dropped below EMA9 and EMA21 with

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-16 11:50 price 43882.7 no_trade score below 2
- Bitcoin 15m 12-16 11:51 price 43897.26 no_trade score below 2
- Bitcoin 15m 12-16 11:52 price 43936.32 no_trade score below 2
- USD/JPY 12-16 11:50 price 162.048 no_trade max 3 open positions reached
- USD/JPY 12-16 11:51 price 162.048 no_trade max 3 open positions reached
- USD/JPY 12-16 11:52 price 162.048 buy conf 2: Price dropped below EMA9 and EMA21 with weak momentum. | 5000 units (reduced for m
- GBP/USD 12-16 11:50 price 1.27639 holding SHORT 0.1%
- GBP/USD 12-16 11:51 price 1.27639 holding SHORT 0.1%
- GBP/USD 12-16 11:52 price 1.27563 cover closed by broker stop/TP; P/L 12.7000
- EUR/USD 12-16 11:50 price 1.07044 holding SHORT -0.0%
- EUR/USD 12-16 11:51 price 1.07044 holding SHORT -0.0%
- EUR/USD 12-16 11:52 price 1.07044 holding SHORT -0.0%
- EUR/GBP 12-16 11:50 price 0.83864 holding -0.0%
- EUR/GBP 12-16 11:51 price 0.83864 holding -0.0%
- EUR/GBP 12-16 11:52 price 0.83864 holding -0.0%
