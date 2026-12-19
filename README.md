# ZolabzBot: AI Interview Bot Backend

A modular **FastAPI** backend for an AI-powered interviewer. It is designed to combine speech recognition, an LLM-driven question engine, resume parsing, computer-vision cues, and automated scoring behind one versioned REST API.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.112-009688?logo=fastapi&logoColor=white)
![Status](https://img.shields.io/badge/status-early%20development-orange)
![Code style](https://img.shields.io/badge/code%20style-black%20%2B%20ruff-000000)

> **Project status: early development.** The service skeleton, configuration, tooling, and team workflow are in place, and the API currently exposes health endpoints only. The AI modules described below are the planned scope, and the sections that follow mark what is live and what is not.

---

## Table of Contents

- [Overview](#overview)
- [Planned Capabilities](#planned-capabilities)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [Development Workflow](#development-workflow)
- [Testing and Code Quality](#testing-and-code-quality)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Maintainer](#maintainer)

---

## Overview

ZolabzBot is the backend for an automated interview assistant. A candidate's resume, voice, and video are processed by independent service modules. An orchestration layer turns the results into adaptive interview questions and a structured evaluation.

The codebase is organised so that each module (ASR, LLM, resume parsing, computer vision, scoring) can be built and tested by a different contributor and then integrated through a single FastAPI application.

---

## Planned Capabilities

| Module | Purpose | Status |
|---|---|---|
| **API layer** | Versioned REST endpoints (`/v1/...`), CORS, health checks | Implemented (health only) |
| **Resume parser** | Extract skills, experience, and education from uploaded resumes (spaCy) | Planned |
| **LLM interviewer** | Generate and adapt questions from the role and resume context | Planned |
| **Speech recognition (ASR)** | Transcribe candidate answers via a configurable ASR endpoint | Planned |
| **Computer vision** | Visual cues such as attention and presence during the session | Planned |
| **Retrieval (RAG)** | Vector search over question banks and rubrics (ChromaDB / FAISS) | Planned |
| **Scoring and reports** | Rubric-based evaluation and interview summary | Planned |
| **Auth and storage** | JWT authentication, PostgreSQL persistence, MinIO object storage | Planned |

---

## Architecture

```text
                        ┌──────────────────────────────────────┐
  Client / Frontend ──▶ │  FastAPI app   (app/main.py)         │
                        │  /v1/interview/...   CORS · routing  │
                        └───────────────┬──────────────────────┘
                                        │
        ┌───────────────┬───────────────┼───────────────┬────────────────┐
        ▼               ▼               ▼               ▼                ▼
  Resume parser     LLM service     ASR service     CV service      Scoring service
  (spaCy)           (LLM_ENDPOINT)  (ASR endpoint)  (planned)       (rubrics)
        └───────────────┴───────┬───────┴───────────────┴────────────────┘
                                ▼
              PostgreSQL · MinIO · Vector store (ChromaDB / FAISS)
```

Business logic lives in `app/services/`, while `app/api/` only handles HTTP concerns. This keeps each module independently testable.

---

## Tech Stack

| Area | Technology |
|---|---|
| Web framework | FastAPI, Uvicorn |
| Validation and settings | Pydantic v2, pydantic-settings, python-dotenv |
| Auth and security | PyJWT, Passlib (bcrypt) |
| NLP / LLM | spaCy, OpenAI SDK, configurable self-hosted LLM endpoint |
| Vector search | ChromaDB, FAISS (CPU) |
| HTTP clients | httpx, requests |
| Logging | Loguru |
| Testing | pytest |
| Code quality | Black, Ruff, pre-commit |

Exact versions are pinned in [`requirements.txt`](requirements.txt).

---

## Project Structure

```text
ZolabzBot/
├── app/
│   ├── main.py                    # FastAPI application entry point
│   ├── api/
│   │   └── v1/
│   │       └── routes/
│   │           └── interview.py   # /v1/interview endpoints
│   ├── core/                      # Settings, configuration, security
│   ├── services/                  # Business logic: ASR, LLM, CV, resume, scoring
│   ├── models/                    # Pydantic schemas and DB models
│   └── utils/                     # Shared helpers (audio, logging, etc.)
├── .env.example                   # Environment variable template
├── .pre-commit-config.yaml        # Black + Ruff hooks
├── CONTRIBUTING.md                # Contribution summary
└── requirements.txt               # Pinned dependencies
```

---

## Getting Started

### Prerequisites

- **Python 3.10** (3.11 and 3.12 are not supported yet)
- **Git**
- *(Optional)* Docker, and Postman or Thunder Client for API testing

### Installation

```bash
# 1. Clone
git clone https://github.com/PranavSrikarthik12/ZolabzBot.git
cd ZolabzBot

# 2. Create and activate a virtual environment
python3.10 -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install --upgrade pip
pip install -r requirements.txt

# 4. Configure environment
cp .env.example .env                # then edit the values
```

### Run the server

```bash
uvicorn app.main:app --reload
```

The server starts at `http://127.0.0.1:8000`. Interactive API docs are available at `/docs` (Swagger UI) and `/redoc`.

Quick check:

```bash
curl http://127.0.0.1:8000/
curl http://127.0.0.1:8000/v1/interview/health
```

---

## Configuration

Copy `.env.example` to `.env` and set the following. **Never commit `.env`**, because it is git-ignored for this reason.

| Variable | Example | Description |
|---|---|---|
| `DATABASE_URL` | `postgresql://postgres:postgres@localhost:5432/ai_interview` | PostgreSQL connection string |
| `MINIO_ENDPOINT` | `http://localhost:9000` | MinIO / S3-compatible object store |
| `MINIO_ACCESS_KEY` | `minio` | Object store access key |
| `MINIO_SECRET_KEY` | `minio123` | Object store secret key |
| `LLM_ENDPOINT` | `http://localhost:8080` | Base URL of the LLM inference service |
| `ASR_API_ENDPOINT` | *(empty)* | Speech-to-text service URL |
| `JWT_SECRET` | `replace-me` | Secret for signing JWTs. **Use a long random value.** |

> The example values are local development defaults. Replace all credentials and the JWT secret in any shared or production environment. If you add a new variable, add it to `.env.example` in the same pull request.

---

## API Reference

Base URL: `http://127.0.0.1:8000`

| Method | Endpoint | Description | Response |
|---|---|---|---|
| `GET` | `/` | Service liveness message | `{"message": "AI Interview Bot Backend running"}` |
| `GET` | `/v1/interview/health` | Interview module health check | `{"status": "ok"}` |

All feature endpoints are versioned under `/v1/` and grouped by tag in the Swagger UI.

---

## Development Workflow

The team follows a GitFlow-style process:

```text
main                  production-ready, protected
develop               integration branch for active development
feature/<name>        one branch per module or task
```

1. Sync: `git checkout develop && git pull origin develop`
2. Branch: `git checkout -b feature/<module>` (for example `feature/llm-module`, `feature/cv-module`, `feature/resume-parser`)
3. Stay current: `git pull --rebase origin develop`
4. Commit using the convention `feat(<module>): short message`
5. Open a pull request into `develop` and request a review. The integrator reviews and merges.
6. Do not push directly to `main` or `develop`.

---

## Testing and Code Quality

```bash
pytest                              # run the test suite
pip install pre-commit
pre-commit install                  # run Black and Ruff on every commit
pre-commit run --all-files
```

---

## Roadmap

- [x] FastAPI project skeleton with versioned routing and CORS
- [x] Environment template, linting, and pre-commit hooks
- [ ] Central settings module in `app/core` using `pydantic-settings`
- [ ] Resume upload and parsing endpoint
- [ ] LLM question generation and conversation state
- [ ] Audio upload and ASR transcription pipeline
- [ ] Computer-vision module for candidate presence and engagement cues
- [ ] Rubric-based scoring and interview report generation
- [ ] JWT authentication and PostgreSQL models
- [ ] Automated tests and CI (GitHub Actions)
- [ ] Dockerfile and `docker-compose` for the API, Postgres, and MinIO
- [ ] Restrict CORS origins for production

---

## Contributing

Contributions follow the workflow above. In short:

- Use feature branches and open pull requests into `develop`
- Write clear commit messages and keep changes focused
- Run `pytest` and the pre-commit hooks before pushing
- Update `.env.example` when adding configuration

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the short version.

### Troubleshooting

| Problem | Fix |
|---|---|
| Dependency install fails | `pip install --upgrade pip setuptools wheel` |
| `uvicorn: command not found` | Activate the virtual environment, or `pip install uvicorn` |
| Version errors on install | Recreate the venv with **Python 3.10** |

