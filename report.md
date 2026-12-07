# Bot report (generated 2026-12-07 07:02 UTC)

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
| Bitcoin 15m | 12-07 07:01 | 1438 | 1 | 0 | 9 | 33 | -6.88 |  |
| USD/JPY | 12-07 07:01 | 482 | 2 | 1 | 66 | 29 | -1.53 |  |
| GBP/USD | 12-07 07:01 | 482 | 1 | 0 | 60 | 35 | +0.17 |  |
| EUR/USD | 12-07 07:01 | 482 | 2 | 0 | 60 | 38 | -0.05 |  |
| EUR/GBP | 12-07 07:02 | 482 | 1 | 0 | 57 | 28 | -0.70 | yes |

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
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long +2.51%
- USD/JPY: short -0.08%
- USD/JPY: long -0.12%
- USD/JPY: short -0.03%
- USD/JPY: long -0.04%
- USD/JPY: long -0.08%
- USD/JPY totals: long 34 trades -0.91%, short 32 trades -0.62%
- GBP/USD: long -0.07%
- GBP/USD: short +0.11%
- GBP/USD: short -0.14%
- GBP/USD: long -0.02%
- GBP/USD: short -0.02%
- GBP/USD totals: long 28 trades -0.42%, short 32 trades +0.59%
- EUR/USD: short +0.17%
- EUR/USD: short -0.25%
- EUR/USD: long -0.11%
- EUR/USD: short -0.07%
- EUR/USD: short -0.03%
- EUR/USD totals: long 31 trades -0.58%, short 29 trades +0.53%
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.00%
- EUR/GBP: long +0.08%
- EUR/GBP: long +0.09%
- EUR/GBP: short -0.08%
- EUR/GBP totals: long 34 trades -0.54%, short 23 trades -0.16%

## Account (latest hourly snapshot)
- 2026-12-07 06:11 UTC Oanda: balance 712.3660, equity 714.2800, free 21.0725
- 2026-12-07 06:52 UTC AlpacaCrypto: balance 932.19, equity 977.91, free 932.19

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-07 01:07,USD/JPY,sell,broker,,160.62,,,,,filled,closed by broker stop/TP; P/L -7.2936
- 2026-12-07 01:07,EUR/GBP,short,3908,0.8336,0.8337,0.012,10000.0,,10000,filled,conf 3
- 2026-12-07 05:12,Bitcoin 15m,sell,3fb9d3ca-6fd0-4cf7-8922-e27dfb0b8dc2,47673.2875,47607.2,-0.1386,0.000951725,0.000951725,,filled,TAKE PROFIT (3.1%)
- 2026-12-07 05:30,GBP/USD,cover,3946,1.29888,1.29895,0.0054,2500.0,2500.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-07 05:43,USD/JPY,buy,3952,160.806,160.823,0.0106,2500.0,,2500,filled,conf 2
- 2026-12-07 05:43,EUR/USD,short,3962,1.08254,1.0821,-0.0406,1250.0,,1250,filled,conf 2
- 2026-12-07 06:21,EUR/USD,cover,broker,,1.08288,,,,,filled,closed by broker stop/TP; P/L -0.9750
- 2026-12-07 06:44,USD/JPY,sell,broker,,160.685,,,,,filled,closed by broker stop/TP; P/L -2.1684

## Recent Gemini decisions
- 2026-12-06 23:03,EUR/USD,short,short,1.08225,0.00035,1.082468,1.082683,1.082451,42.9,0.000487,3,4,a 0.13% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Downtrend intact wi
- 2026-12-07 01:02,GBP/USD,short,short,1.29868,0.00032,1.29863,1.298724,1.298326,49.6,0.000493,2,3,a 0.11% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Mixed EMAs; neutral 
- 2026-12-07 01:07,EUR/GBP,short,short,0.8336,0.00017,0.833533,0.833535,0.833714,51.3,0.000264,3,3,a 0.10% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Flat EMAs and neutra
- 2026-12-07 05:43,USD/JPY,buy,long,160.806,0.025,160.8631,160.8446,160.8005,47.5,0.069,3,2,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Downtrend intact with price falling bel
- 2026-12-07 05:43,EUR/USD,short,short,1.08254,0.00028,1.082191,1.082235,1.0823,54.5,0.000391,2,2,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Price rose above EMAs

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-07 06:59 price 48061.37 no_trade re-entry cooldown
- Bitcoin 15m 12-07 07:00 price 48090.84 no_trade re-entry cooldown
- Bitcoin 15m 12-07 07:01 price 48172.02 no_trade re-entry cooldown
- USD/JPY 12-07 06:59 price 160.702 no_trade re-entry cooldown
- USD/JPY 12-07 07:00 price 160.73 no_trade re-entry cooldown
- USD/JPY 12-07 07:01 price  error OANDA candles 504: temporary gateway error (HTML page)
- GBP/USD 12-07 06:59 price 1.2991 no_trade re-entry cooldown
- GBP/USD 12-07 07:00 price 1.29902 no_trade re-entry cooldown
- GBP/USD 12-07 07:01 price 1.29902 no_trade re-entry cooldown
- EUR/USD 12-07 06:59 price 1.08289 no_trade re-entry cooldown
- EUR/USD 12-07 07:00 price 1.08263 no_trade re-entry cooldown
- EUR/USD 12-07 07:01 price 1.08263 no_trade re-entry cooldown
- EUR/GBP 12-07 06:59 price 0.83355 holding SHORT 0.0%
- EUR/GBP 12-07 07:00 price 0.83342 holding SHORT 0.0%
- EUR/GBP 12-07 07:02 price 0.83342 holding SHORT 0.0%
