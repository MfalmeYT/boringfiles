# Bot report (generated 2026-12-20 15:51 UTC)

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
| Bitcoin 15m | 12-20 15:51 | 1166 | 0 | 0 | 20 | 35 | -16.22 | yes |
| USD/JPY | 12-20 15:50 | 1166 | 0 | 1166 | 98 | 31 | -1.42 |  |
| GBP/USD | 12-20 15:50 | 1166 | 0 | 1166 | 95 | 36 | -0.29 |  |
| EUR/USD | 12-20 15:51 | 1166 | 0 | 1166 | 93 | 41 | +0.95 |  |
| EUR/GBP | 12-20 15:51 | 1166 | 0 | 1166 | 90 | 29 | -1.22 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1140 EUR/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1136 GBP/USD: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1135 USD/JPY: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x1119 EUR/GBP: OANDA position 401 [req #]: {"errorMessage":"Insufficient authorization to perform request."}
- x45 EUR/GBP: OANDA position 520: temporary gateway error (HTML page)
- x31 USD/JPY: OANDA position 520: temporary gateway error (HTML page)
- x29 GBP/USD: OANDA position 520: temporary gateway error (HTML page)
- x26 EUR/USD: OANDA position 520: temporary gateway error (HTML page)
- x1 GBP/USD: HTTPSConnectionPool(host='api-fxpractice.oanda.com'; port=443): Read timed out. (read timeout=20)
- x1 EUR/GBP: HTTPSConnectionPool(host='api-fxpractice.oanda.com'; port=443): Read timed out. (read timeout=20)

## OANDA 401 errors, last 24h
- count: 4530; request IDs for OANDA support: 97612433504663894, 115626832271877263, 61583636993540668, 115626832825672949, 115626833081590244, 115626833329122608, 115626833610215405, 115626833895501310, 115626834210154139, 61583639225131175

## Latest closed trades
- Bitcoin 15m: long -2.70%
- Bitcoin 15m: long +0.20%
- Bitcoin 15m: long +2.68%
- Bitcoin 15m: long -2.69%
- Bitcoin 15m: long +3.11%
- USD/JPY: long -0.05%
- USD/JPY: short +0.12%
- USD/JPY: short -0.05%
- USD/JPY: short -0.05%
- USD/JPY: long +0.21%
- USD/JPY totals: long 53 trades -0.66%, short 45 trades -0.75%
- GBP/USD: short -0.15%
- GBP/USD: long -0.24%
- GBP/USD: long -0.08%
- GBP/USD: long -0.20%
- GBP/USD: long -0.15%
- GBP/USD totals: long 45 trades -2.15%, short 50 trades +1.87%
- EUR/USD: long +0.19%
- EUR/USD: long +0.25%
- EUR/USD: long -0.06%
- EUR/USD: short +0.19%
- EUR/USD: short +0.18%
- EUR/USD totals: long 45 trades -0.26%, short 48 trades +1.21%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.09%
- EUR/GBP: short +0.10%
- EUR/GBP: short -0.06%
- EUR/GBP: short +0.04%
- EUR/GBP totals: long 53 trades -1.14%, short 37 trades -0.08%

## Account (latest hourly snapshot)
- 2026-12-20 15:51 UTC AlpacaCrypto: balance 883.47, equity 971.37, free 883.47
- 2026-12-19 15:19 UTC Oanda: balance 720.5103, equity 720.5103, free 720.5103

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-18 14:46,Bitcoin 15m,buy,7a2815f6-7cdd-4a11-a92b-03980232fbad,45119.335,45133.62,0.0317,0.000977078,,45,filled,conf 4
- 2026-12-18 16:49,EUR/USD,short,5811,1.06855,1.06883,0.0262,5000.0,,5000,filled,conf 4
- 2026-12-18 20:58,USD/JPY,sell,broker,,161.844,,,,,filled,closed by broker stop/TP; P/L 20.9193
- 2026-12-18 20:58,EUR/GBP,short,5817,0.83558,0.83541,-0.0203,10000.0,,10000,filled,conf 4
- 2026-12-18 21:30,EUR/USD,cover,5823,1.06659,1.06665,0.0056,5000.0,5000.0,,filled,WEEKEND FLATTEN (0.2%)
- 2026-12-18 21:30,EUR/GBP,cover,5827,0.83526,0.8353,0.0048,10000.0,10000.0,,filled,WEEKEND FLATTEN (0.0%)
- 2026-12-19 01:30,Bitcoin 15m,sell,721034bc-385d-4251-a09a-b50d8f447abb,46750.346,46637.78,-0.2408,0.000974635,0.000974635,,filled,TAKE PROFIT (3.6%)
- 2026-12-19 03:30,Bitcoin 15m,buy,5d166fe6-b480-4f8a-aebb-df38297a115d,46846.5105,46881.35,0.0744,0.000941483,,45,filled,conf 4

## Recent Gemini decisions
- 2026-12-18 13:55,EUR/GBP,short,short,0.83564,0.0001,0.836722,0.837331,0.837932,19.8,0.000446,2,2,a 0.16% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,RSI is extremely ove
- 2026-12-18 14:46,Bitcoin 15m,buy,long,45119.33,16.569,44475.228,44430.906,44606.113,68.0,244.358,3,4,+3.00% (take profit) or -2.00% (stop loss),Strong momentum and fresh crossover; but fast surge risk
- 2026-12-18 16:49,EUR/USD,short,short,1.06855,0.00014,1.068245,1.069088,1.070428,40.5,0.000804,3,4,a 0.23% fall (take profit) or a 0.15% rise (stop loss); set from recent volatility,Weak downtrend mome
- 2026-12-18 20:58,EUR/GBP,short,short,0.83558,0.00011,0.835723,0.835927,0.836527,37.3,0.00029,3,4,a 0.10% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Downtrend intact wit
- 2026-12-19 03:30,Bitcoin 15m,buy,long,46846.51,18.765,46738.509,46426.943,45911.036,65.1,272.256,3,4,+3.00% (take profit) or -2.00% (stop loss),Bullish EMA alignment and RSI support uptrend; but conso

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-20 15:47 price 46344.95 holding -1.1%
- Bitcoin 15m 12-20 15:49 price 46371.79 holding -1.1%
- Bitcoin 15m 12-20 15:51 price 46342.29 holding -1.1%
- USD/JPY 12-20 15:47 price  error OANDA position 401 [req 115626833773836182]: {"errorMessage":"Insufficient authorization t
- USD/JPY 12-20 15:48 price  error OANDA position 401 [req 97612435593918533]: {"errorMessage":"Insufficient authorization to
- USD/JPY 12-20 15:50 price  error OANDA position 401 [req 61583639116068914]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-20 15:47 price  error OANDA position 401 [req 97612435308639681]: {"errorMessage":"Insufficient authorization to
- GBP/USD 12-20 15:48 price  error OANDA position 401 [req 115626834138833298]: {"errorMessage":"Insufficient authorization t
- GBP/USD 12-20 15:50 price  error OANDA position 401 [req 61583639153821190]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-20 15:47 price  error OANDA position 401 [req 97612435350591970]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-20 15:48 price  error OANDA position 401 [req 79598037155760252]: {"errorMessage":"Insufficient authorization to
- EUR/USD 12-20 15:51 price  error OANDA position 401 [req 61583639187378866]: {"errorMessage":"Insufficient authorization to
- EUR/GBP 12-20 15:47 price  error OANDA position 401 [req 115626833895501310]: {"errorMessage":"Insufficient authorization t
- EUR/GBP 12-20 15:49 price  error OANDA position 401 [req 115626834210154139]: {"errorMessage":"Insufficient authorization t
- EUR/GBP 12-20 15:51 price  error OANDA position 401 [req 61583639225131175]: {"errorMessage":"Insufficient authorization to
