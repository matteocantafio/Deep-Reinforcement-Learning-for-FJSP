# Deep Reinforcement Learning for FJSP

This repository contains the implementation of a **Proximal Policy Optimization (PPO)** agent to solve the **Flexible Job Shop Scheduling Problem (FJSP)**, as part of a Master's Thesis project.

The goal is to create an agent that can generate high-quality production schedules in near-real-time, outperforming traditional heuristics while being significantly faster than exact solvers.

## Highlights

-   **Intelligent Agent**: An **Actor-Critic PPO** agent that learns to select optimal dispatching rules.
-   **High-Quality Solutions**: Consistently outperforms classic heuristics like FIFO and SPT.
-   **Extremely Fast**: Generates schedules in **sub-second** times, making it ideal for dynamic, real-world environments.
-   **Optimized**: Hyperparameters were tuned using **Optuna** for maximum performance.

## Libraries

-   **Python 3.8+**
-   **PyTorch**
-   **Optuna**
-   **Google OR-Tools (CP-SAT)**
-   **Pandas, NumPy, Plotly**
