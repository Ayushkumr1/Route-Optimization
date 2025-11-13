# We-Doo Parcel Delivery Optimization System

A simulation-based optimization system for cargo bike delivery route planning and fleet selection, designed to revolutionize last-mile delivery operations in urban townships.

## 📋 Overview

This project implements a comprehensive computer simulation model to optimize parcel delivery operations for **We-Doo**, a startup that aims to transform last-mile delivery by combining traditional logistics with eco-friendly cargo bikes. The system analyzes different scenarios to find the optimal balance between operational efficiency, cost-effectiveness, and customer satisfaction.

## 🎯 Problem Statement

We-Doo's business model works as follows:
- Traditional delivery companies drop parcels at a secure warehouse location
- Local drivers use electric cargo bikes to deliver parcels to customers in the evening
- The challenge: optimize bike selection (range) and route planning to ensure efficient operations

## ✨ Key Features

- **Map Generation**: Automated creation of delivery network with 50 customer locations
- **Pathfinding Algorithms**: 
  - A* Algorithm for optimal routing
  - Floyd-Warshall Algorithm for all-pairs shortest paths
- **Route Optimization**: Iterative Integer Programming and Heuristic Methods for round-trip optimization
- **Multi-Scenario Simulation**: Tests various combinations of:
  - Parcel probability values (p): 0.20, 0.22, 0.25, 0.30, 0.40
  - Cargo bike ranges: 30km, 35km, 40km, 45km
- **Performance Metrics**:
  - Daily tour length
  - Driver working time (targeting 3 hours/day)
  - Parcel delivery delays
  - Customer satisfaction indicators

## 🛠️ Technologies Used

- **Language**: Python
- **IDE**: Jupyter Notebook
- **Key Libraries**:
  - NetworkX (graph operations)
  - NumPy (numerical computations)
  - Matplotlib (visualization)
  - Pickle (data serialization)

## 📊 Methodology

### 1. Data Generation
- `generatePoint(n)`: Creates 50 delivery points with proper spacing
- `createMap(p)`: Generates the delivery network
- `placeWarehouse(M)`: Strategically positions warehouse to minimize delivery distances

### 2. Shortest Path Finding
Two algorithms ensure optimal routing:
- **A* Algorithm**: Heuristic-based pathfinding with cost estimation
- **Floyd-Warshall Algorithm**: Simultaneous shortest path calculation for all node pairs

Result: Shortest path distance = **2,189 meters**

### 3. Delivery Route Optimization
- Uses Iterative Integer Programming
- Applies Heuristic Methods for closed-loop optimal paths
- Maximizes parcels delivered while minimizing distance traveled

### 4. Simulation
- `simulation()`: Single scenario simulation
- `multisimulation()`: Runs 50-day simulations for 100 customers
- Tests multiple parameter combinations to find optimal configuration

## 📈 Results

### Optimal Configuration
- **Parcel Probability (p)**: 0.22
- **Cargo Bike Range**: 30km (30,000 meters)
- **Average Tour Length**: 29,814 meters
- **Average Working Time**: ~180 minutes (3 hours target)
- **Average Daily Leftover Parcels**: 46.31
- **Delivery Success Rate**: ~80% of parcels delivered within 3 days

### Key Findings
✅ Driver working hours consistently meet the 3-hour target  
✅ Tour length stays within bike range limits  
✅ High customer satisfaction with timely deliveries  
✅ Sustainable and cost-effective operations

## 🚀 Getting Started

### Prerequisites
```bash
python >= 3.7
jupyter notebook
```

### Installation
```bash
# Clone the repository
git clone https://github.com/yourusername/wedoo-delivery-optimization.git

# Navigate to project directory
cd wedoo-delivery-optimization

# Install required packages
pip install -r requirements.txt
```

### Usage
```python
# Generate data with your student ID (last 4 digits as seed)
seed_value = 8590  # Example
generateData(seed_value)

# Run single simulation
results = simulation(p=0.22, bike_range=30000)

# Run multiple simulations
multi_results = multisimulation(p_values=[0.20, 0.22, 0.25, 0.30], 
                                ranges=[30000, 35000, 40000, 45000],
                                days=50,
                                customers=100)
```

## 📁 Project Structure
```
wedoo-delivery-optimization/
│
├── data/
│   ├── data.pickled          # Generated simulation data
│   └── sampledata.pickled    # Sample test data
│
├── notebooks/
│   └── simulation.ipynb      # Main simulation notebook
│
├── src/
│   ├── data_generation.py    # Map and data generation
│   ├── pathfinding.py        # A* and Floyd-Warshall algorithms
│   ├── route_optimization.py # Route optimization logic
│   └── simulation.py         # Simulation functions
│
├── results/
│   ├── figures/              # Generated plots and visualizations
│   └── analysis/             # Simulation results and analysis
│
├── requirements.txt
└── README.md
```

## 📊 Visualizations

The system generates multiple visualizations:
- Township map with delivery points and warehouse
- Optimal delivery routes
- Daily working time histograms
- Parcel delivery performance charts
- Tour length analysis

## 🔬 Future Enhancements

- **Dynamic Routing**: Real-time route adjustment based on traffic conditions
- **Multi-Warehouse Support**: Scale to multiple distribution centers
- **Weather Integration**: Factor in weather conditions affecting bike performance
- **Machine Learning**: Predictive modeling for demand forecasting
- **Enhanced Dataset**: Incorporate richer, real-world data for more accurate simulations
- **Mobile App Integration**: Real-time driver tracking and customer notifications

## 📚 Literature & References

This project builds upon research in:
- B2C e-commerce distribution simulation [Arnold et al.]
- Logistics system potential analysis [Wasiak, 2009]
- Computer-based simulation in logistics [Silva et al.]
- Monte Carlo-based simulation frameworks [Perboli et al.]
- Cargo cycle delivery optimization studies

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.



---

**Note**: This simulation model is designed for educational and research purposes to help We-Doo optimize their delivery operations before full-scale implementation.
