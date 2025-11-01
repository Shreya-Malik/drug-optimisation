# Cancer Treatment Optimization using Reinforcement Learning

An interpretable **Reinforcement Learning (RL)** framework for **cancer treatment dosing optimization**, demonstrating how adaptive AI can balance efficacy (tumor reduction) with toxicity control.  
This work contributes to the field of **data-driven precision oncology**, combining technical reproducibility, interpretability, and ethical design.

---

## Overview
This project develops and evaluates RL-based dosing strategies using **synthetic** and **Minari-generated datasets** to simulate treatment environments.  
Three policies—**Random**, **Heuristic**, and **Reinforcement Learning (IQL/CQL)**—are compared to analyze stability, performance, and clinical interpretability.

---

## Objectives
- Develop a **reinforcement learning agent** for adaptive cancer treatment dosing.  
- Ensure **policy interpretability** and **clinical plausibility**.  
- Benchmark performance against heuristic and random baselines.  
- Build a **transparent and reproducible** RL experimentation setup.

---

## Methodology

| Step | Description |
|------|--------------|
| **1. Data Integration** | Combined synthetic and Minari-generated datasets for patient state simulation. |
| **2. Baseline Modeling** | Implemented Random Forest classifier for state representation (AUC = 0.64). |
| **3. Policy Learning** | Trained RL (IQL/CQL) agents using reward signals balancing tumor reduction and toxicity. |
| **4. Evaluation** | Compared policies using mean and standard deviation of returns. |
| **5. Interpretability** | Analyzed feature importance to ensure clinical reasoning alignment. |

---

## 🧰 Tech Stack
- **Python**, **Gymnasium**, **Minari**
- **Stable Baselines3**, **PyTorch**
- **Matplotlib**, **Seaborn**
- **Scikit-learn** for baseline modeling
- **NumPy**, **Pandas** for data handling


