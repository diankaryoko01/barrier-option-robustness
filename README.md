# How Expensive Is Robustness?

**A Study of the Brown–Hobson–Rogers Robustness Premium for Barrier Options**

MSc Mathematical Finance dissertation, University of Warwick (2025–2026)  
**Author:** Dian Karyoko  
**Supervisor:** Professor David Hobson

## Overview

Derivatives pricing typically depends on assumptions about the dynamics of the underlying asset. Barrier options are particularly sensitive to these assumptions because their payoffs depend on whether the underlying price crosses a specified barrier before maturity.

This research investigates the cost of adopting a model-independent approach to barrier option pricing using the Brown–Hobson–Rogers (BHR) framework. The central quantity of interest is the **robustness premium**, defined here as the difference between the model-independent superhedging upper bound and the corresponding model-dependent barrier option price.

## Research Contributions

- **Theoretical extension:** Extend the original BHR framework to a finite-basis setting, where only a finite collection of vanilla option strikes is available for hedging.
- **Numerical implementation:** Compute and compare continuum and finite-basis BHR upper bounds for up-and-in and up-and-out call options.
- **Cross-model analysis:** Investigate robustness premiums under Black–Scholes, Constant Elasticity of Variance (CEV), and Heston stochastic volatility models.
- **Sensitivity analysis:** Examine how option characteristics, modelling assumptions, and the availability of auxiliary strikes affect the cost of robust hedging.

## Numerical Methodology

The accompanying Python notebook implements:

- Model-dependent vanilla and barrier option pricing.
- Numerical optimisation of the BHR hedging bounds.
- Finite-basis approximations using discrete auxiliary-strike grids.
- Monte Carlo simulation and numerical comparisons.
- Absolute, relative, and normalised robustness premium metrics.
- Visualisation of robustness premiums across models and parameter configurations.

Model-dependent prices and robust bounds are compared using the corresponding vanilla option prices for each model.

## Technologies

Python · NumPy · SciPy · pandas · Matplotlib · Jupyter Notebook

## Running the Notebook

Install the required Python packages:

```bash
pip install numpy scipy pandas matplotlib jupyter
```

Open the Jupyter notebook and execute the cells in order. Computationally intensive sensitivity experiments are controlled by optional switches.

## Academic Context

This project was developed as part of the MSc Mathematical Finance programme at the University of Warwick. The accompanying notebook is a research implementation of the dissertation methodology, rather than a production pricing library.

The original Brown–Hobson–Rogers framework is credited to the authors of *Robust Hedging of Barrier Options*. The finite-basis extension and numerical investigations form part of the dissertation research.
