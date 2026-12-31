# EchoPM — Predictive Maintenance & Utility Dashboard (PS 03)

Complete, runnable end-to-end software package featuring:
- **Dual-Stage Hybrid ML (`ml/train_model.py`):** Isolation Forest anomaly detector + Random Forest 8-class fault classifier with a 65% confidence Unknown Fault gate.
- **Flask Inference, Runway & BER Cost Server (`backend/app.py`):** Live MQTT subscriber, built-in fault-injection simulator, Safe Operating Runway estimator, and Indian market Spare Parts + Tiered Labour BER feasibility calculator.
- **Dark-Mode Industrial Dashboard (`frontend/dashboard.py`):** Matches the EchoPM UI with 1-Phase/3-Phase toggle, Novelty Cards, 6 IoT telemetry gauges, repair checklist, unknown fault fallback banner, and dual-axis trend charts.

## Quick Start (3 Steps)

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   Python 3.12 is recommended for the pinned NumPy and scikit-learn versions.

2. **Start the ML + Flask Backend (Terminal 1):**
   ```bash
   python backend/app.py
   ```
   *(Defaults to API port 5001; set `ECHOPM_PORT` in both terminals to use another port. Automatically trains and saves the `.pkl` ML models on first launch and starts streaming telemetry.)*

3. **Launch the Streamlit Dashboard (Terminal 2):**
   ```bash
   streamlit run frontend/dashboard.py
   ```
   The dashboard connects to `http://localhost:5001/api/v1` by default. Set `ECHOPM_API_BASE_URL` to override it, and set the same `ECHOPM_API_KEY` in both processes when API-key protection is enabled.

The ESP32 and backend use the MQTT broker configured in their source. The node publishes telemetry to `factory/line1/machine01/telemetry`; the dashboard's PWM Probe control sends `PWM_PROBE` to `factory/line1/machine01/command`. The probe requires an active broker connection.

## Public Deployment (Render)

The `render.yaml` Blueprint creates a Flask API service and a Streamlit dashboard service. To deploy:

1. In Render, create a new Blueprint from this GitHub repository and approve access to the private repo.
2. Deploy both services. The Blueprint generates a shared API key and connects the dashboard to the backend over Render's private network.
3. Open the public URL shown for the `echopm-dashboard` service.

The free plan may spin down after inactivity, and its local SQLite database/model artifacts are ephemeral. Telemetry history can reset after a restart.
