<div align="center">
  <img src="docs/banner.svg" width="100%" alt="FlowCare AI — Hospital Operations Intelligence" />
</div>

<p align="center">
  <a href="#overview"><strong>Overview</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#architecture"><strong>Architecture</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#screenshots"><strong>Screenshots</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#quick-start"><strong>Quick Start</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#testing"><strong>Testing</strong></a>
</p>

---

## Overview

**FlowCare AI (BedFlow-AI)** is a hospital operations intelligence and bottleneck resolution agent built for the **Cypher 2026 Hackathon** (*"The Blocked Bed"* challenge). Using a fictional demonstration dataset (**Sanjeevani Multispeciality Hospital**), it connects telemetry across 8 operational categories, detects cascading bottlenecks, traces cross-domain causal links, ranks priorities transparently (`0–100`), and queues human-reviewed actions with an immutable audit trail.

> **Clinical Safeguard Notice:** FlowCare AI is strictly an operational decision-support prototype on fictional data. It does not perform clinical diagnoses, modify prescriptions, or execute autonomous hospital actions.

## Problem Statement

Acute hospital bed congestion is rarely a raw bed shortage—it cascades across:
1. **Upstream Bed Blocks:** Discharge-ready inpatients waiting on billing approvals, signatures, or pharmacy clearance.
2. **ER Intake Choke:** Blocked ward beds preventing emergency triage placement.
3. **Delayed Diagnostics:** Overdue lab and imaging turnaround delaying admit/discharge decisions.
4. **Shift Handover Deficits:** Imbalanced staffing creating evening care bottlenecks.

## Solution

A **FastAPI + Pydantic** reasoning engine paired with a **10-view React + TypeScript** command center that correlates cross-domain evidence, explains its uncertainty explicitly, and keeps humans in the review loop.

---

## Key Features

- **Data Quality & Validation Engine:** Validates referential integrity across 8 connected hospital dataset categories.
- **8 Operational Problem Detectors:** Flags bed blocks, ED congestion, diagnostic latency, discharge delays, staffing imbalances, and related bottlenecks.
- **Cross-Domain Causal Links:** Surfaces propagation paths connecting upstream causes to downstream symptoms with explicit uncertainty notes.
- **Transparent Priority Queue (`0–100`):** Ranks issues deterministically using urgency, operational impact, and context modifiers alongside `REC-xxx` action steps.
- **Simulated Human-in-the-Loop Audit Trail:** Tracks proposed tasks through review and completion with immutable audit logs.
- **Configurable CORS:** Environment-driven allowed frontend origins (`CORS_ORIGINS`, documented in [`.env.example`](.env.example)).

---

## Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Python 3.11+, FastAPI, Uvicorn, Pydantic v2 |
| **Frontend** | React 18, TypeScript 5.7, Vite 6, Lucide React |
| **Data** | Synthetic hospital JSON & CSV datasets (8 categories) |
| **API Docs** | FastAPI OpenAPI / Swagger UI (`/docs`) |
| **Testing** | Pytest, HTTPX, endpoint verification scripts |

---

## Architecture

```mermaid
flowchart TD
    UI["React 18 + TypeScript Command Center<br/>(10 Operational Views)"] --> API["FastAPI REST API (backend/main.py)"]
    API --> DATA["data_service.py<br/>Validation & Referential Integrity"]
    API --> DET["detection_service.py<br/>8 Bottleneck Detectors"]
    DET --> CAUSAL["causal_service.py<br/>Cross-Domain Causal Links"]
    DET --> PRIO["priority_service.py<br/>0–100 Priority Scoring"]
    CAUSAL --> REC["recommendation_service.py<br/>REC-xxx Action Steps"]
    PRIO --> REC
    REC --> ACT["action_service.py<br/>Human Review Queue & Audit Log"]
    DATA --> STORE[("Synthetic Hospital Dataset<br/>(8 Categories)")]
```

---

## Screenshots

### Executive Operations Overview
![FlowCare AI Executive Dashboard](docs/screenshots/flowcare-dashboard.png)

### Operational Bottleneck Intelligence
![FlowCare AI Bottlenecks](docs/screenshots/flowcare-bottlenecks.png)

### Actionable Priority Queue & Recommendations
![FlowCare AI Priority Queue](docs/screenshots/flowcare-priority-queue.png)

### Root-Cause Cross-Domain Causal Links
![FlowCare AI Causal Links](docs/screenshots/flowcare-causal-links.png)

---

## Quick Start

### One-Click Launcher (Windows)
Double-click `start_flowcare.bat` to launch both backend and frontend and open `http://localhost:5173`.

### Manual Startup

**Backend (FastAPI):**
```bash
cd backend
python -m venv .venv
# Windows: .\.venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```
Interactive OpenAPI docs: `http://127.0.0.1:8000/docs`

**Frontend (React + Vite):**
```bash
cd frontend
pnpm install
pnpm dev
```
Web UI: `http://localhost:5173`

Optional environment overrides: copy [`.env.example`](.env.example) to `.env`.

---

## Testing

```bash
cd backend
pytest -v
```

**31 passed** covering referential integrity, all 8 operational detectors, cross-domain causal link generation, priority scoring, action review workflows, and the Sanjeevani scenario end to end.

---

## Future Improvements

- Persistent SQL/Postgres store for historical time-series replay
- Authentication and role-based access control for operational review queues
- Configurable hospital threshold rules via admin settings

---

## Author & Contact

**Hemanth Rajkumar A R** — B.Tech AI & ML, NMIT Bengaluru  
[GitHub](https://github.com/hemanthrajkumarar2007) &nbsp;&middot;&nbsp; [Portfolio](https://hemanth-rajkumar.vercel.app/) &nbsp;&middot;&nbsp; [LinkedIn](https://linkedin.com/in/hemanth-rajkumar) &nbsp;&middot;&nbsp; [Email](mailto:hemanthrajkumarar2007@gmail.com)
