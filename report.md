# Bot report (generated 2026-12-18 14:46 UTC)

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
| Bitcoin 15m | 12-18 14:46 | 1440 | 2 | 0 | 19 | 32 | -19.33 | yes |
| USD/JPY | 12-18 14:46 | 1379 | 3 | 0 | 97 | 30 | -1.63 | yes |
| GBP/USD | 12-18 14:46 | 1379 | 5 | 0 | 95 | 36 | -0.29 |  |
| EUR/USD | 12-18 14:46 | 1379 | 3 | 0 | 92 | 40 | +0.77 |  |
| EUR/GBP | 12-18 14:46 | 1379 | 5 | 0 | 89 | 28 | -1.26 |  |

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
- 2026-12-18 14:08 UTC AlpacaCrypto: balance 926.38, equity 970.61, free 926.38
- 2026-12-18 14:44 UTC Oanda: balance 687.3004, equity 700.1620, free 200.1620

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-18 10:55,EUR/GBP,cover,broker,,0.83755,,,,,filled,closed by broker stop/TP; P/L 12.6692
- 2026-12-18 11:15,USD/JPY,buy,5731,161.5,161.502,0.0012,10000.0,,10000,filled,conf 4
- 2026-12-18 13:33,GBP/USD,buy,5789,1.28003,1.27973,-0.0234,1250.0,,1250,filled,conf 4
- 2026-12-18 13:49,EUR/USD,cover,broker,,1.06963,,,,,filled,closed by broker stop/TP; P/L 10.7500
- 2026-12-18 13:55,EUR/GBP,short,5801,0.83564,0.83521,-0.0515,1250.0,,1250,filled,conf 2
- 2026-12-18 14:34,GBP/USD,sell,broker,,1.27809,,,,,filled,closed by broker stop/TP; P/L -2.0500
- 2026-12-18 14:34,EUR/GBP,cover,broker,,0.83612,,,,,filled,closed by broker stop/TP; P/L -1.4686
- 2026-12-18 14:46,Bitcoin 15m,buy,7a2815f6-7cdd-4a11-a92b-03980232fbad,45119.335,45133.62,0.0317,0.000977078,,45,filled,conf 4

## Recent Gemini decisions
- 2026-12-18 10:27,EUR/USD,short,short,1.07168,0.00015,1.072181,1.072469,1.072537,40.5,0.000717,3,4,a 0.20% fall (take profit) or a 0.13% rise (stop loss); set from recent volatility,Downtrend intact wi
- 2026-12-18 11:15,USD/JPY,buy,long,161.5,0.014,161.4454,161.3468,161.3192,62.1,0.1138,3,4,+0.21% (take profit) or -0.14% (stop loss); set from recent volatility,Uptrend intact with RSI room; but moment
- 2026-12-18 13:33,GBP/USD,buy,long,1.28003,0.00015,1.279626,1.279423,1.279202,55.2,0.000843,3,4,+0.20% (take profit) or -0.13% (stop loss); set from recent volatility,Full alignment across EMAs and RSI
- 2026-12-18 13:55,EUR/GBP,short,short,0.83564,0.0001,0.836722,0.837331,0.837932,19.8,0.000446,2,2,a 0.16% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,RSI is extremely ove
- 2026-12-18 14:46,Bitcoin 15m,buy,long,45119.33,16.569,44475.228,44430.906,44606.113,68.0,244.358,3,4,+3.00% (take profit) or -2.00% (stop loss),Strong momentum and fresh crossover; but fast surge risk

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-18 14:44 price 44488.23 no_trade score below 2
- Bitcoin 15m 12-18 14:45 price 44990.83 no_trade short-term trend not up
- Bitcoin 15m 12-18 14:46 price 45119.33 buy conf 4: Strong momentum and fresh crossover; but fast surge risks short-term pullback
- USD/JPY 12-18 14:44 price 161.662 holding 0.1%
- USD/JPY 12-18 14:45 price 161.746 holding 0.2%
- USD/JPY 12-18 14:46 price 161.746 holding 0.2%
- GBP/USD 12-18 14:44 price 1.2787 no_trade no long or short setup
- GBP/USD 12-18 14:45 price 1.27659 no_trade re-entry cooldown
- GBP/USD 12-18 14:46 price 1.27659 no_trade re-entry cooldown
- EUR/USD 12-18 14:44 price 1.0686 no_trade re-entry cooldown
- EUR/USD 12-18 14:45 price 1.06754 no_trade re-entry cooldown
- EUR/USD 12-18 14:46 price 1.06754 no_trade re-entry cooldown
- EUR/GBP 12-18 14:44 price 0.83568 no_trade re-entry cooldown
- EUR/GBP 12-18 14:45 price 0.83625 no_trade re-entry cooldown
- EUR/GBP 12-18 14:46 price 0.83625 no_trade re-entry cooldown
