<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:5B21B6,100:8B5CF6&height=170&section=header&text=Route%20Optimization&fontSize=40&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=We-Doo%20Cargo%20Bike%20Last-Mile%20Delivery%20Simulation&descAlignY=62&descSize=16" width="100%" alt="Route Optimization Banner" />

<a href="https://github.com/Ayushkumr1/Route-Optimization">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=1000&color=A78BFA&center=true&vCenter=true&width=640&lines=A*+%26+Floyd-Warshall+Shortest-Path+Routing;Iterative+Integer+Programming+%2B+Heuristics;~80%25+of+Parcels+Delivered+Within+3+Days" alt="Typing SVG" />
</a>

<p>
  <img src="https://img.shields.io/badge/Python-%E2%89%A5%203.7-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Shortest%20Path-2,189%20m-6E40C9?style=flat-square" alt="Shortest Path" />
  <img src="https://img.shields.io/badge/Avg%20Tour-29,814%20m-8B5CF6?style=flat-square" alt="Avg Tour" />
  <img src="https://img.shields.io/badge/Delivery%20Rate-~80%25%20(%E2%89%A43d)-238636?style=flat-square" alt="Delivery Rate" />
  <a href="https://ayushkumr1.github.io/Route-Optimization/"><img src="https://img.shields.io/badge/Live%20Interactive%20Demo-GitHub%20Pages-238636?style=flat-square&logo=githubpages&logoColor=white" alt="Live Interactive Demo" /></a>
</p>

</div>

---

## Overview

A simulation-based optimization model for **We-Doo**, a last-mile delivery concept pairing traditional parcel drop-offs with eco-friendly **electric cargo bikes** in urban townships. The model balances **bike battery range**, **driver shift limits (3 hrs/day)**, and **customer delivery delays**.

> **Note:** Source notebooks and pickled simulation data (`src/`, `data/`, `notebooks/`) are not currently committed in this repository root. The documentation below reflects the full study design and recorded simulation outputs.

---

## Optimal Configuration & Results

| Metric | Optimal Result |
| :--- | :---: |
| **Parcel Probability (`p`)** | `0.22` |
| **Cargo Bike Range** | `30 km` (`30,000 m`) |
| **Shortest Path Distance** | **`2,189 m`** |
| **Average Tour Length** | **`29,814 m`** |
| **Average Driver Working Time** | **`~180 min`** (3-hour target) |
| **Average Daily Leftover Parcels** | `46.31` |
| **Delivery Success Rate** | **`~80%` delivered within 3 days** |

- Driver hours consistently hit the 3-hour shift target
- Tours stay safely inside the 30 km cargo bike range constraint
- Demonstrates sustainable, cost-effective urban last-mile operations

---

## Methodology

1. **Map & Warehouse Generation:** `generatePoint(n)` places 50 spaced customer nodes; `createMap(p)` constructs the network; `placeWarehouse(M)` positions the depot to minimize distances.
2. **Shortest-Path Routing:** Compares **`A*` (heuristic pathfinding)** and **`Floyd-Warshall` (all-pairs shortest paths)**.
3. **Closed-Loop Optimization:** Combines **Iterative Integer Programming** with heuristics to maximize parcels delivered per unit distance.
4. **Multi-Scenario Simulation:** Evaluates `p ∈ {0.20, 0.22, 0.25, 0.30, 0.40}` across bike ranges `{30, 35, 40, 45 km}` over **50-day / 100-customer** runs (`multisimulation()`).

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-%E2%89%A5%203.7-3776AB?style=flat-square&logo=python&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-0369A1?style=flat-square)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Pickle](https://img.shields.io/badge/Pickle-4B5563?style=flat-square)

---

## Planned / Referenced Study Layout

```text
wedoo-delivery-optimization/
├── data/          # data.pickled, sampledata.pickled
├── notebooks/     # simulation.ipynb
├── src/           # data_generation.py, pathfinding.py, route_optimization.py, simulation.py
└── results/       # figures/ and analysis/
```

---

## Future Enhancements

- Dynamic traffic-aware routing & weather-adjusted bike range
- Multi-warehouse scaling & ML demand forecasting
- Real-time driver tracking & customer ETA notifications

## References

- Arnold et al. — B2C e-commerce distribution simulation
- Wasiak (2009) — Logistics system potential analysis
- Silva et al. — Computer-based simulation in logistics
- Perboli et al. — Monte Carlo simulation frameworks

Built by **[Ayush Kumar](https://github.com/Ayushkumr1)**.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8B5CF6,100:0D1117&height=100&section=footer" width="100%" alt="Footer Wave" />
