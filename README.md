# Night's Watch — eclipse_hack_pvt

Hackathon project: an AI operations dashboard that watches a live data stream, flags
anomalies, tracks drift, and explains model decisions — wrapped in a Streamlit UI.

**Built for:** Eclipse hackathon · **Stack:** Python · Streamlit · scikit-learn

## What's inside

| File | Purpose |
|---|---|
| `app.py` | Streamlit entry point (login / landing) |
| `pages/` | Additional Streamlit views |
| `anomaly_detector.py` | Anomaly detection logic |
| `drift_detector.py` | Data / concept drift detection |
| `explainability.py` | Model explanations |
| `trust_engine.py` / `policy_checker.py` | Trust scoring and policy checks |
| `data_loader.py` / `feature_engineer.py` | Data loading and feature engineering |
| `simulate_live.py` / `synthetic_drift_generator.py` | Demo data and drift simulation |
| `server.py` / `main.py` | Supporting services |

## Run locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```
