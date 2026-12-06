# Bot report (generated 2026-12-06 13:01 UTC)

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
| Bitcoin 15m | 12-06 13:01 | 1438 | 1 | 0 | 8 | 25 | -9.39 | yes |
| USD/JPY | 12-04 21:58 | 0 | 0 | 0 | 64 | 30 | -1.41 |  |
| GBP/USD | 12-04 21:58 | 0 | 0 | 0 | 59 | 36 | +0.19 |  |
| EUR/USD | 12-04 21:58 | 0 | 0 | 0 | 58 | 40 | +0.06 |  |
| EUR/GBP | 12-04 21:58 | 0 | 0 | 0 | 57 | 28 | -0.70 |  |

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
- Bitcoin 15m: long -2.45%
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.64%
- USD/JPY: short -0.11%
- USD/JPY: long +0.15%
- USD/JPY: short -0.08%
- USD/JPY: long -0.12%
- USD/JPY: short -0.03%
- USD/JPY totals: long 32 trades -0.79%, short 32 trades -0.62%
- GBP/USD: long -0.10%
- GBP/USD: long -0.07%
- GBP/USD: short +0.11%
- GBP/USD: short -0.14%
- GBP/USD: long -0.02%
- GBP/USD totals: long 28 trades -0.42%, short 31 trades +0.61%
- EUR/USD: short +0.07%
- EUR/USD: long -0.11%
- EUR/USD: short +0.17%
- EUR/USD: short -0.25%
- EUR/USD: long -0.11%
- EUR/USD totals: long 31 trades -0.58%, short 27 trades +0.64%
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.00%
- EUR/GBP: long +0.08%
- EUR/GBP: long +0.09%
- EUR/GBP: short -0.08%
- EUR/GBP totals: long 34 trades -0.54%, short 23 trades -0.16%

## Account (latest hourly snapshot)
- 2026-12-06 12:11 UTC AlpacaCrypto: balance 931.12, equity 977.5, free 931.12
- 2026-12-06 12:29 UTC Oanda: balance 729.7596, equity 729.7596, free 729.7596

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-04 14:09,EUR/USD,cover,broker,,1.08321,,,,,filled,closed by broker stop/TP; P/L 19.1000
- 2026-12-04 14:23,GBP/USD,buy,3827,1.29924,1.29789,-0.1039,10000.0,,10000,filled,conf 4
- 2026-12-04 16:30,USD/JPY,short,3837,160.635,160.627,-0.005,1250.0,,1250,filled,conf 4
- 2026-12-04 17:09,EUR/USD,buy,3871,1.08404,1.08416,0.0111,1250.0,,1250,filled,conf 4
- 2026-12-04 21:30,USD/JPY,cover,3878,160.691,160.696,0.0031,1250.0,1250.0,,filled,WEEKEND FLATTEN (-0.0%)
- 2026-12-04 21:30,GBP/USD,sell,3882,1.29898,1.29879,-0.0146,10000.0,10000.0,,filled,WEEKEND FLATTEN (0.1%)
- 2026-12-04 21:30,EUR/USD,sell,3886,1.0829,1.08285,-0.0046,1250.0,1250.0,,filled,WEEKEND FLATTEN (-0.1%)
- 2026-12-06 13:01,Bitcoin 15m,buy,e09ba819-b835-419d-8144-fab84e674807,46281.0545,46240.6,-0.0874,0.000954111,,45,filled,conf 4

## Recent Gemini decisions
- 2026-12-04 16:30,USD/JPY,short,short,160.635,0.014,160.6204,160.725,160.8183,42.5,0.1265,3,4,a 0.24% fall (take profit) or a 0.16% rise (stop loss); set from recent volatility,Favorable alignment and 
- 2026-12-04 17:09,EUR/USD,buy,long,1.08404,0.00015,1.083598,1.082794,1.081935,61.0,0.000941,3,4,+0.26% (take profit) or -0.17% (stop loss); set from recent volatility,Solid uptrend alignment; but momen
- 2026-12-06 12:31,Bitcoin 15m,gemini_hold,long,45835.25,10.61,45207.386,44755.491,44246.453,81.8,335.955,2,2,+3.00% (take profit) or -2.00% (stop loss),RSI extremely overbought at 81.8 after a steep up
- 2026-12-06 12:46,Bitcoin 15m,gemini_hold,long,46993.97,10.291,45770.462,45065.217,44389.179,85.3,427.258,2,2,+3.00% (take profit) or -2.00% (stop loss),Extremely overbought RSI 85.3 after parabolic mo
- 2026-12-06 13:01,Bitcoin 15m,buy,long,46281.05,14.004,45785.449,45130.694,44431.0,69.7,442.848,3,4,+3.00% (take profit) or -2.00% (stop loss),Strong uptrend intact despite recent mild pull-back from p

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-06 12:59 price 46569.82 no_trade Gemini cooldown
- Bitcoin 15m 12-06 13:00 price 46450.3 no_trade Gemini cooldown
- Bitcoin 15m 12-06 13:01 price 46281.05 buy conf 4: Strong uptrend intact despite recent mild pull-back from peak
- USD/JPY 12-04 21:56 price 160.748 no_trade no new entries before weekend
- USD/JPY 12-04 21:57 price 160.748 no_trade no new entries before weekend
- USD/JPY 12-04 21:58 price 160.748 no_trade no new entries before weekend
- GBP/USD 12-04 21:56 price 1.29866 no_trade no new entries before weekend
- GBP/USD 12-04 21:57 price 1.29866 no_trade no new entries before weekend
- GBP/USD 12-04 21:58 price 1.29866 no_trade no new entries before weekend
- EUR/USD 12-04 21:56 price 1.0826 no_trade no new entries before weekend
- EUR/USD 12-04 21:57 price 1.0826 no_trade no new entries before weekend
- EUR/USD 12-04 21:58 price 1.0826 no_trade no new entries before weekend
- EUR/GBP 12-04 21:56 price 0.83366 no_trade no new entries before weekend
- EUR/GBP 12-04 21:57 price 0.83366 no_trade no new entries before weekend
- EUR/GBP 12-04 21:58 price 0.83366 no_trade no new entries before weekend
