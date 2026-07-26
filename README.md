
# Solar PV Forecasting with Machine Learning

This repository contains a complete machine learning pipeline to forecast hourly solar power production for a 5 kWc rooftop photovoltaic (PV) installation located in Lyon, France. 

The project evaluates and compares different forecasting methodologies, ranging from simple baselines to advanced machine learning regression models, to help grid operators manage the challenges of grid integration and power grid balancing.

## Project Overview

Solar energy is highly variable, depending heavily on daily/seasonal cycles and sudden weather changes (cloud cover, temperature drops). This project aims to:
1. **Simulate PV production** using historical physical weather data and the **PVWatts** model via the `pvlib` library.
2. **Build a Persistence Baseline** to serve as a benchmark.
3. **Train Time-Series Models** using statistical approaches like **SARIMAX**.
4. **Develop Tree-Based ML Models** using **Random Forest** and **XGBoost**.
5. **Analyze Feature Importance** to understand model decision-making processes.
6. **Identify Grid Surplus** by calculating "net load" (Production vs. Consumption) to aid grid coordination.

---

## 📂 Repository Structure

- `notebooks/`
  - `solar_pv_forecasting.ipynb` # Core Jupyter Notebook containing the full pipeline.
- `data/` # Folder to store fetched weather and simulated PV datasets (optional/ignored).
- `README.md` # Project documentation.

---

## Technology Stack & Libraries

- **Programming Language:** Python 3.10+
- **Data Manipulation:** `pandas`, `NumPy`
- **Physical Modeling:** `pvlib-python` (PVWatts V5 simulation)
- **Time-Series Forecasting:** `statsmodels` (SARIMAX)
- **Machine Learning:** `scikit-learn` (Random Forest), `XGBoost`
- **Visualization:** `matplotlib`

---

## Pipeline Details

### 1. Data Ingestion & Simulation
- Fetches real historical hourly weather data (GHI, DNI, DHI, air temperature, wind speed) from the **Open-Meteo API**.
- Feeds weather parameters into a physical `pvlib` model of a 5 kWc system tilted at 30° facing south to generate simulated AC power output.

### 2. Feature Engineering
To capture complex temporal relationships, we engineered the following features:
- **Cyclical Time Encoding:** Hours and months are transformed using sine/cosine functions (`hour_sin`/`hour_cos`, `month_sin`/`month_cos`) to preserve their circular nature.
- **Clear-Sky Index ($K_t$):** Normalizes the global horizontal irradiance (GHI) against theoretical clear-sky GHI, isolating weather-induced drops from predictable solar geometry.

### 3. Forecasting Models Compared
- **Persistence Baseline:** Predicts that today's hourly profile matches yesterday's exactly. Useful for stable weather but fails on transition days.
- **SARIMAX:** A traditional statistical time-series model that accounts for seasonality and autoregressive behaviors.
- **Random Forest Regressor:** An ensemble tree-based method that handles non-linear relationships.
- **XGBoost Regressor:** A highly efficient gradient-boosting model designed to capture complex, non-linear weather interactions.

---

## Key Results & Insights

- **XGBoost** outperformed other models by heavily leveraging GHI (approx. 70% importance) and utilizing circular time features to align prediction curves.
- **Feature Redundancy:** Direct GHI is the primary predictor. Secondary weather metrics (like cloud cover and wind speed) have minimal standalone importance because their impact is already captured through GHI changes.
- **Surplus Identification:** Successfully predicts the 48-hour forward production and isolates the specific midday hours where simulated generation exceeds typical household baselines (negative net load).

---

## How to Run Locally

### 1. Clone the repository
```bash
git clone https://github.com/your-username/solar-pv-forecasting.git
cd solar-pv-forecasting
```

### 2. Install dependencies
It is recommended to use a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```
*(If a requirements file is not present, manually install pandas, numpy, pvlib, xgboost, scikit-learn, statsmodels, and matplotlib).*

### 3. Launch the Jupyter Notebook
```bash
jupyter notebook
```
Open and run `notebooks/solar_pv_forecasting.ipynb` cell-by-cell to reproduce the simulation, training, evaluation, and visualizations.
