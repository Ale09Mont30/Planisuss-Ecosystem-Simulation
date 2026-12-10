# 🌍 Planisuss — Agent-Based Ecosystem Simulation & Visualization

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Grid%20Engine-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Real--Time%20Dashboard-11557c)

An object-oriented, **agent-based ecosystem simulation** built in Python with NumPy and Matplotlib. Developed as a final project for *Computer Programming, Algorithms and Data Structures (Mod. 1)* (B.Sc. in Artificial Intelligence, AY 2025/26), the simulation models the daily dynamics of flora (**Vegetob**), herbivores (**Erbast**), and carnivores (**Carviz**) across a procedurally generated island.

---

## 📌 Project Overview

Planisuss simulates a $100 \times 100$ grid world where terrain, vegetation, and autonomous animal agents interact over hundreds of simulated days. Agents make individual or collective decisions—forming **Herds** and **Prides**, competing for resources, hunting, aging, and reproducing—while a decoupled rendering engine tracks population stability and resource density in real time.

### Key Highlights
* **Modular Object-Oriented World (`object_grid`):** Stores `Cell` instances inside a NumPy matrix so daily state transitions modify world entities in place without rebuilding the grid.
* **Collective & Individual Behavior:** Animals balance group movement (Herds and Prides) against individual exploration based on `energy`, `social_attitude`, and short-term spatial memory (`previous_position` for Erbasts, `prey_memory` for Carviz).
* **Ecosystem Equilibrium Tuning:** Implements logistic-style vegetation regrowth (`growth * (1 - density / 100)`), overgrowth mortality, and calibrated hunting probabilities so neither species goes prematurely extinct over 500+ day runs.
* **Notebook-Safe Real-Time Animation:** Replaces Matplotlib's `FuncAnimation` with an explicit iterative redraw loop (`IPython.display.clear_output` + `display`) to ensure smooth multi-panel updates inside Jupyter and VS Code notebooks.

---

## 📂 Repository Structure

```text
Planisuss-Ecosystem-Simulation/
├── docs/
│   └── Planisuss_Report.pdf        # Technical report detailing architecture & balancing
├── Planisuss_Simulation.ipynb      # Main Jupyter/Colab notebook with simulation & plots
├── requirements.txt                # Python dependencies
└── README.md                       # Project documentation
```

---

## 🛠️ Simulation Architecture & Daily Cycle

Each simulated day (`simulate_day`) executes five sequential, independently testable phases:

1. **Vegetation Growth (`grow_vegetation`):**
   * Land cells regenerate `Vegetob` density inversely proportional to current density (sparse terrain recovers quickly, dense vegetation grows slowly).
   * Cells completely surrounded (8-neighborhood) by 100% density vegetation experience overgrowth, clearing local animal populations.
2. **Movement Phase (`movement_phase`):**
   * **Erbasts** evaluate 4-neighbor cells as a Herd (or 8-neighbor cells individually) maximizing `Vegetob` density while avoiding their immediately previous cell.
   * **Carviz** evaluate neighbor cells for prey concentration, adjusting scores via `prey_memory` (bonus for past successful hunts, penalty for failed hunts). Every move deducts 1 energy unit.
3. **Grazing Phase (`grazing_phase`):**
   * Erbasts in each land cell feed in ascending order of energy, gaining energy from available `Vegetob` or losing `social_attitude` during food scarcity.
4. **Struggle & Hunt Phase (`struggle_phase`):**
   * Multiple Carviz prides arriving in the same cell either merge (probabilistically based on average `social_attitude`) or fight (probabilistically weighted by total group energy).
   * Surviving Carviz prides hunt the highest-energy Erbast in the cell, sharing gained energy and updating spatial `prey_memory`.
5. **Spawning & Aging Phase (`spawning_phase`):**
   * Agents age each day, lose energy periodically, and die if energy reaches $0$ or age exceeds `lifetime + 20`.
   * Mature agents with sufficient energy reproduce probabilistically, splitting parental energy into two offspring with slightly mutated `lifetime` and `social_attitude`.

---

## 📊 Real-Time Visualization Dashboard

The `run_animation()` pipeline renders a synchronized 3-panel Matplotlib figure updated at each simulated day:
* **World Grid Map (Left):** Color-coded RGB state of the island (`Blue` = Water, `Green` gradient = Vegetob density, `White → Yellow` = Erbast concentration, `Pink → Red` = Carviz concentration).
* **Population Dynamics (Top-Right):** Time series of total `Erbast` and `Carviz` counts.
* **Vegetation Trend (Bottom-Right):** Time series of average `Vegetob` density across all land cells.

---

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Ale09Mont30/Planisuss-Ecosystem-Simulation.git](https://github.com/Ale09Mont30/Planisuss-Ecosystem-Simulation.git)
   cd Planisuss-Ecosystem-Simulation
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the simulation:**
   Open `Planisuss_Simulation.ipynb` in Jupyter Notebook, VS Code, or Google Colab and run all cells to watch the island ecosystem evolve in real time.

---

## 👥 Authors

* **Alessandro Montini** — GitHub: [@Ale09Mont30](https://github.com/Ale09Mont30)
* **Leonardo Suardi**
