# Bot report (generated 2026-12-02 07:16 UTC)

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
| Bitcoin 15m | 12-02 07:16 | 1438 | 0 | 0 | 7 | 29 | -6.75 | yes |
| USD/JPY | 12-02 07:16 | 1377 | 3 | 0 | 55 | 29 | -1.14 | yes |
| GBP/USD | 12-02 07:16 | 1377 | 2 | 0 | 49 | 35 | +0.21 |  |
| EUR/USD | 12-02 07:16 | 1377 | 3 | 0 | 52 | 40 | +0.31 |  |
| EUR/GBP | 12-02 07:16 | 1377 | 2 | 0 | 49 | 24 | -0.88 |  |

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
- GBP/USD: short +0.17%
- GBP/USD: short -0.07%
- GBP/USD: long +0.15%
- GBP/USD: long -0.11%
- GBP/USD: short +0.12%
- GBP/USD totals: long 24 trades -0.33%, short 25 trades +0.54%
- EUR/USD: short -0.12%
- EUR/USD: long +0.13%
- EUR/USD: long -0.09%
- EUR/USD: short -0.14%
- EUR/USD: short -0.04%
- EUR/USD totals: long 28 trades -0.33%, short 24 trades +0.65%
- EUR/GBP: long -0.04%
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.02%
- EUR/GBP: long -0.07%
- EUR/GBP totals: long 29 trades -0.67%, short 20 trades -0.21%

## Account (latest hourly snapshot)
- 2026-12-02 06:49 UTC AlpacaCrypto: balance 888.18, equity 976.01, free 888.18
- 2026-12-02 07:12 UTC Oanda: balance 670.5522, equity 680.2147, free 2.0287

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-01 13:00,USD/JPY,cover,2982,159.868,159.887,0.0119,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-01 14:07,GBP/USD,short,2984,1.3038,1.30325,-0.0422,10000.0,,10000,filled,conf 2
- 2026-12-01 15:15,EUR/USD,short,2994,1.08605,1.08595,-0.0092,1250.0,,1250,filled,conf 2
- 2026-12-01 15:47,EUR/USD,cover,broker,,1.08762,,,,,filled,closed by broker stop/TP; P/L -2.0875
- 2026-12-01 18:47,EUR/USD,short,3198,1.08661,1.08649,-0.011,1250.0,,1250,filled,conf 4
- 2026-12-02 07:15,GBP/USD,cover,3205,1.30224,1.3023,0.0046,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (0.1%)
- 2026-12-02 07:15,EUR/USD,cover,3209,1.08708,1.08717,0.0083,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-02 07:16,USD/JPY,buy,3211,160.742,160.753,0.0068,10000.0,,10000,filled,conf 2

## Recent Gemini decisions
- 2026-12-01 12:15,EUR/GBP,buy,long,0.83539,0.00012,0.835151,0.834941,0.834806,63.9,0.000306,3,4,+0.11% (take profit) or -0.07% (stop loss); set from recent volatility,Strong trend alignment offset by l
- 2026-12-01 14:07,GBP/USD,short,short,1.3038,0.00016,1.305474,1.306239,1.306033,26.8,0.000762,2,2,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,RSI at 26.8 indicate
- 2026-12-01 15:15,EUR/USD,short,short,1.08605,0.00016,1.08885,1.089902,1.090064,17.3,0.000764,2,2,a 0.21% fall (take profit) or a 0.14% rise (stop loss); set from recent volatility,RSI at 17.3 signals 
- 2026-12-01 18:47,EUR/USD,short,short,1.08661,0.00016,1.086424,1.087292,1.088481,37.8,0.000683,3,4,a 0.19% fall (take profit) or a 0.13% rise (stop loss); set from recent volatility,Favorable trend ali
- 2026-12-02 07:16,USD/JPY,buy,long,160.742,0.015,160.7674,160.751,160.6773,49.8,0.0778,3,2,+0.15% (take profit) or -0.10% (stop loss); set from recent volatility,Price fell below EMA9 and EMA21 with RS

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-02 07:14 price 59662.43 holding -1.0%
- Bitcoin 15m 12-02 07:15 price 59710.3 holding -0.9%
- Bitcoin 15m 12-02 07:16 price 59751.76 holding -0.9%
- USD/JPY 12-02 07:14 price 160.844 no_trade max 3 open positions reached
- USD/JPY 12-02 07:15 price 160.742 no_trade max 3 open positions reached
- USD/JPY 12-02 07:16 price 160.742 buy conf 2: Price fell below EMA9 and EMA21 with RSI weakening.
- GBP/USD 12-02 07:14 price 1.3015 holding SHORT 0.1%
- GBP/USD 12-02 07:15 price 1.30224 cover SIGNAL EXIT; score 0/3 (0.1%)
- GBP/USD 12-02 07:16 price 1.30224 no_trade re-entry cooldown
- EUR/USD 12-02 07:14 price 1.08623 holding SHORT 0.0%
- EUR/USD 12-02 07:15 price 1.08708 cover SIGNAL EXIT; score 0/3 (-0.1%)
- EUR/USD 12-02 07:16 price 1.08708 no_trade re-entry cooldown
- EUR/GBP 12-02 07:14 price 0.8346 no_trade max 3 open positions reached
- EUR/GBP 12-02 07:15 price 0.83479 no_trade max 3 open positions reached
- EUR/GBP 12-02 07:16 price 0.83479 no_trade spread 0.00013 too wide vs target
