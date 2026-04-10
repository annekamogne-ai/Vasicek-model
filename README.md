# Vasicek Interest Rate Model Simulation

## Description

This project implements a simulation of the **Vasicek model** for interest rates using the **Euler-Maruyama method**. The Vasicek model is a commonly used stochastic model in finance that captures the behavior of interest rates with **mean reversion**.

## The Model

The Vasicek model is described by the stochastic differential equation:

$$dr_t = a(\mu - r_t)dt + \sigma \, dW_t$$

Where:
- **$r_t$** : interest rate at time $t$
- **$a$** : speed of mean reversion
- **$\mu$** : long-term mean level
- **$\sigma$** : volatility
- **$dW_t$** : Brownian motion increment

## Files

- **`vasicek_implementation.ipynb`** : Main notebook containing:
  - Theoretical explanation of the model
  - Implementation of the Vasicek simulation function
  - Monte Carlo simulation (multiple paths)
  - Results visualization
  - Statistical analysis


## Usage

### With the notebook

1. Open `vasicek_implementation.ipynb` in Jupyter
2. Execute the cells in order
3. Observe the 100 simulated paths and statistics


## Default Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `a` | 0.15 | Mean reversion speed |
| `mu` | 0.05 | Long-term mean (5%) |
| `sigma` | 0.02 | Volatility |
| `r0` | 0.03 | Initial rate (3%) |
| `T` | 10 | Time horizon (years) |
| `dt` | 0.01 | Time step (daily) |
| `num_paths` | 100 | Number of simulations |

## Results

The program displays:
- Mean, minimum, maximum, and standard deviation of simulated rates
- A plot showing the evolution of 100 interest rate paths

## Dependencies

- `numpy`
- `pandas`
- `matplotlib`

