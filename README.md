# Geometric Brownian Motion Simulator

An interactive simulator for visualising asset price paths under the Geometric Brownian Motion model — the mathematical backbone of Black-Scholes and much of classical quantitative finance.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange) ![Libraries](https://img.shields.io/badge/numpy%20%7C%20pandas%20%7C%20matplotlib%20%7C%20ipywidgets-lightgrey)

---

## The Model

**Continuous form:**

$$\frac{dS_t}{S_t} = (r + \sigma\lambda)\,dt + \sigma\,dW_t$$

**Discrete simulation (Euler–Maruyama):**

$$\frac{S_{t+dt} - S_t}{S_t} = \mu\,dt + \sigma\sqrt{dt}\,\xi_t, \qquad \xi_t \sim \mathcal{N}(0,1)$$

| Parameter | Meaning |
|-----------|---------|
| $S_t$ | Asset price at time $t$ |
| $\mu = r + \sigma\lambda$ | Drift / expected return |
| $r$ | Risk-free rate |
| $\lambda$ | Sharpe ratio (market price of risk) |
| $\sigma$ | Volatility (annualised) |
| $\xi_t$ | i.i.d. standard normal shock |

Each simulated path's percentage return at every timestep equals the expected drift $\mu$ plus a volatility-scaled random shock — exactly how equity returns are modelled in the Black-Scholes framework.

---

## Features

- **Monte Carlo path simulation** — generates $N$ independent GBM price paths over a user-defined horizon
- **Interactive parameter controls** via `ipywidgets` sliders (no code changes needed):
  - Drift $\mu$ (−20% to +20%)
  - Volatility $\sigma$ (0% to 50%)
  - Simulation horizon (1–30 years)
  - Number of paths (1–1,000)
  - Starting price $S_0$
- **Dual-panel visualisation** — price paths on the left, terminal wealth distribution histogram on the right, sharing a common price axis
- **Analytical baseline** — dashed horizontal line marking the initial price for immediate gain/loss reference

---

## Getting Started

### Prerequisites

```bash
pip install numpy pandas matplotlib ipywidgets
```

### Run

```bash
git clone https://github.com/<your-username>/gbm-simulator.git
cd gbm-simulator
jupyter notebook interactive_gbm_simulator.ipynb
```

Run all cells. The final cell renders the interactive widget — use the sliders to explore how drift and volatility shape the distribution of outcomes.

---

## Key Findings / Observations

- Higher $\sigma$ widens the terminal wealth distribution and produces more extreme paths — fat tails emerge even under Gaussian shocks when compounded over time
- Even with positive drift, a significant fraction of paths finish below the starting price, illustrating that **expected return ≠ median return** under log-normal dynamics (the volatility drag effect: $\text{median} \approx S_0 e^{(\mu - \sigma^2/2)T}$)
- As the number of paths increases, the histogram converges to the theoretical log-normal distribution

---

## Project Structure

```
gbm-simulator/
├── interactive_gbm_simulator.ipynb   # Main notebook
└── README.md
```

---

## Next Steps

This simulator is the foundation for a broader quant finance project series:

- [ ] Overlay the theoretical log-normal PDF on the terminal wealth histogram
- [ ] Add a Sharpe ratio / risk-premium decomposition panel
- [ ] Extend to mean-reverting processes (Ornstein–Uhlenbeck) for comparison
- [ ] Parameter estimation from real OHLCV data (historical $\mu$, $\sigma$)

---

## References

- Hull, J. C. — *Options, Futures, and Other Derivatives*
- Shreve, S. — *Stochastic Calculus for Finance II*
- Black, F. & Scholes, M. (1973) — *The Pricing of Options and Corporate Liabilities*
