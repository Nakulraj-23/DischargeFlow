<div align="center">

# DischargeFlow

**A hospital discharge management dashboard.**
It turns a patient discharge into a shared checklist for physicians, nurses and pharmacists,
tracks insurance claims, and keeps an audit trail of every action.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-38B2AC?logo=tailwindcss&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.135-009688?logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
[![CI](https://github.com/Nakulraj-23/DischargeFlow/actions/workflows/ci.yml/badge.svg)](https://github.com/Nakulraj-23/DischargeFlow/actions/workflows/ci.yml)

![Command Center](docs/screens/01-command-center.png)

</div>

> **Status:** a working prototype with demo data. It is not a certified medical system and has
> not been audited for HIPAA or GDPR compliance. See [Limitations](#limitations).

**Contents:** [What it does](#what-it-does) · [Screenshots](#screenshots) · [Architecture](#architecture) ·
[Quickstart](#quickstart) · [API](#api) · [Limitations](#limitations) · [Docs](#docs) · [Team](#team)

## What it does

1. **Patient census.** Add patients and follow each one from admitted to pending discharge to discharged.
2. **Discharge workflow.** Starting a discharge creates 8 standard tasks (medication review, patient education, billing clearance, final vitals and more), each assigned to a role.
3. **Role-based tasks.** Physicians, nurses, pharmacists and admins each see their own queue. A task moves from pending to in progress to completed, and roles are notified in the app.
4. **AI discharge summary.** A physician can generate a draft summary with an LLM (Gemini) and must approve it before it is final.
5. **Insurance claims.** Create claims with diagnosis and procedure codes, update their status, and see billed, paid and denial-rate totals.
6. **Command assistant.** A chat box that maps typed commands such as "list patients" or "create task" to API actions.
7. **Audit and consent.** Writes are recorded in an audit log, with per-patient consent flags and an admin-only anonymise endpoint.
8. **Analytics.** Patient status, pending tasks by role and workflow counts on one page.

## Screenshots

| Tasks by role | Insurance and billing |
|---|---|
| ![Tasks](docs/screens/02-tasks.png) | ![Insurance](docs/screens/03-insurance.png) |

| Analytics | Command assistant |
|---|---|
| ![Analytics](docs/screens/04-analytics.png) | ![Assistant](docs/screens/05-assistant.png) |

All screenshots show seeded demo patients, not real people.

## Architecture

```mermaid
flowchart LR
    U[Physician / Nurse / Pharmacist / Admin] --> F[React dashboard<br/>Tailwind, shadcn/ui, Recharts]
    F -->|REST + JWT bearer token| A[FastAPI backend<br/>backend/server.py]
    A --> R[Role checks<br/>require_roles]
    A --> D[(Document store<br/>in-memory mongomock)]
    A --> L[LLM summary<br/>Gemini, optional]
    A --> G[Audit log]
    O[Hosted Google sign-in] -->|session id| A
```

| Layer | Technology |
|---|---|
| Frontend | React 19, React Router, Tailwind CSS, shadcn/ui (Radix), Recharts, Axios |
| Backend | FastAPI, Pydantic v2, PyJWT, Motor-style async data access |
| Data | MongoDB API through `mongomock-motor` (in memory) |
| Auth | Google sign-in through a hosted auth service, then a stateless 7-day JWT |
| Delivery | Dockerfiles, Docker Compose, Kubernetes manifests, GitHub Actions, Dependabot, Vercel config |

## Quickstart

Needs Node.js 18+ and Python 3.10+. No database server is required.

**Backend** (API on `http://localhost:8000`, interactive docs at `/docs`):

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn server:app --port 8000
```

**Frontend** (dashboard on `http://localhost:3000`):

```bash
cd frontend
npm install
REACT_APP_BACKEND_URL=http://localhost:8000 npm start
```

Load demo patients once the API is up:

```bash
curl -X POST http://localhost:8000/api/seed
```

Environment variables for the backend:

| Variable | Purpose | Default |
|---|---|---|
| `JWT_SECRET` | Signs session tokens. Set your own outside a demo. | an insecure demo value |
| `CORS_ORIGINS` | Allowed frontend origin | `http://localhost:3000` |
| `EMERGENT_LLM_KEY` | Enables AI discharge summaries | not set (feature off) |

## API

All routes are under `/api`. The full interactive reference is at `/docs` when the backend runs.

| Area | Routes |
|---|---|
| Auth | `POST /auth/session`, `GET /auth/me`, `POST /auth/logout` |
| Patients | `GET/POST /patients`, `GET/PUT /patients/{id}` |
| Workflows | `POST /workflows/initiate/{patient_id}`, `GET /workflows`, `PUT /workflows/{id}/complete` |
| Tasks | `GET/POST /tasks`, `GET /tasks/my`, `PUT /tasks/{id}` |
| AI | `POST /ai/generate-summary`, approve and fetch summary |
| Insurance | `GET/POST /insurance/claims`, `PUT /insurance/claims/{id}/status`, `GET /insurance/reports` |
| Assistant | `POST /chatbot/message` |
| Audit | `GET /audit/logs`, patient audit trail, consent update, anonymise |
| Ops | `GET /health`, `POST /seed` |

## Limitations

- **Data is in memory.** The backend uses `mongomock-motor`, so data resets when the server restarts. The MongoDB and Redis services in `docker-compose.yml` and `k8s/` are not used by the code yet.
- **Sign-in depends on a hosted service.** Login goes through Emergent's hosted Google auth, the platform the first version was scaffolded on.
- **The assistant is keyword-based.** It matches phrases to actions. It does not use a language model.
- **AI summaries need extra setup.** They require the `emergentintegrations` package and an `EMERGENT_LLM_KEY`.
- **Compliance is not certified.** The audit log, consent flags and security headers are building blocks, not a HIPAA or GDPR certification. Claims are stored as records and are not exchanged in X12 837 format.
- **Some dashboard figures are illustrative.** The discharge-time trend and weekly-discharge charts use sample values.
- **Tests are smoke scripts.** The scripts in `tests/` call a deployed API; CI checks that the backend compiles and the frontend builds.

## Docs

| File | For |
|---|---|
| [docs/PRD.md](docs/PRD.md) | Product requirements and what was implemented |
| [docs/DischargeFlow_Production_Specification.pdf](docs/DischargeFlow_Production_Specification.pdf) | The original specification |
| [docs/design_guidelines.json](docs/design_guidelines.json) | Colour, type and layout rules for the dashboard |

## Team

DischargeFlow is a team project by:

- [ftaakash](https://github.com/ftaakash)
- [Nakulraj-23](https://github.com/Nakulraj-23)
