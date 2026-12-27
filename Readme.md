# CareerAI — AI-Powered Career & Placement Intelligence Platform

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-Vite-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Alembic](https://img.shields.io/badge/Migrations-Alembic-6E56CF?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-35D6F2?style=flat-square)

Full-stack career and placement intelligence platform built with a **FastAPI backend**, **Alembic database migrations**, **OTP-verified authentication**, **student profile & resume APIs**, and a **React + Vite frontend**.

---

## Architecture

```mermaid
flowchart LR
  UI["React + Vite Frontend<br/>(frontend/)"] --> API["FastAPI Backend<br/>(backend/main.py)"]
  API --> AUTH["Auth & OTP Router"]
  API --> PROF["Student Profile Router"]
  API --> RES["Resume Router"]
  AUTH --> DB[("Database<br/>(Alembic Migrations)")]
  PROF --> DB
  RES --> DB
```

---

## Key Features

- **Authentication & OTP Verification:** Registration, password hashing, pending registrations, and OTP challenge flow (`backend/routers/auth.py`).
- **Student Profiles:** Profile creation, updates, and structured validation schemas (`backend/routers/student_profile.py`).
- **Resume Intelligence:** Resume processing router and analysis schemas (`backend/routers/resume.py`).
- **Database Migrations:** Versioned schema management via **Alembic** (`alembic/versions/`).
- **Health Monitoring:** Built-in `/` and `/health` database connectivity endpoints.
- **Automated Testing:** Test suite configured via `pytest.ini` (`tests/`, `test_otp_service.py`).
- **Frontend Deployment Workflow:** Automated GitHub Actions workflow (`.github/workflows/deploy.yml`).

---

## API Endpoints Overview

| Route / Group | Module | Description |
| :--- | :--- | :--- |
| `GET /` | `backend/main.py` | API status check |
| `GET /health` | `backend/main.py` | Database connectivity health check |
| Auth & OTP routes | `backend/routers/auth.py` | Registration, login, and OTP verification |
| Student Profile routes | `backend/routers/student_profile.py` | Create, read, and update student profiles |
| Resume routes | `backend/routers/resume.py` | Resume upload and analysis endpoints |

> Interactive API docs are available at `http://localhost:8000/docs` when the FastAPI server is running.

---

## Project Structure

```text
CareerAI/
├── .github/workflows/
│   └── deploy.yml         # Frontend deployment workflow
├── backend/
│   ├── core/              # Config & security helpers
│   ├── routers/           # auth, resume, student_profile APIs
│   ├── schemas/           # Pydantic request/response schemas
│   ├── services/          # Business logic services
│   ├── database.py        # SQLAlchemy engine & session setup
│   ├── main.py            # FastAPI application entrypoint
│   ├── models.py          # Database models
│   └── requirements.txt   # Backend Python dependencies
├── frontend/              # React + Vite web application
├── alembic/               # Versioned database migrations
├── scripts/               # Utility scripts
└── tests/                 # Automated pytest suite
```

---

## Quick Start

### Backend

```powershell
# 1. Install backend dependencies
pip install -r backend/requirements.txt

# 2. Apply database migrations
alembic upgrade head

# 3. Run the FastAPI server
uvicorn backend.main:app --reload

# 4. Run backend tests
pytest -v
```

### Frontend

```powershell
cd frontend
npm install
npm run dev
```

---

## License

Released under the [MIT License](LICENSE) © 2026 **Kunwar Aditya Singh**.
