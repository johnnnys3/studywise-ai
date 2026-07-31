# StudyWise AI

![Next.js](https://img.shields.io/badge/Next.js-black?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![RAG](https://img.shields.io/badge/AI-RAG-8A2BE2)
![License](https://img.shields.io/badge/license-unspecified-lightgrey)

StudyWise AI is an AI-powered study assistant that turns uploaded learning materials into citation-backed answers, quizzes, flashcards, and weak-topic recommendations using Retrieval-Augmented Generation (RAG). It targets university students, self-learners, bootcamp students, and researchers who need to study their own documents with grounded, source-referenced answers.

## Features

- Secure user registration and login
- PDF and TXT document upload with block-ordered text extraction and semantic chunking
- Hybrid retrieval (keyword, vector, proposition search, fusion, reranking, dedupe) with citation-backed Q&A
- Quiz generation with difficulty levels, strict JSON validation, and automatic fallback across AI providers (Gemini → Groq → local templates)
- Weak-topic tracking with source pages, chunk IDs, and cognitive skill metadata
- Basic analytics, RAG traces, and AI evaluation metrics

## Tech Stack

Frontend: Next.js, TypeScript, Tailwind CSS, React Hook Form, Zod

Backend: FastAPI, Python, SQLAlchemy, Pydantic, Alembic, PyMuPDF, ChromaDB

AI Providers: Gemini (default), OpenAI (optional), Groq (automatic fallback)

Database: PostgreSQL

Auth: JWT with bcrypt/Argon2 password hashing

## Installation

Backend:

```bash
cd backend
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
copy .env.example .env
```

Frontend:

```bash
cd frontend
npm install
copy .env.example .env.local
```

Required environment variables (`backend/.env`):

```text
JWT_SECRET=change-this-to-a-long-random-secret
AI_PROVIDER=gemini
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-flash-latest
CHROMA_ENABLED=true
CHROMA_DIR=./data/chroma
UPLOAD_DIR=./uploads
MAX_UPLOAD_SIZE_MB=10
FRONTEND_URL=http://localhost:3000
```

If no Gemini key is set, the app falls back to OpenAI (`AI_PROVIDER=openai`) or Groq, and finally to local retrieval/template generation if no AI key is configured. Never commit real secrets or API keys.

## Usage

```bash
cd backend
.venv\Scripts\uvicorn app.main:app --reload
```

```bash
cd frontend
npm run dev
```

- Backend: `http://localhost:8000`
- Frontend: `http://localhost:3000`

This MVP uses local JSON persistence and ChromaDB for local vector indexing; PostgreSQL and cloud LLM generation are the target production setup.

## Project Structure

```text
frontend/
backend/
docs/
scripts/
docker-compose.yml
```

## Contributing

Contributions are welcome. Fork the repository, create a feature branch, and open a pull request describing your changes.

## License

No license specified.
