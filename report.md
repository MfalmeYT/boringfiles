# Bot report (generated 2026-12-01 18:49 UTC)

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
| Bitcoin 15m | 12-01 18:49 | 1439 | 1 | 0 | 7 | 29 | -6.75 | yes |
| USD/JPY | 12-01 18:49 | 1378 | 3 | 0 | 55 | 29 | -1.14 |  |
| GBP/USD | 12-01 18:49 | 1378 | 3 | 0 | 48 | 33 | +0.09 | yes |
| EUR/USD | 12-01 18:49 | 1378 | 4 | 0 | 51 | 41 | +0.36 | yes |
| EUR/GBP | 12-01 18:49 | 1378 | 3 | 0 | 49 | 24 | -0.88 |  |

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
- Bitcoin 15m: long -2.51%
- Bitcoin 15m: long -2.45%
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- USD/JPY: long -0.08%
- USD/JPY: long -0.08%
- USD/JPY: short -0.03%
- USD/JPY: long -0.08%
- USD/JPY: short -0.06%
- USD/JPY totals: long 27 trades -0.72%, short 28 trades -0.42%
- GBP/USD: short +0.14%
- GBP/USD: short +0.17%
- GBP/USD: short -0.07%
- GBP/USD: long +0.15%
- GBP/USD: long -0.11%
- GBP/USD totals: long 24 trades -0.33%, short 24 trades +0.43%
- EUR/USD: short +0.14%
- EUR/USD: short -0.12%
- EUR/USD: long +0.13%
- EUR/USD: long -0.09%
- EUR/USD: short -0.14%
- EUR/USD totals: long 28 trades -0.33%, short 23 trades +0.69%
- EUR/GBP: long -0.04%
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.02%
- EUR/GBP: long -0.07%
- EUR/GBP totals: long 29 trades -0.67%, short 20 trades -0.21%

## Account (latest hourly snapshot)
- 2026-12-01 18:02 UTC AlpacaCrypto: balance 888.18, equity 976.74, free 888.18
- 2026-12-01 18:25 UTC Oanda: balance 670.9077, equity 685.6077, free 34.8077

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-01 12:15,EUR/USD,sell,broker,,1.09157,,,,,filled,closed by broker stop/TP; P/L -9.9000
- 2026-12-01 12:15,EUR/GBP,buy,2974,0.83539,0.83543,0.0048,5000.0,,5000,filled,conf 4
- 2026-12-01 12:56,EUR/GBP,sell,broker,,0.83482,,,,,filled,closed by broker stop/TP; P/L -4.0252
- 2026-12-01 13:00,USD/JPY,cover,2982,159.868,159.887,0.0119,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-01 14:07,GBP/USD,short,2984,1.3038,1.30325,-0.0422,10000.0,,10000,filled,conf 2
- 2026-12-01 15:15,EUR/USD,short,2994,1.08605,1.08595,-0.0092,1250.0,,1250,filled,conf 2
- 2026-12-01 15:47,EUR/USD,cover,broker,,1.08762,,,,,filled,closed by broker stop/TP; P/L -2.0875
- 2026-12-01 18:47,EUR/USD,short,3198,1.08661,1.08649,-0.011,1250.0,,1250,filled,conf 4

## Recent Gemini decisions
- 2026-12-01 11:07,USD/JPY,short,short,159.771,0.015,159.7716,159.7763,159.7418,50.1,0.0635,2,3,a 0.12% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Price above 50 EMA and 
- 2026-12-01 12:15,EUR/GBP,buy,long,0.83539,0.00012,0.835151,0.834941,0.834806,63.9,0.000306,3,4,+0.11% (take profit) or -0.07% (stop loss); set from recent volatility,Strong trend alignment offset by l
- 2026-12-01 14:07,GBP/USD,short,short,1.3038,0.00016,1.305474,1.306239,1.306033,26.8,0.000762,2,2,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,RSI at 26.8 indicate
- 2026-12-01 15:15,EUR/USD,short,short,1.08605,0.00016,1.08885,1.089902,1.090064,17.3,0.000764,2,2,a 0.21% fall (take profit) or a 0.14% rise (stop loss); set from recent volatility,RSI at 17.3 signals 
- 2026-12-01 18:47,EUR/USD,short,short,1.08661,0.00016,1.086424,1.087292,1.088481,37.8,0.000683,3,4,a 0.19% fall (take profit) or a 0.13% rise (stop loss); set from recent volatility,Favorable trend ali

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-01 18:47 price 60784.55 holding 0.8%
- Bitcoin 15m 12-01 18:48 price 60813.47 holding 0.9%
- Bitcoin 15m 12-01 18:49 price 60803.06 holding 0.9%
- USD/JPY 12-01 18:47 price 160.748 no_trade Gemini cooldown
- USD/JPY 12-01 18:48 price 160.748 no_trade max 3 open positions reached
- USD/JPY 12-01 18:49 price 160.748 no_trade max 3 open positions reached
- GBP/USD 12-01 18:47 price 1.30213 holding SHORT 0.1%
- GBP/USD 12-01 18:48 price 1.30213 holding SHORT 0.1%
- GBP/USD 12-01 18:49 price 1.30213 holding SHORT 0.1%
- EUR/USD 12-01 18:47 price 1.08661 short conf 4: Favorable trend alignment and RSI offset by recent small price bounce | 1250 units
- EUR/USD 12-01 18:48 price 1.08661 holding SHORT -0.0%
- EUR/USD 12-01 18:49 price 1.08661 holding SHORT -0.0%
- EUR/GBP 12-01 18:47 price 0.83449 no_trade max 3 open positions reached
- EUR/GBP 12-01 18:48 price 0.83449 no_trade max 3 open positions reached
- EUR/GBP 12-01 18:49 price 0.83449 no_trade max 3 open positions reached
