# Bot report (generated 2026-12-01 01:01 UTC)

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
| Bitcoin 15m | 12-01 01:01 | 1440 | 0 | 0 | 7 | 29 | -6.75 |  |
| USD/JPY | 12-01 01:01 | 1379 | 4 | 0 | 52 | 31 | -0.97 | yes |
| GBP/USD | 12-01 01:01 | 1379 | 4 | 0 | 46 | 33 | +0.05 | yes |
| EUR/USD | 12-01 01:01 | 1379 | 4 | 1 | 48 | 42 | +0.46 | yes |
| EUR/GBP | 12-01 01:01 | 1379 | 3 | 0 | 47 | 26 | -0.79 |  |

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
- Bitcoin 15m: long -2.51%
- Bitcoin 15m: long -2.45%
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- USD/JPY: long +0.01%
- USD/JPY: short -0.04%
- USD/JPY: short -0.09%
- USD/JPY: long -0.08%
- USD/JPY: long -0.08%
- USD/JPY totals: long 26 trades -0.64%, short 26 trades -0.33%
- GBP/USD: short +0.12%
- GBP/USD: long -0.06%
- GBP/USD: short +0.14%
- GBP/USD: short +0.17%
- GBP/USD: short -0.07%
- GBP/USD totals: long 22 trades -0.38%, short 24 trades +0.43%
- EUR/USD: short +0.05%
- EUR/USD: short +0.08%
- EUR/USD: short -0.04%
- EUR/USD: short +0.14%
- EUR/USD: short -0.12%
- EUR/USD totals: long 26 trades -0.38%, short 22 trades +0.84%
- EUR/GBP: short +0.01%
- EUR/GBP: short +0.10%
- EUR/GBP: long -0.04%
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.01%
- EUR/GBP totals: long 27 trades -0.58%, short 20 trades -0.21%

## Account (latest hourly snapshot)
- 2026-12-01 00:20 UTC AlpacaCrypto: balance 932.32, equity 976.37, free 932.32
- 2026-12-01 00:43 UTC Oanda: balance 680.9701, equity 684.6549, free 4.7059

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-11-30 18:20,GBP/USD,cover,broker,,1.30368,,,,,filled,closed by broker stop/TP; P/L -4.7250
- 2026-11-30 18:58,EUR/USD,cover,broker,,1.08883,,,,,filled,closed by broker stop/TP; P/L -1.6875
- 2026-11-30 18:59,EUR/GBP,short,2897,0.83486,0.83492,0.0072,2500.0,,2500,filled,conf 2
- 2026-11-30 19:15,USD/JPY,sell,2903,159.577,159.567,-0.0063,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-11-30 21:20,GBP/USD,buy,2907,1.30383,1.30399,0.0123,5000.0,,5000,filled,conf 3
- 2026-11-30 21:58,EUR/USD,buy,2911,1.08838,1.08845,0.0064,10000.0,,10000,filled,conf 3
- 2026-12-01 01:00,EUR/GBP,cover,2918,0.83496,0.83498,0.0024,2500.0,2500.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-01 01:01,USD/JPY,short,2924,159.606,159.601,-0.0031,2500.0,,2500,filled,conf 4

## Recent Gemini decisions
- 2026-11-30 18:01,EUR/USD,short,short,1.08757,0.00016,1.08749,1.088248,1.089573,36.6,0.000672,3,4,a 0.19% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Downtrend intact and
- 2026-11-30 18:59,EUR/GBP,short,short,0.83486,0.00013,0.834753,0.834869,0.834885,49.2,0.000321,3,2,a 0.12% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Price is rebounding
- 2026-11-30 21:20,GBP/USD,buy,long,1.30383,0.0002,1.303947,1.303843,1.304612,48.7,0.000621,2,3,+0.14% (take profit) or -0.10% (stop loss); set from recent volatility,Price below 50 EMA and flat EMAs of
- 2026-11-30 21:58,EUR/USD,buy,long,1.08838,0.00017,1.088465,1.08846,1.089096,46.8,0.000447,2,3,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,Downtrend price below EMAs counters
- 2026-12-01 01:01,USD/JPY,short,short,159.606,0.015,159.5902,159.5978,159.6096,50.8,0.0463,3,4,a 0.09% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Short indicators align;

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-01 00:59 price 59447.31 no_trade max 3 open positions reached
- Bitcoin 15m 12-01 01:00 price 59452.99 no_trade max 3 open positions reached
- Bitcoin 15m 12-01 01:01 price 59324.9 no_trade 1Hour trend not up
- USD/JPY 12-01 00:59 price 159.552 no_trade max 3 open positions reached
- USD/JPY 12-01 01:00 price 159.606 no_trade max 3 open positions reached
- USD/JPY 12-01 01:01 price 159.606 short conf 4: Short indicators align; but price bounce off lows lowers confidence | 2500 units (
- GBP/USD 12-01 00:59 price 1.30442 holding 0.0%
- GBP/USD 12-01 01:00 price 1.30393 holding -0.0%
- GBP/USD 12-01 01:01 price 1.30393 holding -0.0%
- EUR/USD 12-01 00:59 price 1.08886 holding 0.0%
- EUR/USD 12-01 01:00 price 1.08872 holding 0.0%
- EUR/USD 12-01 01:01 price 1.08872 holding 0.0%
- EUR/GBP 12-01 00:59 price 0.83472 holding SHORT 0.0%
- EUR/GBP 12-01 01:00 price 0.83496 cover SIGNAL EXIT; score 0/3 (-0.0%)
- EUR/GBP 12-01 01:01 price 0.83496 no_trade re-entry cooldown
