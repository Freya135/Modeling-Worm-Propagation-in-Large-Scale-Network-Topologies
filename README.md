# Uncertainty-Driven Probabilistic Framework for Worm Propagation Modeling

This repository implements a stochastic framework for modeling worm propagation
in large-scale network topologies using uncertainty-adjusted infection dynamics.

---

## Overview

Traditional epidemic-inspired malware models assume homogeneous infection rates.
Real outbreaks instead exhibit:

- Bursty infection behavior
- Adaptive slowdowns
- Congestion-driven variability
- Defensive suppression effects

This framework embeds uncertainty directly into the infection rate λ(t),
allowing stochastic adaptation to emerge intrinsically.

---

## Core Model

Network representation:

    G = (V, E)

Dynamic infection rate per node:

    λ_i(t) = λ_0 + ε_i(t)

Where:
- λ_0 → baseline infection rate
- ε_i(t) → stochastic fluctuation (Gaussian/Gamma)
- σ² → variance controlling burst intensity

Rate evolution equation:

    dλ/dt = α(1 − I(t)/N) − βλ(t)

Parameters:
- α → acceleration factor
- β → suppression factor
- I(t)/N → normalized infection ratio

---

## Simulation Configuration

- ~71,914-node AS topology
- 50 discrete time steps
- λ₀ = 0.3
- σ² = 0.02
- Final infection ratio ≈ 57.5%
- ~18.4% prediction error reduction vs homogeneous baseline

---

## Risk Matrix

Likelihood λ(t) mapped against network impact I(t)/N:

| λ(t) Range | Low | Medium | High |
|------------|-----|--------|------|
| < 0.25     | Minimal | Moderate | Moderate |
| 0.25–0.45  | Moderate | Elevated | High |
| ≥ 0.45     | Elevated | High | Critical |

This converts stochastic output into actionable cyber-defense thresholds.

---

## Installation

    pip install numpy pandas matplotlib networkx scipy

---

## Usage

    python worm_propagation_simulation.py

Adjust λ₀, σ², α, β to explore adaptive outbreak dynamics.

---

## Ethical Compliance

- No live malware executed
- Fully synthetic or anonymized datasets
- Offline isolated simulation environment
- Reproducible and safe for academic research

### DOI

https://doi.org/10.5281/zenodo.18731410

## License

MIT License
