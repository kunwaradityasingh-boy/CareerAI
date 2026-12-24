# CareerAI — AI-Powered Career & Placement Intelligence Platform

Full-stack career and placement intelligence platform built with a **Python backend**, **Alembic database migrations**, **OTP-verified authentication**, **student profile & resume APIs**, and a dedicated **frontend**.

---

## Key Features
- **Authentication & OTP Verification:** Registration, password hashing, pending registrations, and OTP challenge flow (`backend/routers/auth.py`, Alembic migrations).
- **Student Profiles:** Profile creation, updates, and structured schemas (`backend/routers/student_profile.py`).
- **Resume Intelligence:** Resume processing router and schemas (`backend/routers/resume.py`).
- **Database Migrations:** Versioned schema management via **Alembic** (`alembic/versions/`).
- **Automated Testing:** Test suite configured via `pytest.ini` (`tests/`, `test_otp_service.py`).

---

## Project Structure

```text
CareerAI/
├── backend/
│   ├── core/          # Config & security helpers
│   ├── routers/       # auth, resume, student_profile APIs
│   ├── schemas/       # Request/response schemas
│   ├── services/      # Business logic services
│   ├── database.py
│   ├── main.py
│   ├── models.py
│   └── requirements.txt
├── frontend/          # Web frontend
├── alembic/           # Versioned database migrations
├── scripts/           # Utility scripts
└── tests/             # Automated tests
```

---

## Quick Start

```powershell
# 1. Install backend dependencies
pip install -r backend/requirements.txt

# 2. Apply database migrations
alembic upgrade head

# 3. Run backend tests
pytest -v
```

---

## License
Released under the [MIT License](LICENSE) © 2026 **Kunwar Aditya Singh**.
