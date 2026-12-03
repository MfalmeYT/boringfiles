# Bot report (generated 2026-12-03 10:36 UTC)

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
| Bitcoin 15m | 12-03 10:36 | 1439 | 0 | 0 | 8 | 25 | -9.39 |  |
| USD/JPY | 12-03 10:36 | 1378 | 3 | 0 | 59 | 31 | -1.22 |  |
| GBP/USD | 12-03 10:36 | 1378 | 4 | 1 | 53 | 38 | +0.48 | yes |
| EUR/USD | 12-03 10:36 | 1378 | 1 | 0 | 54 | 41 | +0.35 |  |
| EUR/GBP | 12-03 10:36 | 1378 | 3 | 0 | 53 | 26 | -0.78 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1 GBP/USD: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long -2.45%
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.64%
- USD/JPY: short -0.06%
- USD/JPY: long +0.16%
- USD/JPY: long -0.17%
- USD/JPY: short +0.02%
- USD/JPY: long -0.08%
- USD/JPY totals: long 30 trades -0.81%, short 29 trades -0.41%
- GBP/USD: short +0.12%
- GBP/USD: long +0.11%
- GBP/USD: short +0.12%
- GBP/USD: short +0.12%
- GBP/USD: short -0.08%
- GBP/USD totals: long 25 trades -0.23%, short 28 trades +0.70%
- EUR/USD: long -0.09%
- EUR/USD: short -0.14%
- EUR/USD: short -0.04%
- EUR/USD: long -0.04%
- EUR/USD: short +0.07%
- EUR/USD totals: long 29 trades -0.37%, short 25 trades +0.72%
- EUR/GBP: long -0.07%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.13%
- EUR/GBP: long +0.07%
- EUR/GBP: long -0.06%
- EUR/GBP totals: long 32 trades -0.70%, short 21 trades -0.08%

## Account (latest hourly snapshot)
- 2026-12-03 09:45 UTC Oanda: balance 709.4569, equity 721.2569, free 504.7989
- 2026-12-03 10:21 UTC AlpacaCrypto: balance 931.12, equity 976.85, free 931.12

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-03 04:07,GBP/USD,short,3312,1.29716,1.29711,-0.0039,5000.0,,5000,filled,conf 2
- 2026-12-03 04:45,USD/JPY,buy,3320,160.846,160.858,0.0075,2500.0,,2500,filled,conf 4
- 2026-12-03 07:36,GBP/USD,cover,broker,,1.29821,,,,,filled,closed by broker stop/TP; P/L -5.5000
- 2026-12-03 07:36,EUR/GBP,buy,3328,0.83421,0.83412,-0.0108,5000.0,,5000,filled,conf 2
- 2026-12-03 07:55,EUR/GBP,sell,broker,,0.8337,,,,,filled,closed by broker stop/TP; P/L -2.7523
- 2026-12-03 08:41,USD/JPY,sell,broker,,160.72,,,,,filled,closed by broker stop/TP; P/L -2.1679
- 2026-12-03 10:00,EUR/USD,cover,3338,1.0833,1.08362,0.0295,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (0.0%)
- 2026-12-03 10:36,GBP/USD,short,3340,1.29802,1.29832,0.0231,10000.0,,10000,filled,conf 2

## Recent Gemini decisions
- 2026-12-03 01:30,EUR/GBP,buy,long,0.83315,0.00013,0.833055,0.833011,0.833184,56.5,0.000182,2,4,+0.07% (take profit) or -0.04% (stop loss); set from recent volatility,Bullish alignment and healthy RSI 
- 2026-12-03 04:07,GBP/USD,short,short,1.29716,0.00018,1.298291,1.299347,1.300394,19.2,0.000548,2,2,a 0.13% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,RSI at 19.2 indicat
- 2026-12-03 04:45,USD/JPY,buy,long,160.846,0.013,160.8145,160.8114,160.8397,53.1,0.0686,3,4,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Bullish EMA crossover with supportive 
- 2026-12-03 07:36,EUR/GBP,buy,long,0.83421,0.00015,0.834418,0.834196,0.833832,54.7,0.000207,3,2,+0.07% (take profit) or -0.05% (stop loss); set from recent volatility,Price dropping below EMA9 and EMA2
- 2026-12-03 10:36,GBP/USD,short,short,1.29802,0.00019,1.297169,1.297173,1.298126,56.4,0.000745,2,2,a 0.17% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,Price is rising wit

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-03 10:34 price 53087.15 no_trade score below 2
- Bitcoin 15m 12-03 10:35 price 53006.96 no_trade score below 2
- Bitcoin 15m 12-03 10:36 price 52901.65 no_trade score below 2
- USD/JPY 12-03 10:34 price 160.483 no_trade re-entry cooldown
- USD/JPY 12-03 10:35 price 160.483 no_trade re-entry cooldown
- USD/JPY 12-03 10:36 price 160.483 no_trade re-entry cooldown
- GBP/USD 12-03 10:34 price 1.29802 no_trade re-entry cooldown
- GBP/USD 12-03 10:35 price 1.29802 no_trade re-entry cooldown
- GBP/USD 12-03 10:36 price 1.29802 short conf 2: Price is rising with RSI over 50 and no fresh crossover
- EUR/USD 12-03 10:34 price 1.08346 no_trade re-entry cooldown
- EUR/USD 12-03 10:35 price 1.08346 no_trade re-entry cooldown
- EUR/USD 12-03 10:36 price 1.08346 no_trade re-entry cooldown
- EUR/GBP 12-03 10:34 price 0.83471 no_trade re-entry cooldown
- EUR/GBP 12-03 10:35 price 0.83471 no_trade re-entry cooldown
- EUR/GBP 12-03 10:36 price 0.83471 no_trade re-entry cooldown
