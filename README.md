# MA 473 — Computational Finance (2025)
### IIT Guwahati | Mathematics and Computing

This repository contains implementations for all 12 laboratory assignments from the course **MA 473: Computational Finance** (2025). The labs cover a broad range of topics in quantitative finance, including derivative pricing, stochastic simulation, numerical PDE methods, Monte Carlo techniques, and interest rate modeling.

---

## Table of Contents

| Lab | Topic |
|-----|-------|
| [Lab 01](#lab-01--binomial-tree-option-pricing) | Binomial Tree Option Pricing |
| [Lab 02](#lab-02--jump-diffusion-process-simulation) | Jump Diffusion Process Simulation |
| [Lab 03](#lab-03--pde-based-european-option-pricing) | PDE-Based European Option Pricing |
| [Lab 04](#lab-04--american-put-option--cryers-algorithm) | American Put Option — Cryer's Algorithm |
| [Lab 05](#lab-05--american-put-option--approximation-methods) | American Put Option — Approximation Methods |
| [Lab 06](#lab-06--asian-option-pricing--crank-nicolson) | Asian Option Pricing — Crank-Nicolson |
| [Lab 07](#lab-07--random-number-generation--multivariate-normal) | Random Number Generation & Multivariate Normal |
| [Lab 08](#lab-08--stock-price-simulation-from-real-data) | Stock Price Simulation from Real Data |
| [Lab 09](#lab-09--ho-lee-short-rate-model) | Ho-Lee Short Rate Model |
| [Lab 10](#lab-10--libor-rates-from-bond-prices) | LIBOR Rates from Bond Prices |
| [Lab 11](#lab-11--quasi-monte-carlo--exotic-options) | Quasi-Monte Carlo & Exotic Options |
| [Lab 12](#lab-12--asian-option-pricing--variance-reduction) | Asian Option Pricing — Variance Reduction |

---

## Lab 01 — Binomial Tree Option Pricing

**Topics:** Binomial model, European options, American put, risk-neutral pricing

Prices European call/put and American put options using the binomial tree framework under two parametrizations:
- **(A) CRR:** $u = e^{\sigma\sqrt{\Delta t}}$, $d = e^{-\sigma\sqrt{\Delta t}}$
- **(B) Risk-neutral matching:** $u = \beta + \sqrt{\beta^2 - 1}$, $d = \beta - \sqrt{\beta^2 - 1}$

**Data:** $S_0 = 50$, $K = 50$, $T = 1$, $r = 8\%$, $\sigma = 30\%$

**Tasks:**
- Run for $M = 5, 10, 20$ time steps
- Tabulate option values at $t = 0, 0.25, 0.50, 0.75, 0.95$ for $M = 20$
- Plot option values against time and stock price

---

## Lab 02 — Jump Diffusion Process Simulation

**Topics:** Jump diffusion, stochastic processes, Poisson processes, time-varying parameters

Simulates sample paths of the jump diffusion SDE:
$$dS_t = \mu S_t \, dt + \sigma S_t \, dW_t + (q_t - 1) S_t \, dJ_t$$

**Tasks:**
- **(A)** Generate 10 sample paths with constant $\mu$, $\sigma$ and jump size $q_t = 1 + |Z|/10$, $Z \sim \mathcal{N}(0,1)$, $\lambda = 5$
- **(B)** Repeat with time-dependent drift $\mu(t)$ and volatility $\sigma(t)$ (polynomial forms)

**Data:** $S_0 = 5$, $T = 1$, $\mu = 6\%$, $\sigma = 30\%$

---

## Lab 03 — PDE-Based European Option Pricing

**Topics:** Black-Scholes PDE, finite difference methods, Crank-Nicolson, convergence analysis

Prices European call and put options using three finite difference schemes:
- Explicit method
- Implicit method
- Crank-Nicolson method

**Tasks:**
- Tabulate option prices at $t = 0, 0.25, 0.50, 0.75, 0.95$ for all three methods
- Compare against Black-Scholes closed-form solutions
- Analyze observations on accuracy and stability

**Data:** $S_0 = 50$, $K = 50$, $T = 1$, $r = 8\%$, $\sigma = 30\%$

---

## Lab 04 — American Put Option — Cryer's Algorithm

**Topics:** Linear complementarity problem (LCP), free-boundary problem, early exercise

Prices an American put option using the finite difference method with Cryer's algorithm (LCP solver).

**Tasks:**
- Compute and plot the early exercise boundary
- Plot option values against time and stock price

**Data:** $S_0 = 50$, $K = 50$, $T = 1$, $r = 8\%$, $\sigma = 30\%$

---

## Lab 05 — American Put Option — Approximation Methods

**Topics:** Analytical approximations, quadratic approximation, benchmarking

Prices American put options using two approximation techniques:
1. **Interpolation-based approximation**
2. **Quadratic approximation (MacMillan-Barone-Adesi-Whaley)**

**Tasks:**
- Plot option values against time and stock price for both methods
- Compare with the FDM (Cryer's algorithm) results from Lab 04

**Data:** Same as Lab 04

---

## Lab 06 — Asian Option Pricing — Crank-Nicolson

**Topics:** Path-dependent options, arithmetic average strike, PDE reduction, 3D visualization

Prices an arithmetic average strike European Asian call option using the Crank-Nicolson PDE method.

**Tasks:**
- Tabulate $H(R, t)$ for $r \in \{0.05, 0.09, 0.15\}$ and $\sigma \in \{0.1, 0.2, 0.3\}$
- 3D plot of $H(R, t)$ as a function of $R$ and $t$ for $r \in [0.02, 0.08]$, $\sigma \in [0.2, 0.4]$

**Data:** $S_0 = 100$, $T = 1$

---

## Lab 07 — Random Number Generation & Multivariate Normal

**Topics:** Box-Muller, Marsaglia-Bray, multivariate Gaussian, rejection sampling

**Part 1 — Univariate Normal Generation:**
- Implement Box-Muller and Marsaglia-Bray methods
- Generate 100 and 10,000 samples from $\mathcal{N}(0,1)$; compute sample mean and variance
- Plot and compare histograms against the density function
- Transform to $\mathcal{N}(0,5)$ and $\mathcal{N}(5,5)$
- Compare computational time; track rejection rate for Marsaglia-Bray vs $1 - \pi/4$

**Part 2 — Multivariate Normal:**
- Generate 10,000 samples from $X \sim \mathcal{N}(\mu, \Sigma)$ for $a = -0.5, 0, 0.5$
- Plot actual vs simulated density (2D joint and 1D marginal)

---

## Lab 08 — Stock Price Simulation from Real Data

**Topics:** Empirical calibration, GBM simulation, real market data

**Tasks:**
1. Obtain historical prices for 10 stocks (at least one year)
2. Obtain bond price data for the same period
3. Simulate sample paths for all 10 stocks using calibrated parameters and bond prices
4. Plot all simulated paths

---

## Lab 09 — Ho-Lee Short Rate Model

**Topics:** Interest rate modeling, Ho-Lee model, forward rates, short rate simulation

**Tasks:**
1. Obtain short rate data (at least one year) from public sources
2. Obtain forward rate data for the same period
3. Estimate $\sigma$ using the Ho-Lee model; simulate short rates from forward rates
4. Compare simulated vs observed short rates

---

## Lab 10 — LIBOR Rates from Bond Prices

**Topics:** Term structure, LIBOR, bond pricing relationship

Derives LIBOR rates from bond prices using:
$$L_n(t) = \frac{B_n(t) - B_{n+1}(t)}{\delta_n B_{n+1}(t)}$$

**Tasks:**
1. Obtain bond price and LIBOR data (at least one year) from public sources
2. Compute LIBOR rates from bond prices using the above relation
3. Compare computed vs observed LIBOR rates in tabular form

---

## Lab 11 — Quasi-Monte Carlo & Exotic Options

**Topics:** Van der Corput sequence, quasi-random numbers, barrier options, lookback options

**Part 1 — Quasi-Random Sequences:**
- Generate Van der Corput sequence $x_i = \phi_2(i)$ (first 25, then 100 and 10,000 values)
- Generate 2D sequence $x_i = (\phi_2(i), \phi_3(i))$; plot and analyze distribution

**Part 2 — Barrier Options (Monte Carlo):**
- Price an **up-and-out call** ($S_0=5$, $K=6$, $B=8$, $\sigma=30\%$, $r=5\%$, $T=1$)
- Price a **down-and-in call** ($B=4$)

**Part 3 — Lookback Options (Monte Carlo):**
- Price a **floating strike lookback put** ($S_0=5$, $\sigma=30\%$, $r=5\%$, $T=1$)
- Price a **fixed strike lookback call** ($K=6$)

---

## Lab 12 — Asian Option Pricing — Variance Reduction

**Topics:** Monte Carlo simulation, control variates, antithetic variates, confidence intervals

Prices arithmetic average strike Asian call and put options using Monte Carlo with $N = 10^4$ time intervals and $M = 10^2$ simulations.

**Methods compared:**
1. Naive Monte Carlo
2. Antithetic variates
3. Control variates (using corresponding European option)

**Tasks:**
- Tabulate option prices with 95% confidence intervals for all three methods
- Report ratio of interval widths (control and antithetic) relative to naive Monte Carlo

**Data:** $S_0 = 5$, $\sigma = 30\%$, $r = 5\%$, $T = 1$

---

## Course Information

- **Course:** MA 473 — Computational Finance
- **Institute:** Indian Institute of Technology Guwahati
- **Year:** 2025
- **Tools:** Python, MATLAB, NumPy, SciPy, Matplotlib

---

## Key Topics Covered

- Derivative pricing: European, American, Asian, Barrier, Lookback options
- Numerical methods: Binomial trees, FDM (Explicit, Implicit, Crank-Nicolson), LCP solvers
- Stochastic simulation: GBM, Jump diffusion, Short rate models
- Monte Carlo techniques: Naive MC, Quasi-MC, Variance reduction (control & antithetic variates)
- Interest rate modeling: Ho-Lee model, Term structure, LIBOR
- Random number generation: Box-Muller, Marsaglia-Bray, Multivariate normal
