## **Product Requirements Document (PRD): NIFTY 50 Intraday Pullback System**

**Version:** 1.0
**Date:** 2025-11-01
**Author:** Karanvir

### **1. Vision & Goals**

*   **Vision:** To create a fully automated, quantitatively-backed day trading system for the NIFTY 50 that executes a mean reversion strategy with positive expectancy.
*   **Primary Goal:** Identify and profit from short-term pullbacks within a broader intraday uptrend.
*   **Success Metrics:**
    *   **Expectancy > 0**
    *   **Profit Factor > 1.1**
    *   **Maximum Drawdown < 8%**
    *   **Win Rate > 45%**

### **2. System Overview & Core Hypothesis**

*   **Hypothesis:** "In an intraday uptrend, short-term oversold conditions (as defined by RSI and Bollinger Bands) on the 5-minute chart present high-probability, mean-reversion long entry opportunities."
*   **Instrument:** NIFTY 50 Index (or Futures) - `NSEI` or `NIFTY`
*   **Timeframes:**
    *   **Primary (Execution):** 5-minute
    *   **Secondary (Trend Filter):** 1-hour

### **3. Detailed Functional Requirements**

#### **3.1. Data Acquisition & Preprocessing**
*   **REQ-DATA-01:** Source historical OHLCV (Open, High, Low, Close, Volume) data for `NIFTY 50`.
*   **REQ-DATA-02:** Data must be available for both 1-hour and 5-minute timeframes.
*   **REQ-DATA-03:** Data range: Last 2 years (minimum).
*   **REQ-DATA-04:** Data must be cleaned (handle missing values, outliers).

#### **3.2. Indicator Calculation**
*   **REQ-IND-01:** Calculate 20-period and 50-period Exponential Moving Averages (EMA) on the 1-hour data.
*   **REQ-IND-02:** Calculate the following on the 5-minute data:
    *   14-period RSI
    *   20-period Bollinger Bands (Simple Moving Average, 2 standard deviations).

#### **3.3. Strategy Logic**
*   **REQ-LOGIC-01: Trend Filter (MUST be true for any trade):**
    *   `1_hour_EMA_20 > 1_hour_EMA_50`
*   **REQ-LOGIC-02: Entry Signal (All conditions must be true on a 5-minute candle):**
    *   `rsi_14 < 35`
    *   `candle_low <= lower_bb`
    *   *Wait for confirmation candle:* A subsequent 5-minute candle closes `> lower_bb`.
    *   **ENTRY:** Long position on the *close* of this confirmation candle.
*   **REQ-LOGIC-03: Exit Logic:**
    *   **Stop-Loss (REQ-EXIT-01):** Hard stop at `entry_price * (1 - 0.004)` (0.4% below entry).
    *   **Profit Target (REQ-EXIT-02):** Target at `entry_price * (1 + 0.008)` (0.8% above entry). *(We will test other options later)*.

#### **3.4. Backtest Simulation**
*   **REQ-SIM-01:** Iterate through the 5-minute data, checking conditions for each candle.
*   **REQ-SIM-02:** Once entered, track the position until either Stop-Loss or Profit Target is hit.
*   **REQ-SIM-03:** Assume only one active position at a time.
*   **REQ-SIM-04:** Model transaction costs (a fixed ₹50 per trade is a good start for simulation).

#### **3.5. Performance Analysis & Reporting**
*   **REQ-PERF-01:** Generate a trade log (CSV) with details for every trade.
*   **REQ-PERF-02:** Calculate key performance indicators (KPIs).

---

## **Coding & Backtesting Checklist**

### **Phase 1: Environment & Data Setup**
- [ ] **Set up Python environment** (Jupyter Notebook recommended for analysis).
- [ ] **Install necessary libraries:** `pandas`, `numpy`, `matplotlib`, `yfinance`/`nsepy`/`pyti` (for RSI/BB calculations).
- [ ] **Acquire 2 years of 1-hour and 5-minute NIFTY 50 data.**
- [ ] **Merge and clean the data.** Ensure no gaps or NaN values in the price series.

### **Phase 2: Core Indicator Calculation**
- [ ] **Calculate 1-hour EMAs:** Add `ema_20_1h` and `ema_50_1h` columns to the 1-hour dataframe.
- [ ] **Calculate 5-minute Indicators:** On the 5-min dataframe, add:
    - [ ] `rsi_14`
    - [ ] `bb_upper`, `bb_middle`, `bb_lower` (Bollinger Bands).

### **Phase 3: Strategy Logic Implementation**
- [ ] **Create a `trend_filter` column** on the 5-min data. (Hint: You will need to merge/forward-fill the 1-hour trend signal down to the 5-minute data).
- [ ] **Create an `entry_signal` column** that is `True` when all entry conditions are met on a 5-minute candle.
- [ ] **Create a `confirmation_signal` column** that flags the candle *after* an entry signal where the close is above the lower BB.
- [ ] **Code the trade simulation loop:**
    - [ ] Iterate through the 5-minute dataframe.
    - [ ] When `confirmation_signal` is `True` and no trade is active, **enter a long trade** at the close price.
    - [ ] Set `stop_loss_price` and `target_price` for the trade.
    - [ ] For subsequent candles, check if `low <= stop_loss_price` (stop out) or `high >= target_price` (take profit).
    - [ ] Record the trade exit.

### **Phase 4: Performance Analysis & Output**
- [ ] **Generate a `trades_list` DataFrame** with at least these columns: `entry_time`, `entry_price`, `exit_time`, `exit_price`, `exit_type`, `pnl`.
- [ ] **Calculate KPIs:**
    - [ ] **Total Trades**
    - [ ] **Win Rate** = (Winning Trades / Total Trades) * 100
    - [ ] **Average Win & Average Loss**
    - [ ] **Largest Winning & Losing Trade**
    - [ ] **Profit Factor** = Gross Profit / Gross Loss
    - [ ] **Expectancy** = (Win Rate * Avg Win) - (Loss Rate * Avg Loss)
    - [ ] **Max Drawdown**
- [ ] **Generate basic plots:**
    - [ ] Equity Curve
    - [ ] Drawdown Curve
    - [ ] Monthly Returns Heatmap

### **Phase 5: Review & Iteration**
- [ ] **Analyze the results.** Does the system meet the success metrics?
- [ ] **Review the trade log.** Look for clusters of losses/wins. Any patterns?
- [ ] **Formulate hypotheses for V1.1** (e.g., "Would a different RSI threshold improve results?").
