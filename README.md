# AI-Powered Tutoring System

A working generative AI tutoring platform: RAG-grounded explanations, adaptive
practice questions, per-student mastery tracking, and a teacher dashboard.
Built with FastAPI + Streamlit + Scikit-learn, matching the same stack used
across this portfolio's other projects.

## 1. Problem Definition
Students in large classes get little individualised help; teachers can't give
1:1 attention to 40+ students. This system gives students an on-demand tutor
that explains concepts (not just answers) and gives teachers a live view of
where the class is struggling.

## 2. Target Users
- **Students** (grades 8-12): chat-based tutor + adaptive practice.
- **Teachers**: class-wide mastery dashboard, flagged-request visibility.
- **Parents** (future extension): weekly summary reports.

## 3. System Architecture
```
Student (Streamlit chat) ─┐
                           ├──> FastAPI /tutor/ask ──> guardrail check
Teacher (Streamlit dash) ──┘                       ──> RAG retriever (TF-IDF over curriculum)
                                                    ──> LLM (Anthropic API, or mock mode)
                                                    ──> mastery model (SQLite via SQLAlchemy)
                                                    ──> Interaction log (for teacher analytics)
```
- `backend/app/rag.py` -- retrieval layer (metadata-filtered TF-IDF + cosine similarity)
- `backend/app/llm.py` -- LLM call wrapper, with a deterministic mock fallback
  when no API key is set, so the whole system is runnable/demoable without credentials
- `backend/app/guardrails.py` -- fast heuristic check for "give me the final
  answer" style requests
- `backend/app/mastery.py` -- per-topic mastery score, nudged up/down per
  practice attempt
- `backend/app/routers/` -- `/tutor/ask`, `/practice/generate`, `/practice/grade`,
  `/students`, `/class/summary`, `/class/flagged-interactions`
- `frontend/streamlit_app.py` -- student chat UI + teacher dashboard, same app,
  switched by sidebar mode

## 4. AI Model Selection
- **Tutoring/explanation + practice-question generation:** Anthropic Claude
  (model set via `LLM_MODEL`, default `claude-sonnet-5`) -- good cost/quality
  balance for conversational tutoring at scale.
- **Retrieval:** TF-IDF (scikit-learn) rather than a heavier embedding model,
  since the curriculum corpus is small and categorical (subject/topic/grade)
  -- swap for a proper embedding model + vector DB as the corpus grows.
- **Guardrail:** deterministic keyword heuristic, not a model call, so it's
  free and runs on every request without added latency.

## 5. Data Sources and Knowledge Retrieval
- `backend/curriculum/*.md` -- sample curriculum documents (frontmatter:
  subject/topic/grade) standing in for a full licensed curriculum corpus.
- Retrieval is subject-filtered first, then ranked by TF-IDF cosine similarity
  -- keeps answers grounded in the right subject rather than open-domain.
- Every retrieved source is returned in the API response and shown in the UI,
  so answers are inspectable, not a black box.

## 6. Deployment Infrastructure
- `docker-compose.yml` runs backend (FastAPI, port 8000) and frontend
  (Streamlit, port 8501) as separate containers.
- SQLite by default (swap `DATABASE_URL` for Postgres in production).
- CORS is wide open for local dev -- restrict `allow_origins` before deploying.

## 7. Ethical and Security Considerations
- **Academic integrity:** guardrail intercepts direct-answer requests and
  redirects to guided explanation; every flagged request is logged and
  visible to teachers.
- **Grounded answers:** the LLM is only given retrieved curriculum context
  and instructed to say so honestly if nothing relevant was found, reducing
  hallucination risk.
- **Auditability:** every interaction (question, answer, sources, flag
  status) is logged for teacher review.
- **Data minimisation:** no PII beyond name/grade is collected in this MVP;
  a production deployment would add POPIA-compliant consent, retention
  limits, and encryption at rest.
- **No training on student data:** nothing here fine-tunes a shared model on
  student interactions.

---

## Running it

### Option A: Docker (recommended)
```bash
cp .env.example backend/.env   # optional: add your ANTHROPIC_API_KEY
docker compose up --build
```
- Backend: http://localhost:8000/docs (OpenAPI docs)
- Frontend: http://localhost:8501

### Option B: Local, no Docker
```bash
# backend
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload

# frontend, in a second terminal
cd frontend
pip install -r requirements.txt
streamlit run streamlit_app.py
```

### Running without an API key
The system works fully without `ANTHROPIC_API_KEY` set -- retrieval,
guardrails, mastery tracking, and the dashboards are all real; only the
tutor's explanation text and generated practice questions fall back to a
templated mock response (clearly labelled `[mock mode]`). Set the key to get
real generated tutoring.

### Tests
```bash
cd backend
pytest tests/ -v
```
Covers retrieval relevance/filtering and the full API flow (create student ->
ask -> guardrail trigger -> grade practice -> mastery update -> class
summary). All 4 tests pass in mock mode with no external dependencies.
