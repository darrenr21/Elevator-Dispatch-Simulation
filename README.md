# Elevator Dispatch Simulation

ECE 1180 Computational Physics Final Project
**Author:** Darren Ravichandra | University of Pittsburgh

---

## Overview

This project simulates a single elevator in a 10-floor building and compares three dispatch strategies: **SWEEP**, **ORDER**, and **CLOSEST**. Passengers arrive randomly using a Poisson process and the simulation is run across three arrival rates with 50 trials each to average out randomness. The goal is to determine which strategy gives the best performance under different load conditions and whether starvation actually appears in the CLOSEST strategy at high arrival rates.

---

## Dispatch Strategies

**SWEEP** : moves in one direction picking up and dropping off passengers along the way, then reverses when there are no more targets ahead. Similar to the SCAN algorithm in disk scheduling.

**ORDER** : always goes to whoever called the elevator first, ignoring the current positions of everyone else in the queue.

**CLOSEST** : always goes to whichever waiting passenger is nearest to the elevator's current floor.

---

## How It Works

Passengers arrive each tick according to a Poisson distribution with rate lambda. Each passenger has a random origin floor and a random destination floor. The elevator moves one floor per tick toward its current target, boards passengers when it reaches their floor, and drops them off when it reaches their destination. Three metrics are tracked per passenger: wait time (arrival to boarding), trip time (arrival to drop-off), and throughput (total passengers delivered per run).

Each experimental scenario is run 50 times with different random seeds and the results are averaged. Three arrival rates are tested: 0.05, 0.15, and 0.30 passengers per tick.

---

## Verification

Before running experiments, the simulation is verified using a single fixed passenger placed at floor 3 with a destination of floor 8. The elevator starts at floor 1. The expected result is a wait time of 2 ticks and a trip time of 7 ticks, which can be calculated by hand. All three strategies pass this check and produce matching results.

---

## Key Results

At low arrival rates all three strategies perform similarly since there are rarely more than one or two passengers in the queue at a time. The differences emerge at higher arrival rates:

- **SWEEP** has the lowest average wait times and highest throughput at high load because it picks up multiple passengers in a single pass instead of bouncing around the building.
- **ORDER** is consistent but inefficient at high load — it wastes travel by always committing to whoever called first regardless of where they are.
- **CLOSEST** works well at low traffic but causes **starvation** at high arrival rates. Passengers on far floors keep getting skipped because someone closer always shows up first, which shows up as long-tail outliers in the wait time distribution.

---

## File Structure

```
├── Ravichandra_Darren_FinalProject.ipynb    # main notebook with all code, results, and analysis
```

---

## How to Run

### Requirements
- Python 3.x
- NumPy
- Matplotlib
- Jupyter Notebook or JupyterLab

### Setup
```bash
pip install numpy matplotlib notebook
jupyter notebook Ravichandra_Darren_FinalProject.ipynb
```

Run all cells from top to bottom. The verification tests run first, followed by the experimental scenarios and all four figures.

---

## Simulation Parameters

| Parameter | Value |
|---|---|
| Number of floors | 10 |
| Simulation length | 500 ticks |
| Elevator start | Floor 1, facing up |
| Trials per scenario | 50 |
| Arrival rates tested | 0.05, 0.15, 0.30 passengers/tick |

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core language |
| NumPy | Poisson arrival generation, statistics |
| Matplotlib | Bar charts and wait time distribution histograms |
| Discrete time-stepping | Simulation update model |
| Poisson process | Random passenger arrival modeling |
