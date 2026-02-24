# 📘 Contact Process Modeling and Simulation

> Mathematical and computational study of the stochastic Contact Process and its phase transition behavior.

## About This Project

This repository contains the computational implementation developed as part of my undergraduate thesis in Computer Engineering (IFMG – 2025).

The project investigates the **Contact Process**, a stochastic model used to describe the spread of infections and other dynamic phenomena in complex systems.

## Project Overview

The Contact Process is a stochastic interacting particle system in which each individual (site) can be in one of two states:

- 0 → Healthy  
- 1 → Infected  

The system evolves according to:

- Infection rate (λ)
- Recovery rate (unitary)
- Local neighbor interactions

The model exhibits an **absorbing-state phase transition**, separating:

- Absorbing phase (λ ≤ λc)
- Active phase (λ > λc)

## 🔬 Implementations

Two versions of the model are provided:

### 1️⃣ Parallel Dynamics [(Classical Version)](https://github.com/mirellesv/contact-process-simulation/blob/main/src/contact_process_classical.ipynb)

- All individuals are updated at each time step.
- Represents the classical parallel update approach.
- Deterministic time evolution with stochastic transitions.

### 2️⃣ Asynchronous Dynamics [(Single-Site Update)](https://github.com/mirellesv/contact-process-simulation/blob/main/src/contact_process_single_update.ipynb)

- Only one randomly selected individual is updated per time step.
- Represents a stochastic single-site (random sequential) update.
- Captures microscopic stochastic dynamics more explicitly.

## 📊 Simulation Parameters

The simulations explore combinations of:

- System size: N ∈ {10, 50, 100, 500}
- Infection rate: λ ∈ {0.2, 0.8, 1.2, 10}
- Initial density: ρ₀ ∈ {0.1, 0.2, 0.3}

Time horizon:

- T = 100 (small and medium systems)
- T = 1000 (large systems)

## 📈 Output

The simulations generate:

- Temporal evolution of infection density ρ(t)
- Phase transition behavior analysis
- Visualization of infection dynamics (for small systems)

## ⚙️ Technologies

The implementation was developed in Python (3.12.12) using:

- NumPy (2.0.2)
- Matplotlib (3.10.0)
- NetworkX (3.6.1)

## ▶️ How to Run (Google Colab)

This project can be executed directly in **Google Colab**, without local installation.

1. Download the notebook file:
   - `contact_process_classical.ipynb`
   - or `contact_process_single_update.ipynb`

2. Open Google Colab:
   https://colab.research.google.com/

3. Click on **Upload** and select the notebook file.

4. Run all cells sequentially.

No additional setup is required.  
All required libraries (NumPy, Matplotlib, NetworkX) are available by default in Colab.

### Optional: Enable GPU (Not Required)

If desired:

- Go to `Runtime → Change runtime type`
- Select **GPU**

⚠️ Note: GPU acceleration is not necessary for this simulation.
