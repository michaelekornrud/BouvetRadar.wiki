# Python Flask Backend

## Overview

**Purpose:** Exposes a small Flask API used by the frontend to retrieve CPV, NUTS, and STYRK data.

- CORS is enabled for the React app
- Entry point: `backend.main.create_app` registers all blueprints and runs on port 8080 in development

## API Endpoints

### Blueprints

- **`src.api.cpv_api.cpv_bp`** → CPV endpoints (driven by `src.service.cpv_service.CPVService`)
- **`src.api.nuts_api.nuts_bp`** → NUTS endpoints (driven by `src.service.ssb_service.NUTSService` which uses `src.service.ssb_service.SSBService`)
- **`src.api.styrk_api.styrk_bp`** → STYRK endpoints (driven by `src.service.ssb_service.STYRKService` which uses `src.service.ssb_service.SSBService`)

### Health Check

- **Health endpoint:** `GET /api/health`

## Project Structure

```
├── main.py                 # App entry point
├── api/                    # API layer
│   ├── cpv_api.py
│   ├── nuts_api.py
│   └── styrk_api.py
├── service/                # Service layer
│   ├── cpv_service.py
│   └── ssb_service.py
├── .python-version         # Python 3.13
└── pyproject.toml          # Dependencies
```

## Local Development

### Option A: Using pip

**Install dependencies:**
```bash
pip install "flask>=3.1.2" "flask-cors>=4.0.0" "pandas>=2.3.3" "requests>=2.32.5"
```

**Start the application:**
```bash
python main.py
```

### Option B: Using uv (if available)

```bash
uv run main.py
```

## Data Flow Architecture

### High-level Flow

- **CPV API** → `src.service.cpv_service.CPVService` (in-memory CPV catalog and helpers)
- **NUTS/STYRK APIs** → `src.service.ssb_service.NUTSService` / `src.service.ssb_service.STYRKService` → `src.service.ssb_service.SSBService` (fetches CSV from SSB KLASS versions at startup)