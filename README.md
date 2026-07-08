# RAG System

A PDF ingestion + retrieval-augmented generation pipeline using Qdrant, OpenAI embeddings, and Inngest for durable background jobs.

## Quickstart (commands only)

```bash
uv sync
docker start qdrant || MSYS_NO_PATHCONV=1 docker run -d --name qdrant -p 6333:6333 -p 6334:6334 -v "${PWD}/qdrant_storage:/qdrant/storage" qdrant/qdrant
uvicorn main:app --reload
#new terminal
npx inngest-cli@latest dev -u http://localhost:8000/api/inngest
#new terminal
uv run streamlit run ./streamlit_app.py
```

## Prerequisites

- Python 3.12
- [uv](https://docs.astral.sh/uv/) (Python package/project manager)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (for running Qdrant)
- Node.js / npm (for the Inngest dev server CLI, via `npx`)
- An OpenAI API key

## Setup

1. **Install dependencies**
   ```bash
   uv sync
   ```

2. **Configure environment variables**

   Create a `.env` file in the project root:
   ```
   OPENAI_API_KEY=sk-...
   ```

3. **Ensure Qdrant is running** (vector database)

   First time only, create the container:
   ```bash
   MSYS_NO_PATHCONV=1 docker run -d --name qdrant -p 6333:6333 -p 6334:6334 -v "${PWD}/qdrant_storage:/qdrant/storage" qdrant/qdrant
   ```
   > **Git Bash note:** the `MSYS_NO_PATHCONV=1` prefix is required — without it, Git Bash silently rewrites the `/qdrant/storage` container path into a Windows path, breaking the volume mount (data won't actually persist to `./qdrant_storage`). If you're running this from PowerShell instead of Git Bash, drop the `MSYS_NO_PATHCONV=1` prefix.

   Every other time (container already exists but may have stopped, e.g. after a reboot or Docker Desktop restart), just start it:
   ```bash
   docker start qdrant
   ```

   Check its status any time with:
   ```bash
   docker ps -a --filter name=qdrant
   ```
   If `STATUS` shows `Exited`, run `docker start qdrant` before continuing — otherwise the app will fail to connect with a connection-refused error.

   - Dashboard: http://localhost:6333/dashboard

## Running the app

Three processes need to run simultaneously, in separate terminals.

**Terminal 1 — FastAPI app**
```bash
uvicorn main:app --reload
```
Runs on http://localhost:8000, including the `/api/inngest` route Inngest uses to invoke functions.

**Terminal 2 — Inngest Dev Server**
```bash
npx inngest-cli@latest dev -u http://localhost:8000/api/inngest
```
Opens a dashboard at http://localhost:8288 for triggering and inspecting function runs (e.g. `RAG: Ingest PDF`).

**Terminal 3 — Streamlit frontend**
```bash
uv run streamlit run ./streamlit_app.py
```
Opens the UI at http://localhost:8501 for uploading PDFs and asking questions.

## Usage

- Trigger PDF ingestion by sending a `rag/ingest_pdf` event (via the Inngest dashboard or `inngest_client.send(...)`) with `pdf_path` (and optionally `source_id`) in the event data.
- Ingested chunks are embedded and stored in the Qdrant `docs` collection for retrieval.
