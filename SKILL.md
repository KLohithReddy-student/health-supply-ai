---
name: health-supply-ai
description: Predict pharmacy medicine demand with a Random Forest model and run a 4-agent human-in-the-loop restocking workflow (Inventory, Demand Forecast, Restock Optimizer, Procurement PO proposal). Use when a user asks to forecast medicine demand, audit pharmacy stock or expiry alerts, calculate explainable safety stock and reorder quantities, generate purchase order proposals, or launch the Health Supply AI Streamlit dashboard.
version: "1.0"
---

# Health Supply AI

Medicine demand forecasting and smart pharmacy restocking using a Random Forest Regressor and a 4-agent sequential pipeline with a **Human-in-the-Loop (HITL)** approval checkpoint.

> **Clinical Boundary:** This is an inventory operations decision-support tool, **not** a medical diagnostic or prescription system. Do not use it to diagnose conditions or recommend clinical treatments.

## When to Use This Skill
- Forecast 7-, 14-, or 30-day demand for medicines from historical pharmacy sales.
- Detect low-stock items, upcoming batch expirations (<90 days / <30 days), and sudden demand surges.
- Calculate explainable restock quantities with statistical safety stock (`SS = Z * sigma * sqrt(lead_time)` at 95% service level, `Z = 1.65`).
- Run the 4-agent workflow (`Inventory Analyst` -> `Demand Forecaster` -> `Restock Optimizer` -> `Procurement & Compliance`) to generate purchase order proposals.
- Approve, edit, reject, or fulfill purchase orders after explicit human confirmation.
- Launch or demo the interactive 9-page Streamlit dashboard.

## Prerequisites & Setup

1. Ensure **Python 3.10+** is installed.
2. From the skill folder, install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. **Database (zero-config SQLite by default):**
   The app automatically uses local SQLite (`database/health_supply.db`) when `DB_TYPE` is not set to `mysql`. To use MySQL instead, copy `.env.example` to `.env` and fill in `DB_TYPE=mysql`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, and `DB_NAME`.
4. **Seed initial demo data & train the model (first run):**
   The prebuilt binary `.joblib` model file is omitted to keep this skill package lightweight. Seed the database and train the Random Forest model locally (takes a few seconds; `predictor.predict_demand()` will also auto-train on demand if the `.joblib` file is missing):
   ```bash
   python -c "from data.seed_data import seed_database; seed_database()"
   python -m ml.train_model
   ```

## Workflows

### 1. Run the 4-Agent Restocking Pipeline (Headless / CLI)
Use `HealthSupplyAgentOrchestrator` to analyze one medicine or the full catalog without launching a browser:

```python
import json
from agents.orchestrator import orchestrator

# Single medicine (e.g., medicine_id=1, 7-day forecast horizon)
state = orchestrator.run_workflow_for_medicine(medicine_id=1, forecast_period=7)
print(json.dumps(state.to_dict(), indent=2, default=str))

# Or scan the entire medicine catalog
results = orchestrator.run_catalog_scan(forecast_period=7)
for st in results:
    print(st.medicine_id, st.status, st.restock_data.get("recommended_quantity"))
```

Explain each agent's step clearly to the user:
1. **Inventory Analyst Agent** — checks current stock, reorder threshold, expiry window, and 30-day demand trend (*Surging*, *Stable*, *Declining*).
2. **Demand Forecaster Agent** — runs recursive multi-step Random Forest forecasting over 7, 14, or 30 days and reports held-out evaluation metrics (MAE, RMSE, R2).
3. **Restock Optimization Agent** — applies `max(0, Predicted Demand + Safety Stock - Current Stock)` and assigns priority (*Critical*, *High*, *Medium*, *Low*).
4. **Procurement & Compliance Agent** — validates supplier lead time and pricing, then saves a purchase order proposal with status `Awaiting Approval`.

### 2. Forecast Demand Only
```python
from ml.predictor import predictor

forecast = predictor.predict_demand(medicine_id=1, forecast_days=14)
print(forecast)
```

### 3. Human-in-the-Loop Purchase Order Decisions
**Always show the proposed quantity, unit price, estimated total cost, supplier, lead time, and reason to the user and ask for explicit confirmation before executing any approval, quantity edit, rejection, or fulfillment call.**

```python
from services.restock_service import RestockService

# List pending proposals
pending = RestockService.get_all_recommendations(status_filter="Pending")
print(pending)

# Only AFTER explicit user confirmation:
RestockService.approve_recommendation(
    recommendation_id=1,
    approved_qty=350,          # Optional override; omit to keep recommended qty
    fulfill_immediately=False  # Set True only if user asks to simulate delivery receipt
)

# Or reject with reason:
RestockService.reject_recommendation(recommendation_id=1, rejection_reason="Sufficient buffer stock")

# Or mark an approved order as delivered (increments inventory stock):
RestockService.fulfill_order(recommendation_id=1)
```

### 4. Scan Inventory & Expiry Alerts
```python
from services.alert_service import AlertService

new_count = AlertService.scan_and_generate_alerts()
print(f"Generated {new_count} new alerts.")
```

### 5. Launch the Streamlit Dashboard
```bash
streamlit run app.py
```
The dashboard opens with 9 views: Dashboard, Inventory, Sales History, Demand Forecast, Smart Restocking, Alerts, Agent Activity, Procurement Approvals, and Model Performance.

### 6. Run the Automated Verification Suite
```bash
python -m tests.run_all_tests
```
Runs 6 checks covering database CRUD, feature engineering leakage checks, Random Forest training & metrics, multi-horizon forecasting, 4-agent workflow execution, and HITL approval lifecycle.

## Using Real Pharmacy Data
To work with a pharmacy's own inventory and sales history instead of the included 1-year synthetic benchmark:
- Add or adjust medicines via the **Inventory** view in Streamlit or `services/inventory_service.py`.
- Import historical sales CSV files via the **Sales History** view or `services/sales_service.py`.
- Re-run `python -m ml.train_model` to retrain the Random Forest regressor on the updated database using a leakage-free temporal train/test split (last 60 days held out for evaluation).

## Optional Agensi Health Reference Tools
When the user asks for external drug-label context, WHO health reference data, or clinical trial background alongside supply planning (for example, checking formulations or public health guidance during a surge), you may optionally call these Agensi data tools—**only if helpful and after quoting/confirming the call price with the user**:
- `valyu.health.references.search` — drug labels and WHO health data
- `valyu.health.trials.search` — clinical trials lookup

The core forecasting, alerts, restocking math, and procurement workflow run completely locally with zero external API keys.

## Package Notes
- `data/synthetic_pharmacy_sales.csv` provides a 1-year synthetic benchmark dataset for immediate testing.
- `models/model_metrics.json` and `models/feature_names.json` contain benchmark evaluation metrics (Random Forest MAE: `4.49`, RMSE: `6.61`, R2: `0.705` vs Linear Regression baseline MAE: `4.63`, RMSE: `6.83`, R2: `0.685`).
- Avoid committing or exposing real secrets in `.env`; keep `.env` local.
