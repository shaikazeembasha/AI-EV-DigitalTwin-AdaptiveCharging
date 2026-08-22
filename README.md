# AI-Driven Digital Twin-Based Adaptive EV Charging Management

## 📌 Overview

This project presents an **AI-Driven Digital Twin-Based Adaptive EV Charging Management System** designed to reduce distribution transformer thermal stress and aging caused by increasing Electric Vehicle charging demand.

The system continuously monitors transformer loading, temperature, and EV charging demand. A digital representation of the transformer is used to predict operating conditions, while an adaptive charging controller adjusts EV charging power based on transformer capacity and thermal limits.

---

## 🎯 Objectives

* Monitor transformer loading conditions
* Estimate transformer hotspot temperature
* Analyze transformer thermal stress
* Calculate transformer aging factor
* Monitor EV charging demand
* Adapt EV charging power based on transformer conditions
* Prevent transformer overloading

---

## ⚙️ System Architecture

```text
EV Charging Demand
        │
        ▼
Distribution Transformer
        │
        ▼
Digital Twin Model
        │
        ├── Transformer Loading
        ├── Hotspot Temperature
        └── Aging Factor
        │
        ▼
AI / Adaptive Controller
        │
        ▼
Optimized EV Charging Power
```

---

## 🛠️ Technologies Used

* MATLAB
* Simulink
* Digital Twin Modeling
* Adaptive Control
* Electric Vehicle Charging
* Distribution Transformer Thermal Modeling

---

## 📊 Key Parameters

| Parameter           | Description                             |
| ------------------- | --------------------------------------- |
| Transformer Loading | Percentage of transformer utilization   |
| Hotspot Temperature | Estimated transformer thermal condition |
| EV Charging Power   | Adaptive charging power supplied to EVs |
| Aging Factor        | Transformer insulation aging indicator  |

---

## 📈 Results

The simulation evaluates:

* Transformer loading variation
* Hotspot temperature
* EV charging power adaptation
* Transformer aging factor

The adaptive charging strategy reduces excessive transformer loading by controlling EV charging power according to transformer operating conditions.

---

## 📂 Project Structure

```text
Simulink_Model/   → Simulink model
MATLAB_Code/      → MATLAB scripts
Data/             → Input datasets
Results/          → Simulation outputs
Documentation/    → Project documentation
```

---

## 🚀 Future Improvements

* Integration with real-time IoT sensors
* Machine learning-based load forecasting
* Multi-EV charging coordination
* Renewable energy integration
* Cloud-based digital twin monitoring
* Smart grid communication

---

## 👨‍💻 Author

**Shaik Azeem Basha**

B.Tech Electrical & Electronics Engineering

---

⭐ If you find this project useful, consider giving it a star!
