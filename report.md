# Bot report (generated 2026-12-01 09:34 UTC)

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
| Bitcoin 15m | 12-01 09:34 | 1439 | 1 | 0 | 7 | 29 | -6.75 | yes |
| USD/JPY | 12-01 09:34 | 1378 | 3 | 0 | 54 | 30 | -1.08 |  |
| GBP/USD | 12-01 09:34 | 1378 | 3 | 0 | 47 | 34 | +0.20 |  |
| EUR/USD | 12-01 09:34 | 1378 | 3 | 1 | 49 | 43 | +0.59 |  |
| EUR/GBP | 12-01 09:34 | 1378 | 3 | 0 | 48 | 25 | -0.81 |  |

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
- USD/JPY: short -0.09%
- USD/JPY: long -0.08%
- USD/JPY: long -0.08%
- USD/JPY: short -0.03%
- USD/JPY: long -0.08%
- USD/JPY totals: long 27 trades -0.72%, short 27 trades -0.36%
- GBP/USD: long -0.06%
- GBP/USD: short +0.14%
- GBP/USD: short +0.17%
- GBP/USD: short -0.07%
- GBP/USD: long +0.15%
- GBP/USD totals: long 23 trades -0.22%, short 24 trades +0.43%
- EUR/USD: short +0.08%
- EUR/USD: short -0.04%
- EUR/USD: short +0.14%
- EUR/USD: short -0.12%
- EUR/USD: long +0.13%
- EUR/USD totals: long 27 trades -0.25%, short 22 trades +0.84%
- EUR/GBP: short +0.10%
- EUR/GBP: long -0.04%
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.02%
- EUR/GBP totals: long 28 trades -0.60%, short 20 trades -0.21%

## Account (latest hourly snapshot)
- 2026-12-01 09:11 UTC AlpacaCrypto: balance 888.18, equity 977.63, free 888.18
- 2026-12-01 09:34 UTC Oanda: balance 696.8976, equity 696.8976, free 696.8976

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-01 02:31,USD/JPY,cover,2930,159.656,159.669,0.0081,2500.0,2500.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-01 02:32,Bitcoin 15m,buy,315af569-ddb0-40c8-9181-e44315d6a539,60254.6,60279.133,0.0407,0.000732285,,45,filled,conf 4
- 2026-12-01 07:32,USD/JPY,buy,2936,159.868,159.844,-0.015,5000.0,,5000,filled,conf 4
- 2026-12-01 07:32,EUR/USD,sell,broker,,1.08979,,,,,filled,closed by broker stop/TP; P/L 13.4000
- 2026-12-01 07:39,GBP/USD,sell,broker,,1.30585,,,,,filled,closed by broker stop/TP; P/L 9.3000
- 2026-12-01 07:39,EUR/GBP,buy,2944,0.8348,0.83501,0.0252,5000.0,,5000,filled,conf 4
- 2026-12-01 07:45,USD/JPY,sell,broker,,159.741,,,,,filled,closed by broker stop/TP; P/L -3.2561
- 2026-12-01 07:50,EUR/GBP,sell,broker,,0.83467,,,,,filled,closed by broker stop/TP; P/L -2.2434

## Recent Gemini decisions
- 2026-11-30 21:58,EUR/USD,buy,long,1.08838,0.00017,1.088465,1.08846,1.089096,46.8,0.000447,2,3,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,Downtrend price below EMAs counters
- 2026-12-01 01:01,USD/JPY,short,short,159.606,0.015,159.5902,159.5978,159.6096,50.8,0.0463,3,4,a 0.09% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Short indicators align;
- 2026-12-01 02:32,Bitcoin 15m,buy,long,60254.6,21.448,59714.251,59402.373,59192.114,69.5,294.026,3,4,+3.00% (take profit) or -2.00% (stop loss),Strong bullish momentum but RSI nearing overbought area n
- 2026-12-01 07:32,USD/JPY,buy,long,159.868,0.014,159.869,159.7959,159.719,65.3,0.0511,3,4,+0.10% (take profit) or -0.06% (stop loss); set from recent volatility,Uptrend intact despite minor pullback; R
- 2026-12-01 07:39,EUR/GBP,buy,long,0.8348,0.00012,0.8346,0.83458,0.834637,61.0,0.000169,3,4,+0.06% (take profit) or -0.04% (stop loss); set from recent volatility,Fresh bullish crossover with upward mo

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-01 09:32 price 61025.68 holding 1.2%
- Bitcoin 15m 12-01 09:33 price 61011.98 holding 1.2%
- Bitcoin 15m 12-01 09:34 price 61200.32 holding 1.5%
- USD/JPY 12-01 09:32 price 159.752 no_trade re-entry cooldown
- USD/JPY 12-01 09:33 price 159.752 no_trade re-entry cooldown
- USD/JPY 12-01 09:34 price 159.752 no_trade re-entry cooldown
- GBP/USD 12-01 09:32 price 1.30792 no_trade re-entry cooldown
- GBP/USD 12-01 09:33 price 1.30792 no_trade re-entry cooldown
- GBP/USD 12-01 09:34 price 1.30792 no_trade re-entry cooldown
- EUR/USD 12-01 09:32 price 1.09142 no_trade re-entry cooldown
- EUR/USD 12-01 09:33 price 1.09142 no_trade re-entry cooldown
- EUR/USD 12-01 09:34 price 1.09142 no_trade re-entry cooldown
- EUR/GBP 12-01 09:32 price 0.83448 no_trade no long or short setup
- EUR/GBP 12-01 09:33 price 0.83448 no_trade no long or short setup
- EUR/GBP 12-01 09:34 price 0.83448 no_trade no long or short setup
