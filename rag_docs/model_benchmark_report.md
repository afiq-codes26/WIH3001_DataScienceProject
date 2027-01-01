# Greater KL Rail Ridership Model Benchmark Report

## Executive Summary & Model Selection
The GRU (Gated Recurrent Unit) model was selected to power the dashboard's ridership forecasts because it achieved the best overall performance on the 10% chronological test set (original passenger scale): Average RMSE of 921.39, Average MAE of 392.94, and R2 of 0.959.

## GRU (Selected Dashboard Model)
GRU achieved the lowest Average RMSE (921.39), lowest Average MAE (392.94), and highest R2 (0.959). On arriving ridership specifically, GRU outperformed LSTM cleanly with RMSE 990.14 (vs. LSTM 1020.74), MAE 392.73 (vs. LSTM 406.71), and MAPE 11.11% (vs. LSTM 11.92%). It also used a more compact hidden state (32 units vs. LSTM's 64), giving faster inference and lower overfitting risk.

## LSTM (Baseline)
LSTM achieved Average RMSE of 925.45 and R2 of 0.959, placing a close second to GRU overall.

## TCN (Temporal Convolutional Network)
TCN achieved Average RMSE of 1100.98 and R2 of 0.942. It was slower to train and less accurate than both GRU and LSTM on daily station-level ridership.

## ST-GNN (Original vs. Improved Residual)
The original ST-GNN suffered from severe spatial over-smoothing (R2 of 0.720) because aggregating normalized neighbor features washed out each station's own signal. Adding a residual self-connection dramatically improved performance to R2 of 0.919 and Average RMSE of 1297.53. While the improved ST-GNN trained much faster than GRU, its RMSE remained roughly 41% higher than GRU's.

## Methodology & Scope
All models were evaluated using a strict 80/10/10 chronological split across 165 standardized Greater KL rail stations. The Shah Alam (SA) line was excluded as out of scope. Features included Malaysia public holidays and weekends (isHoliday), cyclical calendar encodings (dow_sin, dow_cos, month_sin, month_cos), station attributes (is_interchange, isCityCenter), and OSMnx spatial densities (commercial, educational, residential).