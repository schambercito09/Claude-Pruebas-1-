# CLAUDE.md

## Project Overview

RAG (Retrieval-Augmented Generation) chatbot for querying course materials. Full-stack app using FastAPI + ChromaDB + Anthropic Claude.

## Tech Stack

- **Backend**: Python 3.13+, FastAPI, ChromaDB, Anthropic SDK, sentence-transformers
- **Frontend**: Vanilla HTML/CSS/JS (served as static files by FastAPI)
- **Package manager**: `uv` (not pip, not poetry)
- **Model**: `claude-sonnet-4-20250514`
- **Embeddings**: `all-MiniLM-L6-v2`

## Project Structure

```
.
├── backend/
│   ├── app.py              # FastAPI app, routes, startup
│   ├── config.py           # Config dataclass, env vars
│   ├── rag_system.py       # Main RAG orchestrator
│   ├── vector_store.py     # ChromaDB wrapper
│   ├── document_processor.py # Chunking, text extraction
│   ├── ai_generator.py     # Anthropic API calls
│   ├── search_tools.py     # Semantic search logic
│   ├── session_manager.py  # Conversation session handling
│   └── models.py           # Pydantic/shared models
├── frontend/
│   ├── index.html
│   ├── script.js
│   └── style.css
├── docs/                   # Course materials (PDFs, text files)
├── main.py
├── pyproject.toml
├── run.sh
└── .env                    # ANTHROPIC_API_KEY (not committed)
```

## Running the App

> **IMPORTANT**: Always use `uv run` to execute commands. Never use `pip` or `python` directly.

```bash
# Quick start (from project root)
./run.sh

# Manual
cd backend
uv run uvicorn app:app --reload --port 8000
```

- Web UI: http://localhost:8000
- API docs: http://localhost:8000/docs

## Environment Variables

```
ANTHROPIC_API_KEY=your_key_here
```

Create a `.env` file in the project root. Never commit this file.

## Key Configuration (backend/config.py)

| Setting | Value | Description |
|---|---|---|
| `CHUNK_SIZE` | 800 | Characters per text chunk |
| `CHUNK_OVERLAP` | 100 | Overlap between chunks |
| `MAX_RESULTS` | 5 | Search results returned |
| `MAX_HISTORY` | 2 | Conversation turns remembered |
| `CHROMA_PATH` | `./chroma_db` | Vector DB storage path |

## API Endpoints

- `POST /api/query` — Submit a question, returns answer + sources + session_id
- `GET /api/courses` — Returns total course count and titles

## Development Notes

- On Windows, use Git Bash to run shell commands
- ChromaDB is stored locally at `backend/chroma_db/` — delete this folder to reset the vector store
- Documents in `docs/` are loaded automatically on startup
- The frontend is served directly by FastAPI (no separate dev server needed)
