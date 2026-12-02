# Bot report (generated 2026-12-02 10:15 UTC)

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
| Bitcoin 15m | 12-02 10:15 | 1439 | 0 | 0 | 7 | 29 | -6.75 | yes |
| USD/JPY | 12-02 10:15 | 1378 | 2 | 0 | 56 | 30 | -0.99 |  |
| GBP/USD | 12-02 10:15 | 1378 | 3 | 0 | 49 | 35 | +0.21 | yes |
| EUR/USD | 12-02 10:15 | 1378 | 4 | 0 | 52 | 40 | +0.31 | yes |
| EUR/GBP | 12-02 10:15 | 1378 | 2 | 0 | 50 | 24 | -0.93 |  |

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
- USD/JPY: short -0.03%
- USD/JPY: long -0.08%
- USD/JPY: short -0.06%
- USD/JPY: long +0.16%
- USD/JPY totals: long 28 trades -0.56%, short 28 trades -0.42%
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
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.02%
- EUR/GBP: long -0.07%
- EUR/GBP: long -0.05%
- EUR/GBP totals: long 30 trades -0.71%, short 20 trades -0.21%

## Account (latest hourly snapshot)
- 2026-12-02 09:46 UTC AlpacaCrypto: balance 888.18, equity 976.38, free 888.18
- 2026-12-02 10:09 UTC Oanda: balance 693.0924, equity 693.0924, free 693.0924

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-02 07:15,GBP/USD,cover,3205,1.30224,1.3023,0.0046,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (0.1%)
- 2026-12-02 07:15,EUR/USD,cover,3209,1.08708,1.08717,0.0083,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-02 07:16,USD/JPY,buy,3211,160.742,160.753,0.0068,10000.0,,10000,filled,conf 2
- 2026-12-02 07:55,EUR/GBP,buy,3219,0.83458,0.83449,-0.0108,2500.0,,2500,filled,conf 4
- 2026-12-02 08:08,EUR/GBP,sell,broker,,0.83417,,,,,filled,closed by broker stop/TP; P/L -1.0517
- 2026-12-02 08:50,USD/JPY,sell,broker,,160.996,,,,,filled,closed by broker stop/TP; P/L 14.9419
- 2026-12-02 10:15,GBP/USD,buy,3227,1.30156,1.30159,0.0023,10000.0,,10000,filled,conf 2
- 2026-12-02 10:15,EUR/USD,buy,3237,1.08612,1.08614,0.0018,1250.0,,1250,filled,conf 3

## Recent Gemini decisions
- 2026-12-01 18:47,EUR/USD,short,short,1.08661,0.00016,1.086424,1.087292,1.088481,37.8,0.000683,3,4,a 0.19% fall (take profit) or a 0.13% rise (stop loss); set from recent volatility,Favorable trend ali
- 2026-12-02 07:16,USD/JPY,buy,long,160.742,0.015,160.7674,160.751,160.6773,49.8,0.0778,3,2,+0.15% (take profit) or -0.10% (stop loss); set from recent volatility,Price fell below EMA9 and EMA21 with RS
- 2026-12-02 07:55,EUR/GBP,buy,long,0.83458,0.00012,0.834561,0.834414,0.834383,60.0,0.00016,3,4,+0.06% (take profit) or -0.04% (stop loss); set from recent volatility,Bullish alignment and score 3; but 
- 2026-12-02 10:15,GBP/USD,buy,long,1.30156,0.00016,1.301811,1.301808,1.301961,45.0,0.000452,2,2,+0.10% (take profit) or -0.07% (stop loss); set from recent volatility,Downtrending price below all EMAs 
- 2026-12-02 10:15,EUR/USD,buy,long,1.08612,0.00014,1.086205,1.086161,1.086285,49.7,0.000545,2,3,+0.15% (take profit) or -0.10% (stop loss); set from recent volatility,Flat EMAs and neutral RSI suggest 

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-02 10:13 price 59610.32 holding -1.1%
- Bitcoin 15m 12-02 10:14 price 59605.0 holding -1.1%
- Bitcoin 15m 12-02 10:15 price 59566.71 holding -1.2%
- USD/JPY 12-02 10:13 price 161.286 no_trade re-entry cooldown
- USD/JPY 12-02 10:14 price 161.286 no_trade re-entry cooldown
- USD/JPY 12-02 10:15 price 161.426 no_trade re-entry cooldown
- GBP/USD 12-02 10:13 price 1.30162 no_trade re-entry cooldown
- GBP/USD 12-02 10:14 price 1.30162 no_trade re-entry cooldown
- GBP/USD 12-02 10:15 price 1.30156 buy conf 2: Downtrending price below all EMAs increases stop loss risk
- EUR/USD 12-02 10:13 price 1.08616 no_trade re-entry cooldown
- EUR/USD 12-02 10:14 price 1.08616 no_trade re-entry cooldown
- EUR/USD 12-02 10:15 price 1.08612 buy conf 3: Flat EMAs and neutral RSI suggest an uncertain range-bound coin flip | 1250 units 
- EUR/GBP 12-02 10:13 price 0.83446 no_trade re-entry cooldown
- EUR/GBP 12-02 10:14 price 0.83446 no_trade re-entry cooldown
- EUR/GBP 12-02 10:15 price 0.83446 no_trade re-entry cooldown
