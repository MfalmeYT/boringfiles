# Bot report (generated 2026-12-18 14:36 UTC)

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
| Bitcoin 15m | 12-18 14:36 | 1440 | 1 | 0 | 19 | 32 | -19.33 |  |
| USD/JPY | 12-18 14:36 | 1379 | 3 | 0 | 97 | 30 | -1.63 | yes |
| GBP/USD | 12-18 14:36 | 1379 | 5 | 0 | 95 | 36 | -0.29 |  |
| EUR/USD | 12-18 14:36 | 1379 | 3 | 0 | 92 | 40 | +0.77 |  |
| EUR/GBP | 12-18 14:36 | 1379 | 5 | 0 | 89 | 28 | -1.26 |  |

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
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long -2.70%
- Bitcoin 15m: long +0.20%
- Bitcoin 15m: long +2.68%
- Bitcoin 15m: long -2.69%
- USD/JPY: long -0.02%
- USD/JPY: long -0.05%
- USD/JPY: short +0.12%
- USD/JPY: short -0.05%
- USD/JPY: short -0.05%
- USD/JPY totals: long 52 trades -0.87%, short 45 trades -0.75%
- GBP/USD: short -0.15%
- GBP/USD: long -0.24%
- GBP/USD: long -0.08%
- GBP/USD: long -0.20%
- GBP/USD: long -0.15%
- GBP/USD totals: long 45 trades -2.15%, short 50 trades +1.87%
- EUR/USD: long +0.17%
- EUR/USD: long +0.19%
- EUR/USD: long +0.25%
- EUR/USD: long -0.06%
- EUR/USD: short +0.19%
- EUR/USD totals: long 45 trades -0.26%, short 47 trades +1.03%
- EUR/GBP: long -0.15%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.09%
- EUR/GBP: short +0.10%
- EUR/GBP: short -0.06%
- EUR/GBP totals: long 53 trades -1.14%, short 36 trades -0.11%

## Account (latest hourly snapshot)
- 2026-12-18 13:45 UTC Oanda: balance 680.0690, equity 694.6618, free 7.5999
- 2026-12-18 14:08 UTC AlpacaCrypto: balance 926.38, equity 970.61, free 926.38

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-18 10:27,EUR/USD,short,5725,1.07168,1.07178,0.0093,5000.0,,5000,filled,conf 4
- 2026-12-18 10:55,EUR/GBP,cover,broker,,0.83755,,,,,filled,closed by broker stop/TP; P/L 12.6692
- 2026-12-18 11:15,USD/JPY,buy,5731,161.5,161.502,0.0012,10000.0,,10000,filled,conf 4
- 2026-12-18 13:33,GBP/USD,buy,5789,1.28003,1.27973,-0.0234,1250.0,,1250,filled,conf 4
- 2026-12-18 13:49,EUR/USD,cover,broker,,1.06963,,,,,filled,closed by broker stop/TP; P/L 10.7500
- 2026-12-18 13:55,EUR/GBP,short,5801,0.83564,0.83521,-0.0515,1250.0,,1250,filled,conf 2
- 2026-12-18 14:34,GBP/USD,sell,broker,,1.27809,,,,,filled,closed by broker stop/TP; P/L -2.0500
- 2026-12-18 14:34,EUR/GBP,cover,broker,,0.83612,,,,,filled,closed by broker stop/TP; P/L -1.4686

## Recent Gemini decisions
- 2026-12-18 10:14,EUR/GBP,short,short,0.83837,0.00011,0.838423,0.838435,0.838505,47.6,0.000321,3,3,a 0.12% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Flat EMAs and neutr
- 2026-12-18 10:27,EUR/USD,short,short,1.07168,0.00015,1.072181,1.072469,1.072537,40.5,0.000717,3,4,a 0.20% fall (take profit) or a 0.13% rise (stop loss); set from recent volatility,Downtrend intact wi
- 2026-12-18 11:15,USD/JPY,buy,long,161.5,0.014,161.4454,161.3468,161.3192,62.1,0.1138,3,4,+0.21% (take profit) or -0.14% (stop loss); set from recent volatility,Uptrend intact with RSI room; but moment
- 2026-12-18 13:33,GBP/USD,buy,long,1.28003,0.00015,1.279626,1.279423,1.279202,55.2,0.000843,3,4,+0.20% (take profit) or -0.13% (stop loss); set from recent volatility,Full alignment across EMAs and RSI
- 2026-12-18 13:55,EUR/GBP,short,short,0.83564,0.0001,0.836722,0.837331,0.837932,19.8,0.000446,2,2,a 0.16% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,RSI is extremely ove

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-18 14:34 price 44256.46 no_trade score below 2
- Bitcoin 15m 12-18 14:35 price 44295.75 no_trade score below 2
- Bitcoin 15m 12-18 14:36 price 44285.18 no_trade score below 2
- USD/JPY 12-18 14:34 price 161.662 holding 0.1%
- USD/JPY 12-18 14:35 price 161.662 holding 0.1%
- USD/JPY 12-18 14:36 price 161.662 holding 0.1%
- GBP/USD 12-18 14:34 price 1.27809 sell closed by broker stop/TP; P/L -2.0500
- GBP/USD 12-18 14:35 price 1.2787 no_trade no long or short setup
- GBP/USD 12-18 14:36 price 1.2787 no_trade no long or short setup
- EUR/USD 12-18 14:34 price 1.0686 no_trade re-entry cooldown
- EUR/USD 12-18 14:35 price 1.0686 no_trade re-entry cooldown
- EUR/USD 12-18 14:36 price 1.0686 no_trade re-entry cooldown
- EUR/GBP 12-18 14:34 price 0.83612 cover closed by broker stop/TP; P/L -1.4686
- EUR/GBP 12-18 14:35 price 0.83568 no_trade re-entry cooldown
- EUR/GBP 12-18 14:36 price 0.83568 no_trade re-entry cooldown
