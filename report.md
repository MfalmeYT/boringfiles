# Bot report (generated 2026-12-03 04:07 UTC)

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
| Bitcoin 15m | 12-03 04:07 | 1439 | 0 | 0 | 8 | 25 | -9.39 |  |
| USD/JPY | 12-03 04:07 | 1378 | 3 | 0 | 58 | 31 | -1.14 |  |
| GBP/USD | 12-03 04:07 | 1378 | 4 | 1 | 52 | 38 | +0.56 | yes |
| EUR/USD | 12-03 04:07 | 1378 | 2 | 0 | 53 | 40 | +0.28 | yes |
| EUR/GBP | 12-03 04:07 | 1378 | 3 | 0 | 52 | 27 | -0.72 |  |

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
- USD/JPY: long -0.08%
- USD/JPY: short -0.06%
- USD/JPY: long +0.16%
- USD/JPY: long -0.17%
- USD/JPY: short +0.02%
- USD/JPY totals: long 29 trades -0.73%, short 29 trades -0.41%
- GBP/USD: long -0.11%
- GBP/USD: short +0.12%
- GBP/USD: long +0.11%
- GBP/USD: short +0.12%
- GBP/USD: short +0.12%
- GBP/USD totals: long 25 trades -0.23%, short 27 trades +0.78%
- EUR/USD: long +0.13%
- EUR/USD: long -0.09%
- EUR/USD: short -0.14%
- EUR/USD: short -0.04%
- EUR/USD: long -0.04%
- EUR/USD totals: long 29 trades -0.37%, short 24 trades +0.65%
- EUR/GBP: long -0.02%
- EUR/GBP: long -0.07%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.13%
- EUR/GBP: long +0.07%
- EUR/GBP totals: long 31 trades -0.64%, short 21 trades -0.08%

## Account (latest hourly snapshot)
- 2026-12-03 03:28 UTC AlpacaCrypto: balance 931.12, equity 975.79, free 931.12
- 2026-12-03 03:51 UTC Oanda: balance 719.8771, equity 736.1771, free 519.8091

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-02 17:40,USD/JPY,short,3281,160.92,160.837,-0.0516,5000.0,,5000,filled,conf 4
- 2026-12-02 21:46,Bitcoin 15m,sell,6c9aa77f-5771-45fd-9b87-af9d0ac4451b,58965.339,58936.62,-0.0487,0.000730454,0.000730454,,filled,STOP LOSS (-2.2%)
- 2026-12-02 21:47,GBP/USD,short,3289,1.30125,1.30116,-0.0069,2500.0,,2500,filled,conf 4
- 2026-12-03 01:07,GBP/USD,cover,broker,,1.29967,,,,,filled,closed by broker stop/TP; P/L 3.7250
- 2026-12-03 01:30,EUR/GBP,buy,3300,0.83315,0.83322,0.0084,2500.0,,2500,filled,conf 4
- 2026-12-03 01:45,USD/JPY,cover,3306,160.894,160.889,-0.0031,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-03 02:51,EUR/GBP,sell,broker,,0.83377,,,,,filled,closed by broker stop/TP; P/L 1.7673
- 2026-12-03 04:07,GBP/USD,short,3312,1.29716,1.29711,-0.0039,5000.0,,5000,filled,conf 2

## Recent Gemini decisions
- 2026-12-02 16:47,EUR/USD,short,short,1.08406,0.00015,1.084969,1.085422,1.085777,36.2,0.000815,3,4,a 0.23% fall (take profit) or a 0.15% rise (stop loss); set from recent volatility,Full bearish indica
- 2026-12-02 17:40,USD/JPY,short,short,160.92,0.016,160.924,161.0,161.0053,44.2,0.1281,3,4,a 0.24% fall (take profit) or a 0.16% rise (stop loss); set from recent volatility,Trend indicators align short
- 2026-12-02 21:47,GBP/USD,short,short,1.30125,0.0002,1.301369,1.301479,1.301662,46.1,0.000492,3,4,a 0.11% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Full indicator align
- 2026-12-03 01:30,EUR/GBP,buy,long,0.83315,0.00013,0.833055,0.833011,0.833184,56.5,0.000182,2,4,+0.07% (take profit) or -0.04% (stop loss); set from recent volatility,Bullish alignment and healthy RSI 
- 2026-12-03 04:07,GBP/USD,short,short,1.29716,0.00018,1.298291,1.299347,1.300394,19.2,0.000548,2,2,a 0.13% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,RSI at 19.2 indicat

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-03 04:05 price 59348.38 no_trade paused after 3 losses in a row
- Bitcoin 15m 12-03 04:06 price 59303.57 no_trade paused after 3 losses in a row
- Bitcoin 15m 12-03 04:07 price 59272.44 no_trade paused after 3 losses in a row
- USD/JPY 12-03 04:05 price 160.794 no_trade re-entry cooldown
- USD/JPY 12-03 04:06 price 160.794 no_trade re-entry cooldown
- USD/JPY 12-03 04:07 price 160.794 no_trade re-entry cooldown
- GBP/USD 12-03 04:05 price 1.29716 no_trade re-entry cooldown
- GBP/USD 12-03 04:06 price 1.29716 no_trade re-entry cooldown
- GBP/USD 12-03 04:07 price 1.29716 short conf 2: RSI at 19.2 indicates extreme oversold conditions; risking a reversal | 5000 units
- EUR/USD 12-03 04:05 price 1.08192 holding SHORT 0.2%
- EUR/USD 12-03 04:06 price 1.08192 holding SHORT 0.2%
- EUR/USD 12-03 04:07 price 1.08192 holding SHORT 0.2%
- EUR/GBP 12-03 04:05 price 0.83406 no_trade re-entry cooldown
- EUR/GBP 12-03 04:06 price 0.83406 no_trade re-entry cooldown
- EUR/GBP 12-03 04:07 price 0.83406 no_trade re-entry cooldown
