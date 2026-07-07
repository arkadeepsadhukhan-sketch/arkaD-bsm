# Black-Scholes Model Trading Analysis

A comprehensive implementation of the Black-Scholes option pricing model with Monte Carlo simulations and trading strategy backtesting.

## Overview

This project demonstrates the application of the **Black-Scholes Model** for European call option pricing and combines it with Monte Carlo simulations to analyze trading strategies. The code simulates stock price movements using Geometric Brownian Motion (GBM) and evaluates the profitability of options trading over time.

## Contents

- **Black_Scholes_Model.ipynb** - Main Jupyter notebook containing all analysis and implementations

## Key Features

### 1. Black-Scholes Pricing Function
Calculates the theoretical price of a European call option using the Black-Scholes formula.

**Parameters:**
- `s` - Current stock price
- `k` - Strike price
- `t` - Time to maturity (in years)
- `r` - Risk-free interest rate
- `v` - Volatility (standard deviation of returns)

**Example:** `bsm(100, 100, 1, 0.05, 0.3)` returns ~14.23 (option price)

### 2. Price Path Simulation
Uses Geometric Brownian Motion to simulate a stock's price movement over one year, visualizing:
- The simulated price path
- The strike price (as a horizontal line)
- Profit/Loss (P/L) at expiration

### 3. Monte Carlo Simulation
Runs 100,000 trials to estimate the average profit/loss from buying a single call option, accounting for:
- Random price fluctuations
- Option premium paid upfront
- Payoff at expiration

### 4. Long-term Portfolio Growth Analysis
Simulates 100,000 sequential option trades and tracks cumulative portfolio growth over time, showing:
- How consistent trading edges compound
- Long-term profitability potential
- Portfolio equity curve

## Dependencies

```
python 3.x
scipy
numpy
matplotlib
qfin (Quantitative Finance Library)
```

### Installation

To run the notebook, ensure you have the required packages:

```bash
pip install scipy numpy matplotlib qfin
```

## Mathematical Background

### Black-Scholes Formula

The price of a European call option is given by:

```
C = S₀ * N(d₁) - K * e^(-rT) * N(d₂)

where:
d₁ = [ln(S₀/K) + (r + σ²/2)T] / (σ√T)
d₂ = d₁ - σ√T

S₀ = Current stock price
K = Strike price
r = Risk-free rate
T = Time to maturity
σ = Volatility
N(x) = Cumulative standard normal distribution
```

### Geometric Brownian Motion

Stock price movements are modeled as:

```
dS = μS dt + σS dW

μ = drift (expected return)
σ = volatility
dW = Wiener process increment
```

## Usage

Open the notebook in Jupyter and run cells sequentially:

1. **Cell 1:** Loads required libraries and defines the BSM pricing function
2. **Cell 2:** Installs the qfin library
3. **Cell 3:** Simulates a single price path and visualizes option P/L
4. **Cell 4:** Runs Monte Carlo simulation for average P/L estimation
5. **Cell 5:** Simulates long-term trading strategy and displays portfolio growth

## Example Output

- **Option Premium:** $14.23 (for ATM call with 30% volatility)
- **Single Trial Average P/L:** +$77.68 (from 100,000 simulations)
- **Long-term Growth:** Cumulative profit curve showing portfolio equity development

## Key Insights

- The model assumes European-style options (exercisable only at expiration)
- Volatility is a critical input - higher volatility increases option value
- Monte Carlo simulations validate theoretical pricing against empirical outcomes
- Trading edges, when consistent, compound significantly over time

## Author

Arkadeep Sadhukhan

## License

Open source - feel free to use and modify

## Disclaimer

This project is for educational purposes only. Options trading involves substantial risk. Always consult with a financial advisor before making trading decisions.

## References

- Black-Scholes-Merton Model: Foundational options pricing theory
- Geometric Brownian Motion: Standard model for stock price dynamics
- Monte Carlo Methods: Computational technique for risk analysis
