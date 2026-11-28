# Aoun (عون): Cancer Patient Monitoring Prototype

Graduation project connecting a Flutter app, a FastAPI/PostgreSQL backend, a Random Forest risk classifier, a local Mistral-7B RAG chatbot, and experimental OpenCV image analysis into one patient-monitoring workflow.

> Academic prototype. Not clinically validated and not for medical decisions.

<p align="center">
  <img src="in%20app/home.png" width="200" alt="Patient home">
  <img src="in%20app/ai.png" width="200" alt="RAG chatbot">
  <img src="in%20app/doctor.png" width="200" alt="Doctor view">
  <img src="in%20app/alerts.png" width="200" alt="Alerts">
</p>

## What it does

| Component | Implementation |
|---|---|
| **Mobile app** | 13 Flutter screens across patient, doctor, and admin workflows |
| **Backend** | FastAPI with PostgreSQL storage for profiles, symptoms, and alerts |
| **Risk model** | Random Forest predicting High / Medium / Low labels from 23 symptom and risk-factor features |
| **Chatbot** | Mistral-7B (Ollama) with ChromaDB retrieval over curated FAQ content and NCI/CancerCare PDFs, using all-MiniLM-L6-v2 embeddings |
| **Feedback loop** | User feedback re-weights retrieval sources |
| **Image analysis** | Experimental OpenCV cues such as colour statistics and eye geometry |
| **Notifications** | Optional Firebase integration (not verified end to end) |

## Architecture

```
Flutter app
    | HTTP
    v
FastAPI backend :8002 ---- PostgreSQL
    |
    +-- RAG: ChromaDB + local Ollama (Mistral-7B)
    +-- ML + image-analysis service :8001
    +-- Optional Firebase push
```

All core services (backend, database, model, LLM) can run locally. Inference does not run on the phone; the app talks to the configured backend.

## Model results and limits

The training notebook (`main.ipynb`) compares Random Forest, XGBoost, and logistic regression with a stratified 80/20 split. Random Forest (100 trees, max depth 15) recorded **0.92 accuracy and 0.92 macro F1**.

Treat this score as a historical project result, not a validated benchmark:

- Project notes describe a ~1,000-record public Kaggle source expanded synthetically (SMOTE) to ~744K rows. These are not independent patients.
- The expansion step and input CSV are not included, so it can't be confirmed that augmentation happened after the train/test split.
- The labels are dataset labels, not validated clinical outcomes.

A defensible re-evaluation would split original records before augmentation and test on untouched data. Likewise, the feedback loop and OpenCV cues are working mechanisms, not proven improvements in answer quality or diagnostic signals.

## Running it locally

The repo preserves the academic prototype. Model artifacts, the experiment CSV, and medical PDFs are not included, so a fresh clone needs setup first.

**Requirements:** Python 3.11+, Flutter, PostgreSQL, Ollama

```bash
git clone https://github.com/eepycloud/Aoun.git
cd Aoun
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
python -m pip install -r backend/requirements.txt
```

**1. Database**

```bash
createdb -U postgres aoun_db
psql -U postgres -d aoun_db -f database/aoun_schema.sql
psql -U postgres -d aoun_db -f database/chat_feedback_migration.sql
```

Create `backend/.env` (do not commit it):

```
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/aoun_db
ML_SERVICE_URL=http://localhost:8001
```

**2. Model artifacts:** run `main.ipynb` (written for Colab; update the Drive and CSV paths), then copy `aoun_model.pkl`, `aoun_scaler.pkl`, `aoun_imputer.pkl`, `aoun_label_encoder.pkl`, and `aoun_features.csv` into `ml_service/`. All five must come from the same run. Never load pickle files from untrusted sources.

**3. Chatbot knowledge base**

```bash
ollama serve
ollama pull mistral:7b-instruct
# place PDFs you're allowed to use in backend/knowledge_pdfs/
cd backend && python ingest_pdfs.py
```

**4. Start everything** (separate terminals)

```bash
cd ml_service && python -m uvicorn ml_main:app --port 8001
cd backend && python -m uvicorn backend_main:app --port 8002
cd aoun_app && flutter pub get && flutter run
```

Set the backend address in `aoun_app/lib/api_service.dart`. On a physical phone, `localhost` is the phone, not your computer. Leave Firebase off for local development; the backend skips push calls when `FIREBASE_SERVER_KEY` is not set.

## Repository layout

```
main.ipynb               ML experiment
backend/                 FastAPI backend, RAG, chatbot routes, PDF ingestion
ml_service/              Model + OpenCV image-analysis API
aoun_app/                Flutter application
database/                Schema and migrations
docs/                    Project documentation
images/                  Diagrams (architecture, ER, UML, use cases)
in app/                  App screenshots
```

## Status

19 of 20 manual black-box test cases passed during the project; Firebase delivery and wearable integration were deferred. Future work: reproducible data preparation, dependency pinning, authentication review, automated end-to-end tests, and clinical validation.

## License

MIT for the code. Dataset and PDF rights remain with their sources. The experiment CSV and any patient data are not distributed.
