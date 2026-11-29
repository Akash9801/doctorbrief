# DoctorBrief

**Focus on the patient. Let DoctorBrief handle the documentation.**

DoctorBrief is a voice-first clinical documentation assistant for doctors and small clinics. It supports a consultation workflow that starts with patient records and consent-gated audio recording, then produces a transcript, structured clinical information, and an editable SOAP note for clinician review.

> **Clinical-use disclaimer:** DoctorBrief is a documentation-support MVP, not a diagnostic system, autonomous prescriber, or certified medical device. Transcription and generated documentation can be incomplete or incorrect. A qualified clinician must verify and approve every note before it is relied upon or added to the clinical record.

---

## Contents

- [What it does](#what-it-does)
- [Application workflow](#application-workflow)
- [Features](#features)
- [Technology stack](#technology-stack)
- [Architecture](#architecture)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Running the application](#running-the-application)
- [API overview](#api-overview)
- [Tests](#tests)
- [Deployment](#deployment)
- [Security and privacy considerations](#security-and-privacy-considerations)
- [Current implementation notes](#current-implementation-notes)

## What it does

DoctorBrief brings several parts of clinical documentation into one workflow:

- Maintain doctor-specific patient records and consultation history.
- Record a consultation in the browser after consent is confirmed.
- Upload the recording to the backend and transcribe it using **local faster-whisper**.
- Review and edit the transcript.
- Extract structured clinical facts from the transcript using the current deterministic rule-based extractor.
- Generate a draft SOAP note from the extracted information.
- Edit, submit for review, approve, or amend clinical notes.

DoctorBrief preserves the original transcript separately from the editable transcript so that the transcription result remains available while the doctor corrects recognition errors.

## Application workflow

```text
Doctor registers / logs in
          |
          v
Create or select a patient
          |
          v
Start a consultation
          |
          v
Confirm patient consent
          |
          v
Record audio in the browser
          |
          v
Upload audio to FastAPI backend
          |
          v
Local faster-whisper transcription
          |
          v
Review and edit transcript
          |
          v
Rule-based clinical information extraction
          |
          v
Generate SOAP note draft
          |
          v
Doctor edits and reviews the note
          |
          v
Approve note or create an amendment
          |
          v
Patient's clinical history
```

### Transcript-to-SOAP pipeline

The current implementation uses a local, deterministic pipeline:

1. **Transcription** — `backend/app/ai/client.py` loads a cached faster-whisper model and transcribes uploaded audio bytes.
2. **Clinical extraction** — `backend/app/ai/client.py` calls `extract_clinical_information()`, which delegates to `backend/app/ai/rule_extractor.py` and its `extract_with_rules()` function.
3. **Structured validation** — the extracted result is validated against `ClinicalExtractionPayload` in `backend/app/schemas/extraction.py`.
4. **Missing-information calculation** — the rule extractor populates missing-information warnings and supporting evidence quotes.
5. **SOAP drafting** — `generate_soap_note_draft()` in `backend/app/ai/client.py` builds a `SoapNoteDraft` from the extracted facts using a deterministic template.
6. **Persistence** — `backend/app/services/consultation_service.py` saves the note as a `DRAFT` `ClinicalNote`.

**Important implementation distinction:** The current transcription engine is faster-whisper. Clinical extraction and SOAP drafting are deterministic Python logic; the repository includes prompt definitions, but the current execution path does not call an external LLM for these operations.

## Features

### Doctor accounts and access control

- Doctor registration and login.
- Password hashing with bcrypt.
- JWT bearer-token authentication.
- Doctor ownership checks around patient and consultation resources.

### Patient management

- Create, list, search, view, update, and delete patient records.
- Patient demographics and contact information.
- Medical history and allergy fields.
- Doctor-specific patient identifiers.
- Patient consultation and approved-note history.

### Consultation recording

- Browser audio capture using the MediaRecorder API.
- Consent confirmation before recording.
- Recording controls, elapsed-time display, playback preview, upload progress, and retry handling.
- Backend validation of audio size, file extension, and content type.
- Original transcript and doctor-edited transcript are stored separately.

### Transcription

- Local [faster-whisper](https://github.com/SYSTRAN/faster-whisper) speech recognition.
- Configurable model size, device, and compute type.
- Model instance is cached and reused by the backend process.
- Supports common audio formats including WebM, WAV, MP3, M4A, OGG, and FLAC, subject to the upload validation and decoder support.

### Clinical extraction and SOAP documentation

- Rule-based extraction of symptoms, duration, severity, medical history, medications, allergies, vitals, examination findings, assessment, plan, investigations, and follow-up where recognized in the transcript.
- Missing-information warnings and evidence quotes.
- Four SOAP sections: Subjective, Objective, Assessment, and Plan.
- Generated notes remain drafts for clinician review.

### Note review and approval

- Draft and under-review editing workflow.
- Explicit approval confirmation.
- Approved notes cannot be edited directly.
- Corrections to an approved note are handled through a new amendment version with a reason and parent-note reference.

### Dashboard

- Patient and consultation counts.
- Completed consultations this month.
- Notes awaiting approval.
- Seven-day consultation and approval activity.
- Recent consultations and workflow shortcuts.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| Styling and UI | Tailwind CSS, Radix UI primitives, Lucide icons |
| Routing and state | React Router, TanStack Query |
| Forms and validation | React Hook Form, Zod |
| Dashboard charts | Recharts |
| Backend | Python 3.12, FastAPI, Uvicorn |
| API schemas | Pydantic v2 |
| ORM and migrations | SQLAlchemy 2.0, Alembic |
| Database | PostgreSQL with psycopg; SQLite is also supported by the database configuration |
| Authentication | JWT (PyJWT), bcrypt |
| Speech recognition | faster-whisper, CTranslate2, PyAV |
| Backend tests | pytest, HTTPX |
| Frontend tests | Vitest, React Testing Library |
| Deployment | Docker, Docker Compose, Render, Vercel |

## Architecture

### Backend layers

- `app/api/routes/` — HTTP endpoints for authentication, dashboard, patients, consultations, and notes.
- `app/services/` — application logic, ownership enforcement, persistence, and workflow orchestration.
- `app/ai/` — local transcription, rule-based clinical extraction, and SOAP draft construction.
- `app/schemas/` — Pydantic request and response models.
- `app/models/` — SQLAlchemy database models.
- `app/security/` — password/token helpers and authenticated-doctor dependency.
- `app/database/` — SQLAlchemy engine, session factory, and declarative base.

### Main data entities

- **Doctor** — account and clinic profile.
- **Patient** — doctor-owned demographic and clinical-history record.
- **Consultation** — patient/doctor encounter, consent, status, and recording metadata.
- **Transcript** — original and edited transcript, language, processing state, and error information.
- **ClinicalExtraction** — structured extracted data and missing-information warnings.
- **ClinicalNote** — versioned SOAP sections, status, approval metadata, and amendment relationships.

## Repository structure

```text
doctorbrief/
├── backend/
│   ├── app/
│   │   ├── ai/
│   │   │   ├── client.py
│   │   │   ├── prompts.py
│   │   │   └── rule_extractor.py
│   │   ├── api/routes/
│   │   ├── database/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── security/
│   │   ├── services/
│   │   ├── config.py
│   │   └── main.py
│   ├── migrations/
│   ├── tests/
│   ├── .env.example
│   ├── Dockerfile
│   ├── requirements.txt
│   └── alembic.ini
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── contexts/
│   │   ├── lib/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── test/
│   │   └── types/
│   ├── public/
│   ├── .env.example
│   ├── package.json
│   ├── vercel.json
│   └── vite.config.ts
├── docker-compose.yml
├── render.yaml
└── README.md
```

## Getting started

### Prerequisites

- Python 3.12.
- Node.js and npm (use a current supported LTS release).
- Docker with Docker Compose **or** a locally available PostgreSQL instance.
- Sufficient memory and CPU for the selected faster-whisper model.

### 1. Clone the repository

```bash
git clone https://github.com/Akash9801/doctorbrief.git
cd doctorbrief
```

### Run the complete application with Docker Compose

To start the database, API, and production-built React frontend together, run this from the repository root:

```bash
docker compose up --build
```

Once the containers are ready, open:

- **DoctorBrief web app:** http://localhost:3000
- **Backend API:** http://localhost:8000
- **Swagger UI:** http://localhost:8000/docs

The frontend is served by Nginx and uses the browser-accessible API URL `http://localhost:8000` by default. The Compose setup does not require a local `.env` file; defaults are provided for local evaluation. The first backend startup may take longer because faster-whisper downloads its selected model if it is not already cached.

To stop the application:

```bash
docker compose down
```

To stop it and remove the local PostgreSQL volume as well:

```bash
docker compose down -v
```

The latter command permanently deletes the database data stored in the Compose volume.

### 2. Start PostgreSQL

The root Compose file defines PostgreSQL, backend, and persistent database storage. To start only the database while running the application processes locally:

```bash
docker compose up -d postgres
```

The default local database connection configured in the backend example is:

```text
postgresql+psycopg://doctorbrief:doctorbrief@localhost:5432/doctorbrief
```

For anything beyond local development, replace the example credentials with secure values.

### 3. Configure and run the backend

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment.

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies and create the local environment file:

```bash
pip install -r requirements.txt
```

Copy `.env.example` to `.env` (PowerShell: `Copy-Item .env.example .env`; macOS/Linux: `cp .env.example .env`) and configure the values described below.

Run database migrations and start the API:

```bash
alembic upgrade head
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The API is available at `http://localhost:8000`. Interactive API documentation is available at:

- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`
- Health check: `http://localhost:8000/health`

### 4. Configure and run the frontend

Open a second terminal:

```bash
cd frontend
npm install
```

Copy `.env.example` to `.env` and set the backend URL:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Start the Vite development server:

```bash
npm run dev
```

Open `http://localhost:5173`.

## Configuration

### Backend environment variables

The backend reads settings from environment variables and `backend/.env`.

| Variable | Purpose | Default / example |
|---|---|---|
| `DATABASE_URL` | SQLAlchemy database connection | `sqlite:///./doctorbrief_dev.db` in application config; PostgreSQL example in `.env.example` |
| `WHISPER_MODEL_SIZE` | faster-whisper model size | `base` in application config |
| `WHISPER_DEVICE` | Inference device | `cpu` |
| `WHISPER_COMPUTE_TYPE` | Model compute precision | `int8` |
| `WHISPER_TIMEOUT_SECONDS` | Transcription request timeout | `120` |
| `SECRET_KEY` | JWT signing secret | Replace the development default with a strong random secret |
| `ALGORITHM` | JWT signing algorithm | `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Token lifetime | `480` |
| `CORS_ORIGINS` | Comma-separated allowed browser origins | Local Vite origins |
| `MAX_AUDIO_SIZE_MB` | Maximum uploaded audio size | `25` |
| `ENVIRONMENT` | Runtime environment label | `development` |

Example local backend configuration:

```env
DATABASE_URL=postgresql+psycopg://doctorbrief:doctorbrief@localhost:5432/doctorbrief
WHISPER_MODEL_SIZE=base
WHISPER_DEVICE=cpu
WHISPER_COMPUTE_TYPE=int8
WHISPER_TIMEOUT_SECONDS=120
SECRET_KEY=replace-with-a-long-random-secret
ACCESS_TOKEN_EXPIRE_MINUTES=480
CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
MAX_AUDIO_SIZE_MB=25
ENVIRONMENT=development
```

Choose the faster-whisper model size based on available compute and the accuracy/latency trade-off. The model is loaded by the backend process and may need to be downloaded on first initialization. CPU inference can be resource-intensive.

The configuration still contains optional legacy `OPENAI_API_KEY` and `GROQ_API_KEY` settings, but the current transcription/extraction/SOAP execution path documented above does not require those providers.

### Frontend environment variables

| Variable | Purpose | Local value |
|---|---|---|
| `VITE_API_BASE_URL` | Base URL for the FastAPI backend | `http://localhost:8000` |

## Running the application

A typical local development setup uses two terminals plus the PostgreSQL container:

- Terminal 1: PostgreSQL via Docker Compose.
- Terminal 2: FastAPI backend from `backend/`.
- Terminal 3: Vite frontend from `frontend/`.

Alternatively, run the full stack through Docker Compose:

```bash
docker compose up --build
```

This starts PostgreSQL and the backend service. The frontend remains a separate Vite/Vercel application in the current Compose configuration.

## API overview

All application endpoints are under `/api`. Protected routes require:

```http
Authorization: Bearer <access_token>
```

### Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a doctor |
| POST | `/api/auth/login` | Log in and receive an access token |
| GET | `/api/auth/me` | Get the authenticated doctor profile |
| PATCH | `/api/auth/me` | Update the authenticated doctor profile |

### Dashboard

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/dashboard` | Retrieve clinic dashboard metrics and recent activity |

### Patients

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/patients` | List/search patients |
| POST | `/api/patients` | Create a patient |
| GET | `/api/patients/{patient_id}` | Get patient details |
| PATCH | `/api/patients/{patient_id}` | Update patient details |
| DELETE | `/api/patients/{patient_id}` | Delete a patient |
| GET | `/api/patients/{patient_id}/history` | Retrieve consultation and note history |

### Consultations and clinical processing

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/consultations` | List/filter consultations |
| POST | `/api/consultations` | Create a consultation |
| GET | `/api/consultations/{consultation_id}` | Get consultation details |
| PATCH | `/api/consultations/{consultation_id}` | Update consultation metadata |
| POST | `/api/consultations/{consultation_id}/transcribe` | Upload and transcribe audio |
| PATCH | `/api/consultations/{consultation_id}/transcript` | Save edited transcript text |
| POST | `/api/consultations/{consultation_id}/extract` | Extract structured clinical information |
| POST | `/api/consultations/{consultation_id}/generate-note` | Generate a SOAP note draft |
| GET | `/api/consultations/{consultation_id}/note` | Get the latest note |

### Clinical notes

| Method | Endpoint | Purpose |
|---|---|---|
| PATCH | `/api/notes/{note_id}` | Update a note and its review status |
| POST | `/api/notes/{note_id}/approve` | Approve a reviewed note |
| POST | `/api/notes/{note_id}/amend` | Create an amendment version |

See the generated Swagger documentation at `/docs` for request schemas, response models, and interactive endpoint testing.

## Tests

### Backend

From the `backend/` directory with the virtual environment activated:

```bash
pytest -v
```

The backend test suite includes authentication, consultation/AI pipeline, local pipeline, note approval, and patient workflows.

### Frontend

From the `frontend/` directory:

```bash
npm test
npm run build
```

- `npm test` runs the Vitest suite.
- `npm run build` runs TypeScript project builds and creates the Vite production bundle.

## Deployment

Deployment configuration is present for Render and Vercel.

### Backend — Render

The root `render.yaml` defines:

- A Python web service rooted at `backend/`.
- Dependency installation with `pip install -r requirements.txt`.
- Startup with Alembic migrations followed by Uvicorn.
- A managed PostgreSQL database.
- A `/health` health-check endpoint.
- faster-whisper environment settings.

To deploy:

1. Connect the GitHub repository to Render and use the checked-in Blueprint configuration.
2. Verify the managed database is provisioned.
3. Set `CORS_ORIGINS` to the deployed frontend origin(s).
4. Use a strong secret for `SECRET_KEY` (the Blueprint is configured to generate one).
5. Choose a model size and instance with enough RAM/CPU for local faster-whisper inference.
6. Review logs after the first deployment; first model initialization may involve model download and loading.

### Frontend — Vercel

The frontend has a `vercel.json` for client-side routing rewrites.

1. Import the repository into Vercel.
2. Set the project root directory to `frontend`.
3. Use `npm install` as the install step and `npm run build` as the build command.
4. Set the output directory to `dist`.
5. Set `VITE_API_BASE_URL` to the deployed backend URL.

## Security and privacy considerations

- Never commit `.env` files, API credentials, database passwords, or production secrets.
- Use a strong, unique `SECRET_KEY` outside local development.
- Configure CORS with only the trusted frontend origins.
- Keep patient audio and transcripts private; do not place real patient data in public test fixtures, screenshots, issues, or logs.
- Obtain and record patient consent before recording, as enforced by the consultation workflow.
- Restrict access to patient records and notes to their owning doctor account.
- Use secure database credentials and encrypted transport/storage in production environments.

DoctorBrief's current codebase should not be assumed to satisfy HIPAA, India's DPDP Act, DISHA, or other applicable healthcare/privacy requirements merely because it implements authentication, consent checks, or access controls. Conduct a formal legal, security, and compliance assessment before using it with real patient data in a clinical production environment.

## Current implementation notes

- Transcription is performed on the backend using local faster-whisper; it is not browser-based speech recognition or live streaming transcription.
- The rule-based extractor is deterministic and has limitations in handling varied natural language, speaker attribution, negation, and clinical context. Extracted facts and warnings must be checked.
- SOAP generation currently uses a deterministic template driven by structured extracted facts; it is not an external LLM-generated note.
- Generated notes require clinician review and explicit approval. An approved note is not edited in place; corrections use an amendment version.
- Model size, device, and compute type affect transcription speed and resource requirements.
- The repository contains prompt definitions and optional legacy provider settings; these should not be confused with the currently active local pipeline.

---

**DoctorBrief is a documentation assistant. The clinician remains responsible for the accuracy, completeness, and approval of the clinical record.**
