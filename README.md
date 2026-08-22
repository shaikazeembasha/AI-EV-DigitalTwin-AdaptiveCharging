# ⚡ AI-Driven Digital Twin-Based Adaptive EV Charging Management

## 📌 Project Overview

This project presents an **AI-Driven Digital Twin-Based Adaptive EV Charging Management System** designed to mitigate **distribution transformer thermal stress and insulation aging** caused by increasing Electric Vehicle (EV) charging demand.

The proposed system monitors transformer operating conditions and EV charging demand using a digital twin model. Based on transformer loading and thermal conditions, an adaptive controller regulates EV charging power to maintain safe transformer operation.

The project is developed using **MATLAB and Simulink**.

---

## 🎯 Objectives

* Monitor distribution transformer loading.
* Estimate transformer hotspot temperature.
* Analyze transformer thermal stress.
* Calculate transformer insulation aging.
* Monitor EV charging demand.
* Dynamically adjust EV charging power.
* Reduce transformer overloading.
* Improve transformer operational reliability.

---

## 🏗️ System Architecture

The proposed system consists of four major stages:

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
AI-Based Adaptive Controller
        │
        ▼
Optimized EV Charging Power
```

---

## ⚙️ Working Principle

1. EV charging demand and transformer loading are monitored continuously.
2. The Digital Twin estimates transformer operating conditions.
3. Transformer hotspot temperature is calculated based on loading conditions.
4. The transformer aging factor is estimated from the thermal condition.
5. The adaptive charging controller evaluates transformer stress.
6. If transformer loading or temperature exceeds predefined limits, EV charging power is reduced.
7. When the transformer operates within safe limits, higher EV charging power is permitted.

---

## 🛠️ Technologies Used

| Category    | Technology                           |
| ----------- | ------------------------------------ |
| Simulation  | MATLAB                               |
| Modeling    | Simulink                             |
| Application | Electric Vehicle Charging            |
| System      | Distribution Transformer             |
| Approach    | Digital Twin                         |
| Control     | Adaptive Charging Management         |
| Analysis    | Thermal Stress and Transformer Aging |

---

## 📂 Project Structure

```text
AI-EV-DigitalTwin-AdaptiveCharging/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── Simulink_Model/
│   └── AI_EV_DigitalTwin_AdaptiveCharging.slx
│
├── MATLAB_Code/
│   ├── build_EV_DigitalTwin_Model.m
│   ├── simulation_parameters.m
│   └── analysis.m
│
├── Data/
│   └── sample_ev_charging_data.csv
│
├── Results/
│   ├── hotspot_temperature.png
│   ├── transformer_loading.png
│   ├── ev_charging_power.png
│   └── aging_factor.png
│
├── Documentation/
│   └── Project_Report.pdf
│
└── Images/
    └── system_architecture.png
```

---

## 📊 Simulation Parameters

The system considers the following key parameters:

| Parameter           | Description                                    |
| ------------------- | ---------------------------------------------- |
| Transformer Loading | Percentage of transformer capacity utilization |
| Hotspot Temperature | Estimated transformer thermal condition        |
| EV Charging Power   | Power allocated to EV charging                 |
| EV State of Charge  | Charging requirement of connected EVs          |
| Aging Factor        | Transformer insulation aging indicator         |
| Thermal Stress      | Temperature-related transformer stress         |

---

## 📈 Expected Results

The simulation generates and analyzes:

### 🌡️ Transformer Hotspot Temperature

The transformer hotspot temperature is monitored to identify excessive thermal stress caused by EV charging demand.

### ⚡ Transformer Loading

The transformer loading profile shows the variation in transformer utilization under changing base load and EV charging conditions.

### 🚗 Adaptive EV Charging Power

The EV charging power is dynamically adjusted according to transformer operating conditions.

### ⏳ Transformer Aging Factor

The aging factor indicates the impact of thermal stress on transformer insulation life.

---

## 📷 Simulation Results

### Transformer Hotspot Temperature

![Hotspot Temperature](Results/hotspot_temperature.png)

### Transformer Loading

![Transformer Loading](Results/transformer_loading.png)

### EV Charging Power

![EV Charging Power](Results/ev_charging_power.png)

### Transformer Aging Factor

![Aging Factor](Results/aging_factor.png)

---

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/shaikazeembasha/AI-EV-DigitalTwin-AdaptiveCharging.git
```

### Step 2: Open MATLAB

Open MATLAB and navigate to the project directory.

### Step 3: Run the Model Builder

Run:

```matlab
build_EV_DigitalTwin_Model
```

### Step 4: Open the Simulink Model

```matlab
open_system('AI_EV_DigitalTwin_AdaptiveCharging')
```

### Step 5: Run the Simulation

Press the **Run** button in Simulink or execute the simulation from MATLAB.

### Step 6: Analyze Results

Run:

```matlab
analysis
```

---

## 🔮 Future Enhancements

* Integration with real-time IoT sensors.
* Machine learning-based EV charging demand prediction.
* Multi-EV charging coordination.
* Dynamic electricity pricing integration.
* Renewable energy integration.
* Cloud-based Digital Twin monitoring.
* Smart Grid communication.
* Vehicle-to-Grid (V2G) integration.

---

## 📚 Application Areas

* Smart EV Charging Stations
* Distribution Network Management
* Smart Grids
* Transformer Asset Management
* EV Infrastructure Planning
* Demand Side Management

---

## 👨‍💻 Author

**Shaik Azeem Basha**

B.Tech Electrical & Electronics Engineering

📧 [azeembashashaik75@gmail.com](mailto:azeembashashaik75@gmail.com)

💼 [LinkedIn Profile](https://www.linkedin.com/in/shaik-azeem-basha-a05b38350/)

---

## 📄 License

This project is licensed under the MIT License.

---

⭐ If you find this project useful, consider giving it a star!
