# IntelliWork — DCRM Fault Detection Prototype

A web-based prototype for exploring circuit-breaker fault patterns from resistance-waveform data. It combines a Flask prediction API, a Random Forest classifier, and browser dashboards for manual analysis and simulated monitoring.

> **Scope and limitation:** The current repository includes synthetic waveform generation and a model trained on synthetic data. It is a demonstration/prototype, not a validated industrial predictive-maintenance system. The monitoring stream is simulated; the presence of an interface labelled “hardware mode” does not establish a working ESP32 telemetry integration.

## What it does

- Accepts waveform values for classification through a Flask API.
- Extracts nine signal features: peak count, peak height, mean, standard deviation, minimum, maximum, plateau duration, maximum slope, and minimum slope.
- Classifies four synthetic waveform classes: Normal, Spike, Plateau, and Unstable.
- Provides a browser interface for manual/CSV analysis and a separate simulated monitoring dashboard.
- Exposes API endpoints for health checks, simulated streaming, prediction, and simulation.

## Architecture

```text
Browser dashboards
  ├── Analysis UI (index.html / app_v2.js)
  └── Monitoring UI (monitor_v2.html / monitor_v2.js)
             │
             ▼
Flask API (DCRM_Project/backend/stream_api.py)
  ├── /health
  ├── /stream       synthetic waveform stream
  ├── /predict      classify submitted waveform
  └── /simulate     generate and classify synthetic waveform
             │
             ▼
Feature extraction → Random Forest model
```

## Technology

- **Backend:** Python, Flask, Flask-CORS
- **ML / signal processing:** scikit-learn, NumPy, SciPy, Joblib
- **Frontend:** HTML, CSS, JavaScript, Chart.js
- **Deployment configuration:** Vercel static frontend configuration; Hugging Face Space URL configured in the frontend JavaScript

## Run locally

Use Python 3.8+ and run the backend from its own directory because the API loads the model and dataset using paths relative to the working directory.

```bash
git clone https://github.com/akhawattushar/IntelliWork.git
cd IntelliWork/DCRM_Project/backend

python -m venv .venv

# Windows PowerShell
.venv\\Scripts\\Activate.ps1
# macOS / Linux
# source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install flask flask-cors numpy scipy scikit-learn joblib pandas

python stream_api.py
```

The API starts on port **7860** (not 5000):

- `http://127.0.0.1:7860/`
- `http://127.0.0.1:7860/health`
- `http://127.0.0.1:7860/stream`

Open a second terminal at the repository root to serve the static frontend:

```bash
cd IntelliWork
python -m http.server 8000
```

Then open:

- Analysis UI: `http://127.0.0.1:8000/index.html`
- Monitoring UI: `http://127.0.0.1:8000/monitor_v2.html`

The JavaScript currently points to the configured Hugging Face backend URL. For local testing, change the `API_URL` constant in both `app_v2.js` and `monitor_v2.js` to `http://127.0.0.1:7860`. The local API must be running for API-backed features to work.

## API reference

### `GET /`
Returns API name, version, status, and endpoint list.

### `GET /health`
Returns service status and whether the model loaded successfully.

### `GET /stream`
Generates a synthetic waveform and returns its simulated class and timestamps. This is not live sensor telemetry.

### `POST /predict`
Request:

```json
{
  "waveform": [2.5, 2.6, 2.4, 2.7, 2.5, 2.6, 2.4, 2.7, 2.5, 2.6]
}
```

Returns a predicted class, class probabilities, extracted features, and a timestamp. The input must contain at least 10 points.

### `POST /simulate`
Accepts an optional `fault_type` value (`normal`, `spike`, `plateau`, or `unstable`) and returns a generated waveform with its model prediction.

## Model and evaluation

The training script is `DCRM_Project/backend/train_dcrm_classifier.py`. It:

1. Loads `synthetic_dcrm_dataset.csv`.
2. Extracts the nine features listed above.
3. Splits the synthetic samples into training and test subsets.
4. Trains a 200-tree Random Forest classifier.
5. Prints test-split metrics and saves `dcrm_fault_classifier_v2.joblib`.

Any reported test accuracy is an evaluation on a held-out portion of the synthetic dataset. It must not be presented as accuracy on real circuit-breaker measurements. Real-world performance requires measured, labelled field data and independent validation.

To retrain, run from `DCRM_Project/backend`:

```bash
python train_dcrm_classifier.py
```

## Repository map

- `index.html`, `app_v2.js`, `style.css` — analysis interface
- `monitor_v2.html`, `monitor_v2.js`, `monitor_v2.css` — monitoring dashboard
- `DCRM_Project/backend/stream_api.py` — Flask API
- `DCRM_Project/backend/train_dcrm_classifier.py` — model training
- `DCRM_Project/backend/dcrm_fault_classifier_v2.joblib` — saved model artifact
- `DCRM_Project/backend/synthetic_dcrm_dataset.csv` — synthetic training dataset
- `DCRM_Project/Docs/` — deployment and integration notes

## Current limitations

- The classifier is trained using synthetic data; real-device validation is not documented here.
- The `/stream` endpoint generates synthetic waveforms.
- The UI's hardware-mode presentation should not be interpreted as proof of a connected ESP32 data pipeline.
- Confidence values are model probabilities, not calibrated guarantees of fault certainty.
- The frontend's hosted API URL is configured in JavaScript; hosted service availability can change independently of this repository.

## Project context

Developed as a Smart India Hackathon 2025 project. The repository documents a prototype and its current implementation; proposed future integrations are not described as completed features.

## Links

- [GitHub repository](https://github.com/akhawattushar/IntelliWork)
- [GitHub profile](https://github.com/akhawattushar)
