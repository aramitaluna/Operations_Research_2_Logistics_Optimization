# Operations Research II & Logistics Route Optimization (OR Rootiva)
Logistics route optimization, demand forecasting (Markov Chain), Shortest Path (Dijkstra), and TSP cassava sourcing (Gurobi MIP) for OR Rootiva.

> **Final Project — Operations Research 2 (Penelitian Operasional 2)**  
> **Course:** Operations Research 2 | Telkom University  
> **Authors:** Luna Divani Amarita, Angelika Paskalita, Chaska Satriaji, Jihan Eka Maharani  

---

## Project Overview
This project optimizes the supply chain, demand forecasting, distribution routing, and raw material pickup for **OR Rootiva**, a cassava chips processing plant based in Bandung, Indonesia. 

The study evaluates the logistics network for **Distribution Center B** and **5 partner cassava farms** (CV RASA, CV ARAZ, CV TRYN, CV DBIL, CV ARIN) during May 2026 under real-world operational constraints (road closures, driver overtime, vehicle capacity, fuel types, and penalty costs).

---

## Methodology & Mathematical Approaches

This project integrates three core Operations Research & Decision Science techniques:

1. **Markov Chain (Demand Forecasting & Steady-State Analysis):**
   * Forecasted weekly demand transitions across 3 product variants: *Original*, *Balado*, and *Sambal Matah*.
   * Calculated long-term steady-state market share probabilities ($\pi$).

2. **Shortest Path Algorithm (Dijkstra's Algorithm):**
   * Modeled network graph nodes from Plant to Distribution Center B.
   * Solved normal vs. adjusted routing due to road closures (Kawah Putih - Waduk Jatiluhur section).

3. **Traveling Salesman Problem (TSP) & Route Splitting:**
   * Applied mixed-integer programming (MIP) via `Gurobipy` solver to determine the optimal pickup TSP tour for cassava sourcing across 5 farms.
   * Handled vehicle volumetric capacity constraints ($350$ kg capacity vs $397$ kg total demand) by executing multi-trip route splitting analysis.

---

## Tech Stack & Tools
* **Language:** Python 3.x
* **Optimization Solver:** `Gurobipy` (Gurobi Optimizer)
* **Graph & Network Analysis:** `NetworkX`, `Matplotlib`
* **Environment:** Google Colab / Jupyter Notebook

---

## Key Results & Strategic Insights

### 1. Demand Prediction & Steady-State Market Share
* **Week 4 May 2026 Forecast Demand:**
  * Original: $197$ batches ($397$ kg raw cassava needed)
  * Balado: $150$ batches
  * Sambal Matah: $192$ batches
  * **Total Shipping Demand:** **$539$ batches** ($539$ kg)
* **Steady-State Probabilities ($\pi$):**
  * Original ($\pi_0$): **$36.52\%$**
  * Balado ($\pi_1$): **$27.72\%$**
  * Sambal Matah ($\pi_2$): **$35.77\%$**

### 2. Finished Goods Distribution Routing (Dijkstra)
* **Normal Route:** `Pabrik -> Kawah Putih -> Waduk Jatiluhur -> Situ Buleud -> DC B` ($162$ km).
* **Adjusted Route (Road Closure Week 3):** `Pabrik -> Alun-Alun Cimahi -> Waduk Jatiluhur -> Situ Buleud -> DC B` ($197$ km).
* **Delivery Strategy:** Executing $100\%$ delivery on Thursday ($2$ trips: $500$ kg + $39$ kg) with overtime is significantly cheaper (**IDR 144,200**) than splitting shipments to Friday due to late penalties (**IDR 183,300**).

### 3. Raw Material Sourcing & TSP Optimization (Gurobi)
* **Full Optimal TSP Tour:** `Pabrik -> CV TRYN -> CV ARIN -> CV RASA -> CV DBIL -> CV ARAZ -> Pabrik` ($615.74$ km total distance).
* **Optimal Split Strategy (RON 92 / Pertamax):**
  * **Trip 1 (Monday):** Exclude CV ARAZ $\rightarrow$ Pick up $298$ kg ($498.28$ km).
  * **Trip 2 (Monday):** Direct `Pabrik -> CV ARAZ -> Pabrik` $\rightarrow$ Pick up $99$ kg ($183.84$ km).
* **Fuel Selection Decision:** **RON 92 (Pertamax)** is chosen over RON 90 (Pertalite). Higher average speed ($65$ km/h vs $45$ km/h) drastically reduces trip duration ($12.12$ hrs vs $17.51$ hrs) and saves **IDR 2,500** in total operational cost despite higher fuel price.
