# AI Tutor (reference implementation)

This is a reference implementation of an AI-powered tutoring system (FastAPI backend + React frontend).

Quick start (local demo):
1. Copy `.env.example` to `.env` and set OPENAI_API_KEY and JWT_SECRET.
2. docker-compose up --build
3. Open http://localhost:3000

Files:
- backend/: FastAPI app
- frontend/: React+Vite app
- ingest/: scripts to ingest markdown curriculum into vector index
- docker-compose.yml: local orchestration

Notes:
- Demo uses SQLite + FAISS + sentence-transformers embeddings.
- For production: use Postgres, managed vector DB (Pinecone, Weaviate), and a managed model provider.