# Bot report (generated 2026-12-09 08:41 UTC)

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
| Bitcoin 15m | 12-09 08:41 | 1439 | 1 | 0 | 12 | 25 | -14.44 | yes |
| USD/JPY | 12-09 08:41 | 1378 | 3 | 1 | 72 | 33 | -0.94 |  |
| GBP/USD | 12-09 08:41 | 1378 | 2 | 0 | 68 | 35 | -0.03 |  |
| EUR/USD | 12-09 08:41 | 1378 | 5 | 0 | 67 | 36 | -0.22 | yes |
| EUR/GBP | 12-09 08:41 | 1378 | 3 | 0 | 63 | 25 | -1.02 |  |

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
- USD/JPY: long -0.05%
- USD/JPY: long +0.14%
- USD/JPY: long +0.11%
- USD/JPY: long +0.13%
- USD/JPY: long +0.12%
- USD/JPY totals: long 39 trades -0.47%, short 33 trades -0.46%
- GBP/USD: short +0.10%
- GBP/USD: short -0.04%
- GBP/USD: long +0.10%
- GBP/USD: short -0.10%
- GBP/USD: long +0.01%
- GBP/USD totals: long 32 trades -0.52%, short 36 trades +0.49%
- EUR/USD: short -0.06%
- EUR/USD: short -0.04%
- EUR/USD: long -0.10%
- EUR/USD: long -0.07%
- EUR/USD: long -0.05%
- EUR/USD totals: long 36 trades -0.66%, short 31 trades +0.44%
- EUR/GBP: long -0.09%
- EUR/GBP: long -0.05%
- EUR/GBP: short -0.06%
- EUR/GBP: long -0.09%
- EUR/GBP: short -0.01%
- EUR/GBP totals: long 37 trades -0.77%, short 26 trades -0.25%

## Account (latest hourly snapshot)
- 2026-12-09 08:02 UTC AlpacaCrypto: balance 884.57, equity 975.44, free 884.57
- 2026-12-09 08:20 UTC Oanda: balance 702.9010, equity 702.9010, free 702.9010

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-09 03:30,EUR/USD,buy,4217,1.08665,1.08675,0.0092,10000.0,,10000,filled,conf 4
- 2026-12-09 05:41,Bitcoin 15m,buy,d96f702a-9c86-4058-9d1d-4e3e6ebb53a6,47567.678,47609.922,0.0888,0.000927089,,45,filled,conf 4
- 2026-12-09 05:41,EUR/USD,sell,broker,,1.08606,,,,,filled,closed by broker stop/TP; P/L -6.9000
- 2026-12-09 05:45,GBP/USD,sell,4225,1.30134,1.30126,-0.0061,2500.0,2500.0,,filled,SIGNAL EXIT; score 0/3 (0.0%)
- 2026-12-09 05:46,USD/JPY,buy,4229,161.036,161.044,0.005,5000.0,,5000,filled,conf 5
- 2026-12-09 06:15,EUR/GBP,cover,4235,0.83482,0.8349,0.0096,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-09 06:53,USD/JPY,sell,broker,,161.23,,,,,filled,closed by broker stop/TP; P/L 5.7103
- 2026-12-09 08:41,EUR/USD,short,4239,1.08632,1.08621,-0.0101,10000.0,,10000,filled,conf 3

## Recent Gemini decisions
- 2026-12-09 00:31,EUR/GBP,short,short,0.83472,0.0001,0.83478,0.834856,0.835093,40.5,0.000194,3,4,a 0.07% fall (take profit) or a 0.05% rise (stop loss); set from recent volatility,All 3 trend condition
- 2026-12-09 03:30,EUR/USD,buy,long,1.08665,0.00014,1.08656,1.086461,1.086334,55.2,0.00034,3,4,+0.09% (take profit) or -0.06% (stop loss); set from recent volatility,Bullish alignment and score 3/3; but
- 2026-12-09 05:41,Bitcoin 15m,buy,long,47567.68,13.727,47443.414,47384.427,47360.488,57.0,205.408,3,4,+3.00% (take profit) or -2.00% (stop loss),Consistent higher closes above all EMAs with strong scor
- 2026-12-09 05:46,USD/JPY,buy,long,161.036,0.014,160.9567,160.9069,160.8313,66.1,0.0621,3,5,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,Strong uptrend across EMAs with health
- 2026-12-09 08:41,EUR/USD,short,short,1.08632,0.00015,1.086105,1.086158,1.086224,52.6,0.0004,2,3,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Price sits above key 

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-09 08:39 price 48239.33 holding 1.3%
- Bitcoin 15m 12-09 08:40 price 48258.34 holding 1.4%
- Bitcoin 15m 12-09 08:41 price 48240.5 holding 1.3%
- USD/JPY 12-09 08:39 price 161.144 no_trade re-entry cooldown
- USD/JPY 12-09 08:40 price 161.144 no_trade re-entry cooldown
- USD/JPY 12-09 08:41 price 161.144 no_trade re-entry cooldown
- GBP/USD 12-09 08:39 price 1.30262 no_trade re-entry cooldown
- GBP/USD 12-09 08:40 price 1.30262 no_trade re-entry cooldown
- GBP/USD 12-09 08:41 price 1.30262 no_trade re-entry cooldown
- EUR/USD 12-09 08:39 price 1.08632 no_trade re-entry cooldown
- EUR/USD 12-09 08:40 price 1.08632 no_trade re-entry cooldown
- EUR/USD 12-09 08:41 price 1.08632 short conf 3: Price sits above key EMAs with neutral RSI; limiting downside momentum.
- EUR/GBP 12-09 08:39 price 0.83395 no_trade re-entry cooldown
- EUR/GBP 12-09 08:40 price 0.83395 no_trade re-entry cooldown
- EUR/GBP 12-09 08:41 price 0.83395 no_trade re-entry cooldown
