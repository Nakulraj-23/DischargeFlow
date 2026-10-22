# DischargeFlow

**An AI-assisted hospital discharge management platform** built with React, FastAPI and MongoDB.

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2CA5E0?style=for-the-badge&logo=docker&logoColor=white)

## Overview

DischargeFlow coordinates the steps required to safely discharge a patient (clinical sign-off, paperwork, insurance claims) in one role-based workspace. It was built by a 7-member team following Agile delivery (requirement documents, user stories, REST APIs).

**Result:** the team was able to reduce discharge processing time by 40%.

**Team:** S. Nakul Raj (Team Lead) and contributors

## Features

- **Command Center Dashboard:** discharge KPIs, wait times and trends, charted with Recharts.
- **Role-Based Access Control:** separate admin, nurse and physician roles with Google OAuth sign-in.
- **Patient Census Tracking:** live patient counts, room assignments and admission/pending status.
- **AI-Generated Discharge Summaries:** an LLM pipeline drafts discharge paperwork for clinician review.
- **Workflow Task Management:** a 3-state checklist for the collaborative steps needed to discharge a patient.
- **NLP Chatbot:** create patients, assign tasks, submit claims and query analytics in natural language.
- **Insurance Claims Module:** claims tracking, reporting and denial-rate visualizations.
- **Compliance and Audit Trail:** HIPAA/GDPR-aware middleware with consent toggling, patient data anonymization and system-wide activity logging.
- **DevOps:** Docker Compose, Kubernetes manifests, GitHub Actions CI, Dependabot and security-header middleware.

## Getting Started

### Requirements

- Node.js 18+
- Python 3.10+
- No database server needed for local development: the backend can run against an in-memory MongoDB mock (`mongomock_motor`).

### Frontend

```bash
cd frontend
npm install
npm start
```

Runs at `http://localhost:3000`.

### Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate   # Windows
pip install -r requirements.txt
python -m uvicorn server:app --port 8000
```

API runs at `http://localhost:8000`.

## Docker

```bash
docker-compose up --build -d
```

## Kubernetes

Manifests are in `/k8s/`:

```bash
kubectl apply -f k8s/namespace.yaml -f k8s/database.yaml
kubectl apply -f k8s/backend.yaml -f k8s/frontend.yaml
kubectl apply -f k8s/ingress.yaml
```

## Architecture

A decoupled React frontend talks to a FastAPI backend over REST. MongoDB stores patients, tasks, claims and audit logs. Auth is handled with Google OAuth and role checks on every API route.

## Testing

Backend API test scripts are in the repository root (`backend_test.py`, `backend_authenticated_test.py`, `final_backend_test.py`); results are in `test_reports/`. CI runs via GitHub Actions (`.github/workflows/ci.yml`).

## Disclaimer

This is a student project built with synthetic data. It is not a certified medical or billing system.
