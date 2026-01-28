# Non-Parametric Hypothesis Testing for Categorical Genomics

## Project Overview
This repository contains a research-oriented computational pipeline designed to address **P-value inflation** and **stochastic noise** in categorical biological datasets. 

Standard frequentist tests (like Chi-Square) often fail when applied to small-sample genomic data because they rely on asymptotic assumptions. This project implements a **Monte Carlo Permutation Test** to generate an empirical null distribution, providing a more robust validation of biological hypotheses.

## Features
- Stochastic Engine: 10,000+ iterations to simulate random biological fluctuations.
- Categorical Analysis: Specifically tuned for binary mutation data (Mutant vs. Wild-type).
- Visualization: Generates distribution plots to contrast observed signals against random noise.

## Scientific Context
Inspired by the works of "Phillip Good" and "Bradley Efron", this tool moves away from "black-box" statistics toward physically-grounded, non-parametric inference.

## Usage
1. Ensure `genomic_samples.csv` is in the root directory.
2. Install dependencies: `pip install -r requirements.txt`
3. Run `Inference_Engine.ipynb` in a Jupyter environment.