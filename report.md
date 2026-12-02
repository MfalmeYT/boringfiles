# Bot report (generated 2026-12-02 07:55 UTC)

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
| Bitcoin 15m | 12-02 07:55 | 1438 | 0 | 0 | 7 | 29 | -6.75 | yes |
| USD/JPY | 12-02 07:55 | 1377 | 2 | 0 | 55 | 29 | -1.14 | yes |
| GBP/USD | 12-02 07:55 | 1377 | 2 | 0 | 49 | 35 | +0.21 |  |
| EUR/USD | 12-02 07:55 | 1377 | 3 | 0 | 52 | 40 | +0.31 |  |
| EUR/GBP | 12-02 07:55 | 1377 | 2 | 0 | 49 | 24 | -0.88 | yes |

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
- 2026-12-02 07:12 UTC Oanda: balance 670.5522, equity 680.2147, free 2.0287
- 2026-12-02 07:48 UTC AlpacaCrypto: balance 888.18, equity 976.37, free 888.18

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-01 14:07,GBP/USD,short,2984,1.3038,1.30325,-0.0422,10000.0,,10000,filled,conf 2
- 2026-12-01 15:15,EUR/USD,short,2994,1.08605,1.08595,-0.0092,1250.0,,1250,filled,conf 2
- 2026-12-01 15:47,EUR/USD,cover,broker,,1.08762,,,,,filled,closed by broker stop/TP; P/L -2.0875
- 2026-12-01 18:47,EUR/USD,short,3198,1.08661,1.08649,-0.011,1250.0,,1250,filled,conf 4
- 2026-12-02 07:15,GBP/USD,cover,3205,1.30224,1.3023,0.0046,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (0.1%)
- 2026-12-02 07:15,EUR/USD,cover,3209,1.08708,1.08717,0.0083,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-02 07:16,USD/JPY,buy,3211,160.742,160.753,0.0068,10000.0,,10000,filled,conf 2
- 2026-12-02 07:55,EUR/GBP,buy,3219,0.83458,0.83449,-0.0108,2500.0,,2500,filled,conf 4

## Recent Gemini decisions
- 2026-12-01 14:07,GBP/USD,short,short,1.3038,0.00016,1.305474,1.306239,1.306033,26.8,0.000762,2,2,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,RSI at 26.8 indicate
- 2026-12-01 15:15,EUR/USD,short,short,1.08605,0.00016,1.08885,1.089902,1.090064,17.3,0.000764,2,2,a 0.21% fall (take profit) or a 0.14% rise (stop loss); set from recent volatility,RSI at 17.3 signals 
- 2026-12-01 18:47,EUR/USD,short,short,1.08661,0.00016,1.086424,1.087292,1.088481,37.8,0.000683,3,4,a 0.19% fall (take profit) or a 0.13% rise (stop loss); set from recent volatility,Favorable trend ali
- 2026-12-02 07:16,USD/JPY,buy,long,160.742,0.015,160.7674,160.751,160.6773,49.8,0.0778,3,2,+0.15% (take profit) or -0.10% (stop loss); set from recent volatility,Price fell below EMA9 and EMA21 with RS
- 2026-12-02 07:55,EUR/GBP,buy,long,0.83458,0.00012,0.834561,0.834414,0.834383,60.0,0.00016,3,4,+0.06% (take profit) or -0.04% (stop loss); set from recent volatility,Bullish alignment and score 3; but 

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-02 07:53 price 60016.52 holding -0.4%
- Bitcoin 15m 12-02 07:54 price 60060.5 holding -0.4%
- Bitcoin 15m 12-02 07:55 price 60085 holding -0.3%
- USD/JPY 12-02 07:53 price 160.816 holding 0.0%
- USD/JPY 12-02 07:54 price 160.816 holding 0.0%
- USD/JPY 12-02 07:55 price 160.816 holding 0.0%
- GBP/USD 12-02 07:53 price 1.30194 no_trade re-entry cooldown
- GBP/USD 12-02 07:54 price 1.30194 no_trade re-entry cooldown
- GBP/USD 12-02 07:55 price 1.30194 no_trade re-entry cooldown
- EUR/USD 12-02 07:53 price 1.08656 no_trade re-entry cooldown
- EUR/USD 12-02 07:54 price 1.08656 no_trade re-entry cooldown
- EUR/USD 12-02 07:55 price 1.08656 no_trade re-entry cooldown
- EUR/GBP 12-02 07:53 price 0.83458 no_trade spread 0.00015 too wide vs target
- EUR/GBP 12-02 07:54 price 0.83458 no_trade spread 0.00015 too wide vs target
- EUR/GBP 12-02 07:55 price 0.83458 buy conf 4: Bullish alignment and score 3; but momentum stalled at high. | 2500 units (reduced
