# monte-carlo-stock-simulator
1-year Monte Carlo stock price simulation for AAPL using Geometric Brownian Motion in Python.
# Monte Carlo Stock Simulator (AAPL)

A Python project that models 1,000 possible 1-year forward price paths for Apple (`AAPL`) using Geometric Brownian Motion (GBM) and 2 years of historical market data.

![Monte Carlo Simulation Chart](monte_carlo_simulation_chart.png)

## Methodology
- **Data Source:** 2 years of daily closing prices pulled via `yfinance`.
- **Calibration:** Calculated daily log returns to estimate historical drift (μ) and volatility (σ).
- **Simulation:** Vectorized NumPy matrix generating 1,000 random paths across 252 trading days.

## Key Results
- **Starting Price:** $354.00
- **Median 1-Year Projection:** $435.24 (+22.95%)
- **90% Confidence Range:** $269.38 (5th pct) to $702.04 (95th pct)

## How to Run
```bash
pip install numpy pandas matplotlib yfinance
python simulation.py
