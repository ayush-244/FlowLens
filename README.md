<div align="center">
  <img src="frontend/public/favicon.svg" alt="FlowLens logo" width="88" height="88" />

  <h1>FlowLens</h1>

  <p><strong>1D-CNN Network Traffic Flow Classification &amp; 5G Core Topology Explorer</strong></p>
  <p><em>Explore the network. Classify the signal.</em></p>

  <p>
    <img alt="React 19" src="https://img.shields.io/badge/React-19-181715?style=for-the-badge&amp;logo=react&amp;logoColor=F2EEE8" />
    <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-6.0-181715?style=for-the-badge&amp;logo=typescript&amp;logoColor=F2EEE8" />
    <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-2.1.0-181715?style=for-the-badge&amp;logo=fastapi&amp;logoColor=F2EEE8" />
    <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-1D--CNN-D96C4F?style=for-the-badge&amp;logo=pytorch&amp;logoColor=080808" />
  </p>

  <p>
    <a href="#overview">Overview</a> ·
    <a href="#features">Features</a> ·
    <a href="#architecture">Architecture</a> ·
    <a href="#getting-started">Getting Started</a> ·
    <a href="#model-evaluation">Model Evaluation</a> ·
    <a href="#api-reference">API Reference</a>
  </p>
</div>

---

## Overview

**FlowLens** is an end-to-end full-stack machine learning application for classifying network traffic flow records using dataset-specific **1D Convolutional Neural Networks (`TrafficCNN-1D`)**. It pairs a FastAPI inference service and PyTorch training/evaluation pipeline with an interactive React interface for inspecting feature schemas, running single or batch predictions, and exploring a logical 5G core network topology.

> [!NOTE]
> The animated 5G topology globe is illustrative and separate from model inference. FlowLens classifies supplied flow-feature records; it does not capture live packets or monitor production network infrastructure.

![FlowLens Overview with interactive logical 5G topology](docs/images/overview.png)
*Overview in dark mode featuring the Obsidian / Ember theme and interactive 5G core topology.*

---

## Features

### Flow Classification & Inference
- **Five Dataset Configurations:** Supports **UNSW-NB15** (attack & normal traffic) and **ISCX VPN-nonVPN** across **15s, 30s, 60s, and 120s** flow windows.
- **Guided Held-Out Examples:** Load real held-out dataset records directly into the classifier without manual entry.
- **Schema-Driven Forms:** Dynamically builds inputs from backend `/schema` metadata with collapsible feature review/editing and validation.
- **Single & Batch Predictions:** Classify individual feature records (`POST /predict`) or JSON batches of 1–100 records (`POST /predict/batch`).
- **JSON Import & Export:** Download sample batches or templates, import custom JSON payloads, and export prediction outputs.
- **Transparent Output:** Displays predicted class, top softmax confidence, per-class score distributions, and original dataset labels for unedited built-in examples.

### Interface & 5G Core Visualization
- **Three Focused Views:** Overview (`#/overview`), Traffic Classifier (`#/classifier`), and About (`#/about`).
- **Interactive 5G Topology Globe:** Custom rotating SVG visualization covering `UE`, `gNB`, `AMF`, `SMF`, `UPF`, `UDM`, and `DN` nodes.
- **Node Inspector:** Click components to inspect architectural relationships, trace user-plane paths, and toggle control-plane connections.
- **Obsidian / Ember Design System:** Charcoal surfaces, warm typography, coral accents, persistent dark/light theme toggle, keyboard navigation, and reduced-motion support.

### Machine Learning Workflow
- **TrafficCNN-1D Architecture:** Three `Conv1d` + `BatchNorm1d` + `ReLU` blocks (`1 → 32 → 64 → 128` channels) with max pooling, adaptive max pooling, dropout (`0.30` / `0.20`), and fully connected classification layers.
- **Fitted Preprocessing:** Persisted `scikit-learn` imputation, numerical scaling, categorical encoding, and class mappings (`preprocessor.joblib`).
- **Label-Fraction Experiments:** Training workflows across `10%`, `25%`, `50%`, and `100%` of training labels.
- **Comprehensive Evaluation:** Automated generation of accuracy, macro/weighted precision, recall, F1, per-class reports, and confusion matrices.

---

## Architecture

```mermaid
flowchart LR
    A[Demo record or JSON input] --> B[React + TypeScript UI]
    B -->|GET /schema, POST /predict| C[FastAPI Backend]
    C --> D[Fitted Preprocessor<br/>preprocessor.joblib]
    D --> E[TrafficCNN-1D<br/>model.pt in eval mode]
    E --> F[Predicted Class &<br/>Softmax Scores]
    F --> B
```

1. **Schema Discovery:** The frontend queries `GET /schema?dataset=<key>` to render dataset-specific feature fields and types (`numeric` or `categorical`).
2. **Validation & Preprocessing:** FastAPI validates incoming payloads via Pydantic and transforms raw records through the dataset's saved `preprocessor.joblib`.
3. **Inference:** The preprocessed tensor is evaluated by the matching `100%` label-fraction `TrafficCNN-1D` checkpoint under `model.eval()` and `torch.no_grad()`.

---

## Supported Datasets

| Configuration | API Key | Classification Task | Raw Features |
| --- | --- | --- | ---: |
| **UNSW-NB15** | `UNSW_NB15` | Normal traffic & attack-category classification | 42 |
| **ISCX 15s** | `ISCX_15s` | Application & VPN / non-VPN traffic (15s window) | 23 |
| **ISCX 30s** | `ISCX_30s` | Application & VPN / non-VPN traffic (30s window) | 23 |
| **ISCX 60s** | `ISCX_60s` | Application & VPN / non-VPN traffic (60s window) | 23 |
| **ISCX 120s** | `ISCX_120s` | Application & VPN / non-VPN traffic (120s window) | 23 |

> Records consist of measured flow statistics—not IP addresses, website URLs, or raw `.pcap` packet captures.

---

## Technology Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS, Lucide React, Motion for React, Recharts |
| **Visualization** | Custom SVG 5G topology geometry and animations |
| **Backend API** | FastAPI, Pydantic, Uvicorn |
| **ML & Data** | PyTorch, scikit-learn, NumPy, Pandas, Joblib |
| **Evaluation & Plots** | scikit-learn metrics, Matplotlib, Seaborn |

*FlowLens runs entirely on local model checkpoints and preprocessing artifacts—no external database or third-party AI API key is required.*

---

## Getting Started

### Prerequisites
- **Python 3.11** (with virtual environment support)
- **Node.js 22.18+** and `npm`
- **Local Artifacts:** Matching `model.pt` and `preprocessor.joblib` files for the five dataset configurations

> Commands below use **Windows PowerShell**, matching the repository's target environment.

### 1. Clone the repository

```powershell
git clone https://github.com/ayush-244/FlowLens.git
cd FlowLens
```

### 2. Install Python dependencies

From the project root:

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe -m pip check
```

### 3. Start the FastAPI backend

```powershell
cd backend
..\venv\Scripts\python.exe -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Keep this terminal running. Interactive Swagger docs are available at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs), and artifact readiness can be verified at [http://127.0.0.1:8000/health](http://127.0.0.1:8000/health).

### 4. Start the React frontend

In a new terminal at the project root:

```powershell
cd frontend
npm ci
npm run dev -- --host 127.0.0.1 --port 5173 --strictPort
```

Open **[http://127.0.0.1:5173](http://127.0.0.1:5173)** in your browser.

### Environment configuration

- **Frontend API URL:** Defaults to `http://127.0.0.1:8000`. To override it, copy `frontend/.env.example` to `frontend/.env`:
  ```dotenv
  VITE_API_BASE_URL=http://127.0.0.1:8000
  ```
- **Backend CORS Origins:** Set `FRONTEND_ORIGINS` as a comma-separated list of allowed origins, then restart the backend.

### Required local artifacts

Each configured dataset requires:

```text
backend/models/<dataset_key>_100pct/model.pt
datasets/processed/<dataset_key>/preprocessor.joblib
```

For example, `UNSW_NB15` reads `backend/models/UNSW_NB15_100pct/model.pt` and `datasets/processed/UNSW_NB15/preprocessor.joblib`. Raw CSV/ARFF datasets and `.npz` splits are excluded from Git—**running inference does not require retraining**.

---

## Demo Workflow

1. Navigate to **Traffic Classifier** (`#/classifier`) and select a dataset.
2. Pick a **Demo record** and click **Load example**.
3. Optionally expand **Review or edit features** to inspect or tweak individual flow values.
4. Click **Classify Traffic** to run backend inference.
5. Compare the predicted class and confidence score against the record's original held-out label (displayed separately for unedited examples).

For **Batch JSON** inference:
- Switch to the **Batch JSON** tab and click **Load sample batch**, or **Download sample JSON** to inspect/edit locally and re-import (1–100 records per request, including all schema fields with `null` for missing values).

> [!IMPORTANT]
> Built-in examples are sampled from held-out test records without cherry-picking for accuracy, so models may misclassify individual examples.

---

## Model Evaluation

The table below reports the **stored held-out test results** from [the evaluation summary](backend/results/all_datasets_evaluation/summary.csv) for the serving `100%` training-label checkpoints:

| Dataset | Test Samples | Accuracy | Macro Precision | Macro Recall | Macro F1 | Weighted F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **UNSW-NB15** | 55,945 | 71.96% | 53.85% | 44.38% | 40.97% | 74.28% |
| **ISCX 15s** | 3,615 | 60.97% | 56.76% | 51.01% | 50.69% | 59.76% |
| **ISCX 30s** | 2,728 | 61.40% | 57.25% | 52.86% | 53.44% | 60.48% |
| **ISCX 60s** | 2,946 | 53.05% | 49.87% | 41.94% | 41.67% | 51.98% |
| **ISCX 120s** | 1,919 | 57.48% | 53.85% | 43.19% | 43.52% | 54.51% |

- Metrics are evaluated on each dataset's held-out test split with training and validation data excluded.
- Because tasks and class counts differ across datasets, scores are not directly comparable across rows.
- Aggregate accuracy can mask lower recall on minority classes, and softmax confidence is **not** a calibrated probability.
- Additional candidate experiments live under [evaluation_results/](evaluation_results/) and are independent of the checkpoints served by `backend/main.py`.

### Reproduce training & evaluation

To regenerate splits, checkpoints, and evaluation artifacts locally, obtain the source datasets under their original license terms:
- **UNSW-NB15:** CSV files placed under `datasets/CSV Files/Training and Testing Sets/`
- **ISCX VPN-nonVPN:** `TimeBasedFeatures-Dataset-{15s,30s,60s,120s}.arff` placed under `datasets/Scenario B-ARFF/`

Run the pipeline from the project root:

```powershell
# 1. Fit preprocessors and generate train/val/test splits
.\venv\Scripts\python.exe datasets/preprocess_dataset.py

# 2. Train TrafficCNN-1D across all 5 datasets and 4 label fractions (10%, 25%, 50%, 100%)
.\venv\Scripts\python.exe backend/train_cnn.py

# 3. Evaluate the serving 100% checkpoints on held-out test splits
.\venv\Scripts\python.exe backend/evaluate_all_datasets.py
```

---

## API Reference

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | API metadata and available endpoint paths |
| `GET` | `/health` | Service status, compute device (`cpu`/`cuda`), and missing-artifact check |
| `GET` | `/datasets` | Configured datasets and model/preprocessor availability |
| `GET` | `/schema?dataset=UNSW_NB15` | Raw feature names and types (`numeric` / `categorical`) |
| `POST` | `/predict` | Classify a single feature record (`dataset`, `features`) |
| `POST` | `/predict/batch` | Classify 1–100 records (`dataset`, `records`) |
| `GET` | `/metrics` | Stored dataset-level evaluation metrics (`?dataset=` optional) |
| `GET` | `/metrics/{dataset}/classes` | Per-class precision, recall, F1, and support |
| `GET` | `/metrics/{dataset}/confusion-matrix` | Confusion-matrix labels and integer counts |

---

## Verification

Run frontend checks and backend integration tests from the project root:

```powershell
# Frontend route tests and TypeScript + Vite production build
npm --prefix frontend run test:routes
npm --prefix frontend run build

# Backend & API contract checks (requires backend running with local artifacts)
.\venv\Scripts\python.exe backend/test_backend_ready.py
.\venv\Scripts\python.exe backend/test_api_validation.py
.\venv\Scripts\python.exe backend/test_all_datasets.py
.\venv\Scripts\python.exe frontend/scripts/verify_api.py
```

---

## Project Structure

```text
Traffic-Flow-Classification/
├── backend/
│   ├── main.py                      # FastAPI server and TrafficCNN-1D inference
│   ├── train_cnn.py                 # Training pipeline across label fractions
│   ├── evaluate_all_datasets.py     # Held-out evaluation generator
│   ├── models/                      # Saved PyTorch checkpoints & reports
│   ├── results/                     # Evaluation summaries, confusion matrices, plots
│   └── test_*.py                    # Readiness, validation, and dataset checks
├── datasets/
│   ├── preprocess_dataset.py        # Preprocessing & split generation
│   ├── verify_dataset.py            # Processed split verification
│   └── processed/                   # Fitted preprocessor.joblib & local .npz splits
├── evaluation_results/              # Experimental candidate models & comparisons
├── frontend/
│   ├── public/                      # Favicon and static assets
│   ├── src/
│   │   ├── components/              # Navigation, theme, 5G globe, shared UI
│   │   ├── data/                    # Built-in held-out demo examples
│   │   ├── pages/                   # Overview, Traffic Classifier, About
│   │   └── services/                # Backend API client
│   ├── scripts/                     # Route tests and API verification
│   ├── .env.example
│   └── package.json
├── docs/images/                     # README preview screenshots
├── requirements.txt
└── README.md
```

---

## Scope & Future Work

FlowLens is a portfolio and academic showcase for dataset-based 1D-CNN network traffic classification. It does not currently perform live packet capture, connect to a deployed 5G core, or provide production intrusion detection.

Potential next steps include minority-class imbalance handling, softmax confidence calibration, evaluation on newer 5G flow datasets, and an isolated live-capture adapter.

---

## Contributing

1. Fork the repository and create a feature branch.
2. Keep changes aligned with existing dataset schemas and preprocessing contracts.
3. Run the relevant verification checks and document the results.
4. Open a pull request explaining the change and its impact.

Dataset access and redistribution remain subject to the original providers' terms. Only load trusted model and preprocessing artifacts.
