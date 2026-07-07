# Black–Scholes Model & Option Simulator

This repository contains a Jupyter notebook that implements Black–Scholes pricing for a European call option and explores payoff / P&L behavior using Geometric Brownian Motion (GBM) simulations.

Contents
- Black_Scholes_Model_improved.ipynb — Colab-ready improved notebook:
  - Implements a per-share Black–Scholes call pricing function with docstring and edge-case handling.
  - Visualizes a single GBM price path vs strike (uses qfin if available, otherwise uses closed-form path construction).
  - Runs vectorized Monte Carlo simulations of option trades and plots cumulative P/L and diagnostic histograms.

Highlights
- Demonstrates option pricing (SciPy), simulation (NumPy), reproducible RNG seeding, vectorized Monte Carlo, and visualization (Matplotlib).
- Clarifies per-share vs per-contract units using CONTRACT_SIZE and prints both.

Quick start (Colab / local)
1. (Optional) Create a virtual environment and install dependencies:
   pip install -r requirements.txt
2. Open the improved notebook in Colab or run locally:
   jupyter notebook Black_Scholes_Model_improved.ipynb

Improvements included in this branch
- Clarified unit consistency (per-share vs per-contract) and introduced CONTRACT_SIZE.
- Added RNG seeding for reproducible results.
- Replaced the slow Python loop Monte Carlo with a vectorized closed-form Monte Carlo implementation for terminal-price estimation.
- Added a small validation test comparing discounted Monte Carlo payoff to the BSM price.

About
- Author: arkadeepsadhukhan-sketch
- License: add a license file if you want to make reuse explicit (MIT recommended)
