# PitSense

> **Multimodal Motorsport Race-Engineering Intelligence & Decision Support**

PitSense turns driver race-radio audio into structured, explainable pit-wall intelligence by combining local speech recognition, audio and text emotion analysis, acoustic feature extraction, dataset-backed telemetry context, temporal session tracking, deterministic race-engineering rules, and an optional Gemini wording layer.

> [!NOTE]
> **Current Status:** PitSense is a local/hackathon decision-support prototype (`Abhinav Gupta and Team`). There is no public cloud deployment yet; it runs locally via FastAPI and React/Vite, does not connect directly to live car ECU/CAN/OBD-II hardware, and is not a certified safety-critical system.

---

## Problem, Solution & Target User

- **Target User:** Race engineers and motorsport strategy teams managing driver feedback under time pressure.
- **Problem:** During a stint, race engineers must synthesize two disconnected streams in real time — **driver radio** (subjective complaints, fatigue, urgency) and **car telemetry** (lap times, sector splits, speed traps, pit status). Radio transcripts alone lack pace context; telemetry alone misses human state.
- **Solution:** PitSense separates **perception**, **deterministic reasoning**, and **natural-language wording**. Local ML models extract speech, emotion, and acoustic signals; deterministic Python engines compute stress, driver state, temporal correlations, and structured pit-wall recommendations; an optional Gemini layer formats race-engineer Q&A with an automatic local fallback when no API key is configured.

---

## Screenshots

| React Race-Engineering Dashboard | Local Backend Control Center |
| :---: | :---: |
| ![PitSense Dashboard](docs/main%20landing%20page.png) | ![PitSense Control Center](docs/backend.png) |
| *Driver radio upload/recording, stress & emotion indicators, telemetry context, and engineer chat (`frontend/src/`)* | *Readiness diagnostics, local model status, and active session inspection (`backend/admin/index.html`)* |

---

## Verified Capabilities (Mapped to Code)

- **Driver Radio Ingestion & ASR (`backend/app.py`, `backend/ai/asr_model.py`):** Supports audio file upload, browser microphone recording (`frontend/src/hooks/useAudioRecorder.js`), and chronological dataset replay (`/simulation/samples`, `/simulation/audio/{filename}`) with local `nvidia/parakeet-tdt-0.6b-v3` transcription.
- **Multimodal Emotion & Acoustic Stress (`backend/ai/audio_emotion.py`, `emotion_model.py`, `speech_features.py`, `stress_engine.py`, `driver_state.py`):** Runs `ehcalabres/wav2vec2-lg-xlsr-en-speech-emotion-recognition` on audio, `j-hartmann/emotion-english-distilroberta-base` on transcripts, extracts acoustic features (pitch, RMS energy, ZCR, non-silence ratio), computes a bounded 0–100 stress index with signal re-normalization when inputs are missing, and classifies driver state (`Calm`, `Confident`, `Alert`, `Concerned`, `Fatigued`, `Frustrated`, `Emergency`) alongside motorsport keyword detection (`backend/ai/config/racing_keywords.py`).
- **Dataset-Backed Telemetry & Normalization (`backend/dataset_loader.py`, `backend/telemetry_contract.py`):** Matches supplied recordings against `dataset/metadata.csv` and `dataset/openf1_extended.json` for lap number, lap time, sector times, speed traps, and pit status, explicitly reporting `available: False` for unmatched recordings instead of fabricating telemetry.
- **Temporal Persistence & Correlation (`backend/database/db.py`, `temporal_engine.py`, `temporal_analysis.py`):** Persists session observations in SQLite (`backend/data/pitsense.db`), tracks stress and pace trends across laps, and computes Pearson correlation between stress and lap-time delta when sufficient paired observations exist.
- **Deterministic Decisions & Optional AI Engineer (`backend/ai/decision_engine.py`, `recommendation_engine.py`, `race_engineer.py`, `llm_summary.py`):** Produces severity, priority, decision codes, evidence, and pit-wall actions before any LLM call; `/chat` supports Gemini (`gemini-3.6-flash` default) with deterministic local fallback.
- **Dashboard & Backend Control Center (`frontend/src/`, `backend/admin/index.html`):** React 19 + Vite dashboard with session history, simulation replay, and interactive engineer Q&A, plus a FastAPI-served diagnostics panel at `/admin/`.

---

## Architecture

```mermaid
flowchart TD
    UI["React 19 + Vite Dashboard<br/>(frontend/src/)"] <-->|REST API| API["FastAPI App & Control Center<br/>(backend/app.py · backend/admin/)"]

    subgraph Perception ["Perception Pipeline (backend/ai/)"]
        ASR["Parakeet TDT 0.6B<br/>(asr_model.py)"]
        AEMO["Wav2Vec2 Audio Emotion<br/>(audio_emotion.py)"]
        ACOUSTIC["Acoustic Features<br/>(speech_features.py)"]
        TEMO["DistilRoBERTa Text Emotion<br/>(emotion_model.py)"]
    end

    subgraph Intelligence ["Deterministic Reasoning & Storage"]
        STRESS["Stress & Driver State<br/>(stress_engine.py · driver_state.py)"]
        TEL["Telemetry Contract<br/>(dataset_loader.py · telemetry_contract.py)"]
        DB[("SQLite Session Store<br/>(backend/database/db.py)")]
        TEMP["Temporal & Pace Analysis<br/>(temporal_engine.py · temporal_analysis.py)"]
        DEC["Decision & Recommendation Engines<br/>(decision_engine.py · recommendation_engine.py)"]
    end

    API --> ASR & AEMO & ACOUSTIC
    ASR --> TEMO
    ASR & AEMO & TEMO & ACOUSTIC --> STRESS
    API --> TEL
    STRESS & TEL --> DB
    DB --> TEMP
    STRESS & TEMP --> DEC
    DEC --> LLM["Optional Gemini / Local Fallback<br/>(race_engineer.py · llm_summary.py)"]
    DEC & LLM --> API
```

---

## Quick Start (Local Development)

### Prerequisites
- Python `3.10+`
- Node.js `18+` and `npm`
- FFmpeg on `PATH` (for audio normalization/decoding)
- Disk space and RAM for local Hugging Face model downloads (`backend/models/`)

### 1. Windows Automated Backend Setup
From the repository root:

```powershell
git clone https://github.com/abhinavg138/PitSense.git
cd PitSense
Set-ExecutionPolicy -Scope Process Bypass
.\setup.ps1
```

`setup.ps1` creates `.venv/`, installs CPU-compatible PyTorch and `backend/requirements.txt`, downloads the Hugging Face models via `setup_models.py`, and initializes `backend/.env` from `backend/.env.example`.

### 2. Manual Backend Setup (macOS / Linux / Custom Env)
```bash
python -m venv .venv
source .venv/bin/activate
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r backend/requirements.txt
python setup_models.py
cp backend/.env.example backend/.env
```

Optional environment variables in `backend/.env` (if omitted, Gemini synthesis falls back to local deterministic responses):
```env
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-3.6-flash
```

### 3. Run Backend & Frontend
```powershell
# Terminal 1 — Backend (http://localhost:8000, Control Center at /admin/)
cd backend
..\.venv\Scripts\python.exe -m uvicorn app:app --reload --port 8000

# Terminal 2 — Frontend (http://localhost:5173)
cd frontend
npm install
npm run dev
```

---

## Testing & Verification

PitSense includes 9 backend pytest modules (`backend/test_*.py`) and 3 frontend unit tests (`frontend/src/utils/telemetry.test.js`).

### 1. Isolated Backend Tests (No Hugging Face Model Stack Required)
Validates deterministic decision explainability, SQLite persistence, session isolation, and telemetry contract normalization:

```powershell
# Windows PowerShell
$env:PYTHONPATH = "backend"
python -m pytest backend/test_decision_explainability.py backend/test_phase9_persistence.py backend/test_session_isolation.py backend/test_telemetry_contract.py -v
```
*(21 tests covering decision outcomes, SQLite persistence across restarts, session isolation, and telemetry series formatting.)*

### 2. Full Backend Test Suite (Requires `transformers`, `librosa`, `soundfile`, `torch`)
```powershell
.\.venv\Scripts\python.exe -m pytest backend -v
```
*Note: `test_dataset_pipeline.py`, `test_phase7_8.py`, `test_phase9_simulation.py`, `test_phase10_hardening.py`, and `test_telemetry.py` import `backend/app.py`, which loads the ASR/emotion model modules.*

### 3. Frontend Build & Tests
```bash
cd frontend
npm test        # Runs node --test "src/**/*.test.js" (3 telemetry tests)
npm run build   # Builds production Vite bundle
```

---

## API Surface (`backend/app.py`)

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/admin/` | Local PitSense Control Center UI |
| `GET` | `/health`, `/status` | Component readiness (`READY`, `DEGRADED`, `UNAVAILABLE`) |
| `GET` | `/admin/api/overview` | Model availability, active sessions, and runtime diagnostics |
| `GET` | `/dataset/validate` | Verify dataset/telemetry metadata loading |
| `GET` | `/simulation/samples` | List supplied radio samples for chronological replay |
| `GET` | `/simulation/audio/{filename}` | Serve simulation or uploaded audio file |
| `POST` | `/upload` | Run full radio → emotion → stress → decision pipeline |
| `POST` | `/chat` | Session-aware race engineer Q&A (`Gemini` or deterministic fallback) |
| `POST` | `/session/reset` | Clear a single session or all stored sessions |

---

## Limitations & Roadmap

### Current Limitations
- **No live vehicle hardware integration:** Telemetry comes from `dataset/metadata.csv` and `dataset/openf1_extended.json`; OBD-II, CAN-bus, and live ECU feeds are not implemented.
- **Presentation cockpit placeholders:** Some secondary dashboard cockpit figures (such as static fuel/tyre/gap widgets) remain presentation values for demo completeness and are not live car sensor feeds.
- **Batch upload & CPU inference:** Audio analysis operates on uploaded/recorded clips rather than low-latency two-way streaming voice.
- **Probabilistic emotion signals:** Audio/text emotion scores are contextual indicators, not medical or physiological ground truth.
- **Local prototype security:** `/admin/` and permissive CORS (`allow_origins=["*"]`) are intended for local development and hackathon demos, not hardened multi-tenant production.
- **Repository cleanup pending:** `backend/routes/` holds older route modules superseded by `backend/app.py`, and `frontend` ESLint currently reports lint errors on unused imports and hook rules.

### Roadmap
- [ ] Unify `backend/routes/` into `backend/app.py` and resolve remaining `frontend` ESLint issues.
- [ ] Add streaming audio + low-latency TTS response loop for two-way engineer interaction.
- [ ] Implement hardware telemetry adapters (OBD-II / CAN-bus) conforming to `telemetry_contract.py`.
- [ ] Add authentication, restricted CORS, and upload validation hardening for hosted deployment.

---

## Team & Credits

Developed by **Abhinav Gupta and Team** (see [TEAM.md](TEAM.md)).  
Third-party models used: `nvidia/parakeet-tdt-0.6b-v3`, `ehcalabres/wav2vec2-lg-xlsr-en-speech-emotion-recognition`, `j-hartmann/emotion-english-distilroberta-base`, and optional Google Gemini synthesis.
