# Bot report (generated 2026-12-16 07:00 UTC)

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
| Bitcoin 15m | 12-16 07:00 | 1436 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-16 07:00 | 1377 | 4 | 0 | 90 | 30 | -1.55 | yes |
| GBP/USD | 12-16 07:00 | 1377 | 4 | 0 | 86 | 36 | +0.33 |  |
| EUR/USD | 12-16 07:00 | 1377 | 5 | 0 | 84 | 37 | -0.15 | yes |
| EUR/GBP | 12-16 07:00 | 1377 | 5 | 0 | 81 | 26 | -1.33 |  |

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
- USD/JPY: short -0.05%
- USD/JPY: short -0.04%
- USD/JPY: short -0.03%
- USD/JPY: long -0.08%
- USD/JPY: short -0.09%
- USD/JPY totals: long 48 trades -0.78%, short 42 trades -0.77%
- GBP/USD: short +0.25%
- GBP/USD: short +0.16%
- GBP/USD: short -0.09%
- GBP/USD: long -0.08%
- GBP/USD: short +0.14%
- GBP/USD totals: long 39 trades -1.28%, short 47 trades +1.61%
- EUR/USD: short +0.21%
- EUR/USD: long -0.06%
- EUR/USD: short -0.09%
- EUR/USD: long +0.19%
- EUR/USD: short +0.13%
- EUR/USD totals: long 41 trades -0.81%, short 43 trades +0.65%
- EUR/GBP: long -0.06%
- EUR/GBP: long +0.13%
- EUR/GBP: long -0.11%
- EUR/GBP: long -0.05%
- EUR/GBP: long +0.07%
- EUR/GBP totals: long 49 trades -1.00%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-16 06:05 UTC AlpacaCrypto: balance 926.62, equity 971.87, free 926.62
- 2026-12-16 06:41 UTC Oanda: balance 609.0520, equity 616.0777, free 13.8933

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-16 02:37,EUR/GBP,sell,broker,,0.83777,,,,,filled,closed by broker stop/TP; P/L -3.1739
- 2026-12-16 02:45,USD/JPY,cover,5421,161.886,161.889,0.0019,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-16 03:00,GBP/USD,short,5425,1.28256,1.28239,-0.0133,5000.0,,5000,filled,conf 4
- 2026-12-16 05:11,EUR/USD,short,5429,1.07422,1.07409,-0.0121,10000.0,,10000,filled,conf 4
- 2026-12-16 05:37,EUR/GBP,buy,5439,0.83804,0.838,-0.0048,1250.0,,1250,filled,conf 4
- 2026-12-16 07:00,USD/JPY,buy,5449,162.038,162.014,-0.0148,5000.0,,5000,filled,conf 4
- 2026-12-16 07:00,GBP/USD,cover,broker,,1.28081,,,,,filled,closed by broker stop/TP; P/L 7.9000
- 2026-12-16 07:00,EUR/GBP,sell,broker,,0.83863,,,,,filled,closed by broker stop/TP; P/L 0.9980

## Recent Gemini decisions
- 2026-12-16 02:00,EUR/GBP,buy,long,0.83821,0.00012,0.838183,0.838098,0.837842,54.9,0.000245,3,4,+0.09% (take profit) or -0.06% (stop loss); set from recent volatility,Bullish alignment and score 3; but
- 2026-12-16 03:00,GBP/USD,short,short,1.28256,0.00017,1.282995,1.283573,1.283899,32.4,0.000507,3,4,a 0.12% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Downtrend intact bu
- 2026-12-16 05:11,EUR/USD,short,short,1.07422,0.00015,1.074351,1.074885,1.075295,33.4,0.000369,3,4,a 0.10% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Bearish trend align
- 2026-12-16 05:37,EUR/GBP,buy,long,0.83804,0.00011,0.837965,0.837958,0.837856,53.5,0.000196,3,4,+0.07% (take profit) or -0.05% (stop loss); set from recent volatility,Fresh bullish crossover with posit
- 2026-12-16 07:00,USD/JPY,buy,long,162.038,0.013,162.0093,161.9577,161.9015,66.8,0.0508,3,4,+0.09% (take profit) or -0.06% (stop loss); set from recent volatility,Strong uptrend alignment; but high RSI

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-16 06:58 price 44340.0 no_trade score below 2
- Bitcoin 15m 12-16 06:59 price 44373 no_trade score below 2
- Bitcoin 15m 12-16 07:00 price 44337.84 no_trade score below 2
- USD/JPY 12-16 06:58 price 162.044 no_trade max 3 open positions reached
- USD/JPY 12-16 06:59 price 162.044 no_trade max 3 open positions reached
- USD/JPY 12-16 07:00 price 162.038 buy conf 4: Strong uptrend alignment; but high RSI near resistance limits immediate upside | 5
- GBP/USD 12-16 06:58 price 1.28144 holding SHORT 0.1%
- GBP/USD 12-16 06:59 price 1.28144 holding SHORT 0.1%
- GBP/USD 12-16 07:00 price 1.28081 cover closed by broker stop/TP; P/L 7.9000
- EUR/USD 12-16 06:58 price 1.07371 holding SHORT 0.0%
- EUR/USD 12-16 06:59 price 1.07371 holding SHORT 0.0%
- EUR/USD 12-16 07:00 price 1.07382 holding SHORT 0.0%
- EUR/GBP 12-16 06:58 price 0.8379 holding -0.0%
- EUR/GBP 12-16 06:59 price 0.8379 holding -0.0%
- EUR/GBP 12-16 07:00 price 0.83863 sell closed by broker stop/TP; P/L 0.9980
