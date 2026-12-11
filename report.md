# Bot report (generated 2026-12-11 07:16 UTC)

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
| Bitcoin 15m | 12-11 07:16 | 1435 | 1 | 0 | 16 | 25 | -19.52 |  |
| USD/JPY | 12-11 07:16 | 1374 | 5 | 1 | 79 | 32 | -1.29 | yes |
| GBP/USD | 12-11 07:16 | 1374 | 3 | 0 | 75 | 35 | -0.13 |  |
| EUR/USD | 12-11 07:16 | 1374 | 3 | 0 | 74 | 35 | -0.50 |  |
| EUR/GBP | 12-11 07:16 | 1374 | 5 | 0 | 70 | 24 | -1.25 | yes |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1 USD/JPY: OANDA candles 522: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long -2.41%
- Bitcoin 15m: long +2.67%
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long -2.70%
- USD/JPY: short -0.05%
- USD/JPY: long -0.09%
- USD/JPY: long -0.13%
- USD/JPY: long -0.11%
- USD/JPY: short -0.04%
- USD/JPY totals: long 44 trades -0.74%, short 35 trades -0.55%
- GBP/USD: long -0.20%
- GBP/USD: short +0.17%
- GBP/USD: long -0.11%
- GBP/USD: short +0.32%
- GBP/USD: short -0.11%
- GBP/USD totals: long 36 trades -1.00%, short 39 trades +0.86%
- EUR/USD: short -0.17%
- EUR/USD: long -0.05%
- EUR/USD: short +0.17%
- EUR/USD: short -0.14%
- EUR/USD: short +0.05%
- EUR/USD totals: long 38 trades -0.79%, short 36 trades +0.29%
- EUR/GBP: long -0.04%
- EUR/GBP: short -0.07%
- EUR/GBP: short -0.06%
- EUR/GBP: long -0.09%
- EUR/GBP: short -0.00%
- EUR/GBP totals: long 39 trades -0.90%, short 31 trades -0.35%

## Account (latest hourly snapshot)
- 2026-12-11 06:35 UTC Oanda: balance 611.8910, equity 609.7610, free 125.3170
- 2026-12-11 07:14 UTC AlpacaCrypto: balance 926.55, equity 971.63, free 926.55

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-10 23:00,EUR/GBP,short,4491,0.834,0.83352,-0.0576,5000.0,,5000,filled,conf 3
- 2026-12-11 00:30,EUR/GBP,cover,4497,0.83403,0.83415,0.0144,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-11 02:00,USD/JPY,short,4501,161.583,161.578,-0.0031,5000.0,,5000,filled,conf 3
- 2026-12-11 04:15,USD/JPY,cover,4507,161.648,161.661,0.008,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-11 04:16,EUR/GBP,buy,4513,0.83469,0.83474,0.006,2500.0,,2500,filled,conf 4
- 2026-12-11 07:14,GBP/USD,cover,broker,,1.29225,,,,,filled,closed by broker stop/TP; P/L -7.7000
- 2026-12-11 07:15,USD/JPY,short,4521,161.332,161.35,0.0112,5000.0,,5000,filled,conf 2
- 2026-12-11 07:15,EUR/USD,cover,4527,1.07887,1.07888,0.0009,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (0.0%)

## Recent Gemini decisions
- 2026-12-10 23:00,GBP/USD,short,short,1.2908,0.00024,1.291116,1.292067,1.295022,34.1,0.000771,3,4,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Favorable trend alig
- 2026-12-10 23:00,EUR/GBP,short,short,0.834,0.00019,0.83359,0.833702,0.833907,54.7,0.000374,2,3,a 0.13% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Price rose above all E
- 2026-12-11 02:00,USD/JPY,short,short,161.583,0.012,161.5725,161.5745,161.5085,51.6,0.0933,2,3,a 0.17% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Price above EMA50 inval
- 2026-12-11 04:16,EUR/GBP,buy,long,0.83469,0.00011,0.834568,0.834344,0.834149,64.2,0.000231,3,4,+0.08% (take profit) or -0.06% (stop loss); set from recent volatility,Full indicator alignment but tight
- 2026-12-11 07:15,USD/JPY,short,short,161.332,0.014,161.4853,161.5383,161.5343,28.6,0.0775,2,2,a 0.14% fall (take profit) or a 0.10% rise (stop loss); set from recent volatility,RSI at 28.6 indicates o

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-11 07:14 price 46836.14 no_trade score below 2
- Bitcoin 15m 12-11 07:15 price 46792.87 no_trade score below 2
- Bitcoin 15m 12-11 07:16 price 46775.9 no_trade score below 2
- USD/JPY 12-11 07:14 price 161.448 no_trade re-entry cooldown
- USD/JPY 12-11 07:15 price 161.332 short conf 2: RSI at 28.6 indicates oversold conditions and potential bounce. | 5000 units (redu
- USD/JPY 12-11 07:16 price 161.332 holding SHORT 0.0%
- GBP/USD 12-11 07:14 price 1.29225 cover closed by broker stop/TP; P/L -7.7000
- GBP/USD 12-11 07:15 price 1.29222 no_trade re-entry cooldown
- GBP/USD 12-11 07:16 price 1.29222 no_trade re-entry cooldown
- EUR/USD 12-11 07:14 price 1.07776 holding SHORT 0.1%
- EUR/USD 12-11 07:15 price 1.07887 cover SIGNAL EXIT; score 0/3 (0.0%)
- EUR/USD 12-11 07:16 price 1.07887 no_trade re-entry cooldown
- EUR/GBP 12-11 07:14 price 0.83463 holding -0.0%
- EUR/GBP 12-11 07:15 price 0.8349 holding 0.0%
- EUR/GBP 12-11 07:16 price 0.8349 holding 0.0%
