# Bot report (generated 2026-12-08 17:33 UTC)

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
| Bitcoin 15m | 12-08 17:33 | 1420 | 2 | 0 | 12 | 25 | -14.44 |  |
| USD/JPY | 12-08 17:33 | 1359 | 3 | 1 | 70 | 31 | -1.18 |  |
| GBP/USD | 12-08 17:33 | 1359 | 5 | 0 | 67 | 34 | -0.03 | yes |
| EUR/USD | 12-08 17:33 | 1359 | 3 | 0 | 65 | 37 | -0.10 |  |
| EUR/GBP | 12-08 17:33 | 1359 | 3 | 0 | 61 | 26 | -0.92 | yes |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1 USD/JPY: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long +2.51%
- Bitcoin 15m: long -2.59%
- Bitcoin 15m: long -2.55%
- Bitcoin 15m: long -2.41%
- USD/JPY: long -0.08%
- USD/JPY: short +0.16%
- USD/JPY: long -0.05%
- USD/JPY: long +0.14%
- USD/JPY: long +0.11%
- USD/JPY totals: long 37 trades -0.72%, short 33 trades -0.46%
- GBP/USD: short -0.05%
- GBP/USD: short +0.10%
- GBP/USD: short -0.04%
- GBP/USD: long +0.10%
- GBP/USD: short -0.10%
- GBP/USD totals: long 31 trades -0.52%, short 36 trades +0.49%
- EUR/USD: long +0.16%
- EUR/USD: long -0.01%
- EUR/USD: short -0.06%
- EUR/USD: short -0.04%
- EUR/USD: long -0.10%
- EUR/USD totals: long 34 trades -0.54%, short 31 trades +0.44%
- EUR/GBP: short -0.08%
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.09%
- EUR/GBP: long -0.05%
- EUR/GBP: short -0.06%
- EUR/GBP totals: long 36 trades -0.68%, short 25 trades -0.24%

## Account (latest hourly snapshot)
- 2026-12-08 16:36 UTC Oanda: balance 717.1781, equity 717.1781, free 173.5981
- 2026-12-08 17:17 UTC AlpacaCrypto: balance 928.71, equity 974.57, free 928.71

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-08 13:24,GBP/USD,short,4134,1.29896,1.29884,-0.0092,2500.0,,2500,filled,conf 4
- 2026-12-08 14:33,GBP/USD,cover,broker,,1.30026,,,,,filled,closed by broker stop/TP; P/L -3.5500
- 2026-12-08 14:33,EUR/USD,buy,4140,1.0865,1.08666,0.0147,10000.0,,10000,filled,conf 5
- 2026-12-08 14:50,EUR/USD,sell,broker,,1.08542,,,,,filled,closed by broker stop/TP; P/L -12.4000
- 2026-12-08 14:51,USD/JPY,sell,broker,,160.724,,,,,filled,closed by broker stop/TP; P/L 11.0253
- 2026-12-08 16:00,EUR/GBP,buy,4148,0.83586,0.83584,-0.0024,10000.0,,10000,filled,conf 4
- 2026-12-08 16:02,Bitcoin 15m,sell,6bc726a6-b446-4f9c-b1ac-6b8e25ef042a,46290.317,46286.922,-0.0073,0.000932113,0.000932113,,filled,STOP LOSS (-2.0%)
- 2026-12-08 17:33,GBP/USD,buy,4156,1.30127,1.30132,0.0038,2500.0,,2500,filled,conf 5

## Recent Gemini decisions
- 2026-12-08 11:14,EUR/GBP,short,short,0.83451,0.00012,0.835064,0.835618,0.83604,16.2,0.000278,2,2,a 0.10% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,RSI at 16.2 indicate
- 2026-12-08 13:24,GBP/USD,short,short,1.29896,0.00016,1.299095,1.299228,1.29923,47.3,0.000713,3,4,a 0.16% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,Price bounced off lo
- 2026-12-08 14:33,EUR/USD,buy,long,1.0865,0.00014,1.085205,1.08517,1.08567,62.3,0.000617,3,5,+0.17% (take profit) or -0.11% (stop loss); set from recent volatility,Strong momentum; recent bullish cross
- 2026-12-08 16:00,EUR/GBP,buy,long,0.83586,0.00011,0.835424,0.835333,0.835577,59.9,0.000355,3,4,+0.13% (take profit) or -0.08% (stop loss); set from recent volatility,Bullish momentum present; but pric
- 2026-12-08 17:33,GBP/USD,buy,long,1.30127,0.00014,1.300545,1.30001,1.299612,64.2,0.000736,3,5,+0.17% (take profit) or -0.11% (stop loss); set from recent volatility,Strong EMA alignment; bullish momen

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-08 17:31 price 46723.75 no_trade score below 2
- Bitcoin 15m 12-08 17:32 price 46799.39 no_trade score below 2
- Bitcoin 15m 12-08 17:33 price 46836.05 no_trade score below 2
- USD/JPY 12-08 17:31 price 160.68 no_trade re-entry cooldown
- USD/JPY 12-08 17:32 price 160.68 no_trade re-entry cooldown
- USD/JPY 12-08 17:33 price 160.68 no_trade re-entry cooldown
- GBP/USD 12-08 17:31 price 1.30127 no_trade re-entry cooldown
- GBP/USD 12-08 17:32 price 1.30127 no_trade re-entry cooldown
- GBP/USD 12-08 17:33 price 1.30127 buy conf 5: Strong EMA alignment; bullish momentum; and RSI in healthy buying zone. | 2500 uni
- EUR/USD 12-08 17:31 price 1.08712 no_trade re-entry cooldown
- EUR/USD 12-08 17:32 price 1.08712 no_trade re-entry cooldown
- EUR/USD 12-08 17:33 price 1.08712 no_trade re-entry cooldown
- EUR/GBP 12-08 17:31 price 0.83544 holding -0.0%
- EUR/GBP 12-08 17:32 price 0.83544 holding -0.0%
- EUR/GBP 12-08 17:33 price 0.83544 holding -0.0%
