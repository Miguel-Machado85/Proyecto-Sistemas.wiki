# SIGEM Conversational Assistant — Project Wiki

**Product Goal:**
To develop an intelligent agent that enables residents of the municipality of Marinilla and municipal government staff to easily and efficiently access information available in the SIGEM regulatory system, providing an inclusive experience for all types of users, regardless of their level of technical expertise.

This Wiki documents the context, technical decisions, and team conventions. The complete backlog (epics, stories, tasks) resides in the [GitHub Project](https://github.com/users/Miguel-Machado85/projects/3/views/1)(#) — this Wiki does not duplicate it, but merely references it.

## Navigation

- [[Product Goal]]
- [[Scope]]
- [[Epics]]
- [[Sprint goals]]
- [[User Profiles]]
- [[Team Conventions]]
- [[Open Questions]]
- [[Definition of Done]]

---

# Technical Architecture

> Describes the `feature-Sprint6` branch after the multi-agent migration (PR #94) and the admin document upload feature.

## Summary

SIGEM answers questions about Marinilla's regulations: the decrees, resolutions, agreements, laws and forms in the SIGEM repository (≈72 indexed PDFs). Citizens and municipal staff can ask by text or by voice. Every answer is adapted to the user's profile (P0 to P3) and cites the document and page it comes from.

The system has three parts, each in its own Docker container:

- A static **frontend** in plain HTML, CSS and JavaScript, served by nginx.
- A **backend** in FastAPI that runs a **multi-agent system** built with LangGraph on Google Gemini models. It also holds the **Chroma** vector database (embedded, not a separate service), a local reranker and the document ingestion pipeline.
- A **PostgreSQL** database for the visible chat history and for the agent's conversation memory.

Voice recordings and synthesized answers are stored in a private **AWS S3** bucket.

![SIGEM overall architecture](images/01-architecture.svg)

*The browser loads the pages from nginx (port 8080), but API calls go straight to the backend (port 8001), and audio is played straight from S3 using a presigned URL.*

## Repository structure

```
Proyecto-Sistemas/
├── Compose.yml                 (orchestrates frontend, backend and db)
├── CLAUDE.md                   (migration log and verified technical notes)
├── docs/MIGRACION_AGENTICA.md  (multi-agent migration spec)
├── frontend/
│   ├── index.html              (citizen chat)
│   ├── admin.html              (document upload and indexing)
│   ├── assets/
│   └── Dockerfile
└── backend/
    ├── agente_sigem/           (Python package, see below)
    ├── evaluacion/             (retrieval and end-to-end evaluation scripts and results)
    ├── tests/                  (pytest suite with fake LLMs and fake Chroma)
    ├── catalogo_chroma/        (exported catalog of indexed documents)
    ├── chroma_db/              (vector index, mounted as a volume, not in Git)
    ├── documentos/             (uploaded originals, mounted as a volume, not in Git)
    ├── main.py
    ├── pyproject.toml
    ├── .env.example            (copy to .env; .env is not pushed)
    └── Dockerfile
```

## Docker

| Service | Image | Port (host → container) | Role | Persistence |
| --- | --- | --- | --- | --- |
| `frontend` | `nginx:alpine` | 8080 → 80 | Serves `index.html`, `admin.html` and `assets/` as static files. No server-side logic. | — |
| `backend` | `python:3.14-slim` + `uv` | 8001 → 8001 | FastAPI + LangGraph. Holds the graph, retrieval, the reranker, embedded Chroma, ingestion and Tesseract OCR. Starts once `db` is healthy. | `./backend/chroma_db`, `./backend/documentos`, `hf-cache` volume |
| `db` | `postgres:16-alpine` | 55432 → 5432 | `turnos` table (chat history) and `checkpoint*` tables (graph memory). | `postgres-data` volume |

- `Compose.yml` sets `DATABASE_URL` to the `db` service and `CHECKPOINTER=postgres`, so conversations survive container restarts.
- The backend image installs **CPU-only torch** (no CUDA), which keeps it around 2 GB, and runs as a non-root user.
- `RERANKER_PRECARGAR=true` loads the reranker at startup in the background, so the first question does not wait ~30 s. Its weights are cached in the `hf-cache` volume; `HF_HUB_OFFLINE=1` skips Hugging Face entirely once they are cached.
- The frontend still calls `http://localhost:8001` (not the internal name `backend`), because those requests come from the user's browser, not from a container. CORS is open in `api.py`.
- `backend/.env` holds the secrets (`GOOGLE_API_KEY`, AWS keys, `ADMIN_UPLOAD_TOKEN`, Langfuse keys) and is listed in `.gitignore`. Use `backend/.env.example` as the template.

## Frontend

- **No framework** (React, Vue and Angular intentionally excluded): plain HTML, CSS and JavaScript keep full control over the gov.co-based design and avoid an extra learning curve.
- **`index.html`** contains the gov.co header with the Marinilla Mayor's Office coat of arms, the characterization questionnaire, the chat and the question input with a microphone button.
- **Characterization (US-02):** a question flow computes a profile (P0 to P3) and saves it in `localStorage`. The chat stays hidden until the user completes or skips it.
- **Chat:** each message is a bubble in `#chat-messages`. Agent answers show the cited sources (`fuentes`); the steps the agents took (`pasos`) are logged to the browser console. The `thread_id` lives in `localStorage`, so reloading the page restores the conversation through `/historial`. Typing a document name triggers autocomplete from `/documentos/sugerencias`.
- **Voice (US-05):** the microphone records with `MediaRecorder` and sends the audio to `/chat-voz`.
- **`admin.html`:** upload, review and indexing screen for new documents. Every call sends the `X-Admin-Token` header.

## Backend

**Framework:** FastAPI, chosen over Flask for native async support. Agent turns take several seconds; they run in a thread pool (`run_in_threadpool`) while the API keeps serving other requests. On startup, the `lifespan` hook creates the history tables, opens the Postgres checkpointer, compiles the graph and preloads the reranker.

### Endpoints

| Endpoint | Purpose |
| --- | --- |
| `POST /chat` | Receives `{mensaje, thread_id, perfil}`, runs the graph and returns `{respuesta, thread_id, pasos, fuentes, candidatos, tiempo_ms}`. Saves both turns in Postgres. |
| `POST /chat-voz` | Same, from an audio file. Returns the transcript, the answer and presigned URLs for both audios. |
| `GET /historial/{thread_id}` | Full history of a thread, with freshly signed audio URLs. |
| `GET /documentos/sugerencias?q=` | Title autocomplete from the document catalog (no semantic search). |
| `GET /health`, `GET /health/llm` | Process health, and whether the Gemini API key and model are valid. |
| `/admin/lotes/*` | Upload, review, index, cancel and roll back document batches. Requires `X-Admin-Token`. |

If Gemini returns HTTP 429 (quota exhausted), `/chat` answers with a friendly "service busy" message instead of a 500, and the turn is not saved so the user can retry.

### `agente_sigem/` package

| Module | Responsibility |
| --- | --- |
| `config.py` | All settings from environment variables: models, graph limits, reranker, Chroma, ingestion, Postgres, S3, Langfuse. |
| `api.py` | FastAPI app, chat, voice and history endpoints, startup (`lifespan`). |
| `agent.py` | Builds and compiles the LangGraph graph (`construir_grafo`). |
| `estado.py` | Shared graph state (`EstadoAgente`) and structured-output schemas (`AnalisisConsulta`, `EvaluacionEvidencia`, `RespuestaRedactor`). |
| `nodos/` | One module per node: `analista`, `investigador`, `evaluador`, `redactor`, `respuesta_directa`. |
| `prompts.py` | System prompts per agent, style per profile (P0–P3) and fixed replies. |
| `tools.py` | The four tools the researcher can call. |
| `retrieval.py` | Opens Chroma and runs hybrid search (keyword + semantic). |
| `reranker.py` | Cross-encoder reranking; falls back to the original order if it cannot load. |
| `catalogo.py` | In-memory catalog of indexed documents built from Chroma metadata: resolves "Decreto 83 de 2018", file codes, listings and similar titles. |
| `llm.py` | Gemini chat model factory with retries, and quota-error detection. |
| `checkpointer.py` | `PostgresSaver` (or `MemorySaver` for local tests) for conversation memory. |
| `db.py` | `turnos` table: the visible history (text, role and S3 `audio_key`). |
| `audio.py` | Speech-to-text and text-to-speech with Gemini. |
| `storage.py` | Uploads audio to S3 and generates presigned URLs. |
| `admin.py` / `ingest.py` | Protected admin endpoints and the upload, OCR, chunking and indexing pipeline. |
| `tracing.py` | Optional Langfuse callback handler. |

### Two stores in Postgres

- **`turnos` table** (`db.py`, SQLAlchemy): what the user sees. One row per message with `thread_id`, role (`usuario`, `agente` or `alerta`), text and the S3 `audio_key`.
- **Checkpointer tables** (`checkpointer.py`, `PostgresSaver`): the graph's internal state per `thread_id`, mainly the conversation messages and the active document. This is what lets the user ask "and what else does it say?" in the next turn.

## Multi-agent system

The agent is a LangGraph `StateGraph` with four main agents and one direct-reply node:

```
START → analista → (respuesta_directa | investigador) → evaluador → (investigador | redactor) → END
```

![Multi-agent graph](images/02-multi-agent-graph.svg)

*The dashed line is the correction loop: the evaluator can send the work back to the researcher with a rewritten query, at most two researcher passes per turn.*

### 1. Analyst (`nodos/analista.py`)

Reads the current message, the last 6 messages of history (`MAX_HISTORIAL_ANALISTA`) and the active document, and decides what to do. It does not search.

- Classifies the intent with structured output: `saludo`, `fuera_de_dominio`, `ambigua`, `consulta_sigem`, `seguimiento` or `no_comprensible`.
- Rewrites the question so it stands on its own and fixes spelling ("el decrto 1 dl 2019" → "Decreto 1 de 2019").
- Extracts filters: document type, number, year, file code and topic.
- Decides whether the question refers to the active document.
- **Fail-open:** if the call fails, it continues as `consulta_sigem` with the original message, so an internal error never blocks the user.

`consulta_sigem` and `seguimiento` go to the researcher; everything else goes to `respuesta_directa`.

### `respuesta_directa` (no LLM)

Replies with fixed texts from `prompts.py` for greetings and out-of-scope questions, returns the analyst's clarification question for ambiguous ones, and flags unintelligible audio (`es_alerta`).

### 2. Researcher (`nodos/investigador.py`)

A ReAct sub-agent (`langchain.agents.create_agent`) that chooses which tools to call, and in what order, to gather evidence.

- Receives the standalone query, the filters, the active document and, on a retry, the evaluator's reason.
- Limited to 10 steps (`INVESTIGADOR_MAX_PASOS`) and starts with an empty history on every attempt.
- Collects evidence, sources and candidates without duplicates. Each tool call is recorded as a step in `pasos`.

| Tool | When it is used | What it returns |
| --- | --- | --- |
| `buscar_documento_por_referencia` | The user names a document: "Decreto 83 de 2018" or "document 18399". | Chunks from that document; `candidatos` if several documents share the number; similar titles if none exists. |
| `listar_documentos` | Inventory questions: "which decrees are there from 2019?" | Titles, dates, descriptions and the total match count. |
| `buscar_fragmentos` | Topic questions without a named document: "how much does a taxi cost?" | Up to 8 chunks from hybrid search (see below). |
| `leer_documento` | Summarize or expand a document already identified: "tell me more". | Up to 12 chunks in page order. |

All tools return JSON and never raise exceptions: an error comes back as `{"error": "..."}` so the agent can read it and adjust.

### 3. Evaluator (`nodos/evaluador.py`)

Checks whether the retrieved chunks actually answer the question (Corrective RAG pattern).

- Reviews up to 8 chunks with structured output (`suficiente`, `motivo`, `consulta_reformulada`).
- If the evidence is enough, it passes to the writer. If not, it rewrites the query and sends the turn back to the researcher, up to `MAX_INTENTOS_BUSQUEDA=2` researcher passes.
- No-LLM shortcuts: if there are only ambiguous candidates, or the attempts are exhausted, it goes straight to the writer.
- **Fail-open:** if the call fails, it passes to the writer with whatever evidence exists.

### 4. Writer (`nodos/redactor.py`)

Writes the final answer in the style of the user's profile.

- **P0** neutral, **P1** no digital experience (short sentences, step lists), **P2** general citizen, **P3** official or technical staff.
- Cites inline as `[Decreto 001 de 2019, p. 3]` and returns only the sources it actually cited.
- Three modes: answer with evidence, clarification between candidates, or no results. If it reports that the evidence had nothing relevant, no sources are shown.
- Updates the active document (`documento_activo`) so follow-up questions work.

### Shared state

`EstadoAgente` (`estado.py`) is saved per `thread_id` by the checkpointer.

| Kept across turns | Turn input | Reset every turn |
| --- | --- | --- |
| `messages` (only the question and the final answer of each turn), `documento_activo` | `perfil` (P0–P3), `origen` (`texto` or `voz`) | `analisis`, `consulta_actual`, `evidencia`, `fuentes`, `candidatos`, `intentos_busqueda`, `pasos`, `es_alerta` |

## Models used

| Function | Proposed model | Model used in testing | Provider | Setting |
| --- | --- | --- | --- | --- |
| Analyst and evaluator | `gemini-3.5-flash-lite` | `gemini-3.5-flash-lite` | Gemini API | `ANALISTA_MODEL`, `EVALUADOR_MODEL` |
| Researcher and writer | `gemini-3.5-flash` | `gemini-3.5-flash-lite` | Gemini API | `INVESTIGADOR_MODEL`, `REDACTOR_MODEL` |
| Embeddings | `gemini-embedding-2` | same | Gemini API | `EMBEDDING_MODEL` |
| Reranker | `cross-encoder/mmarco-mMiniLMv2-L12-H384-v1` | same | Hugging Face, local on CPU | `RERANKER_MODEL` |
| Speech-to-text | `gemini-3.5-transcribe` | same | Gemini API | `AUDIO_MODEL` |
| Text-to-speech | `gemini-3.1-flash-tts-preview`, voice Kore | same | Gemini API | `TTS_MODEL`, `TTS_VOICE` |
| OCR for uploads | Tesseract (`spa` + `eng`) | same | Local, installed in the image | — |

**Why flash and flash-lite.** The analyst and evaluator do classification with structured output, which flash-lite handles well, and flash-lite has its own, larger quota. We proposed `gemini-3.5-flash` for the researcher and writer because tool use and writing benefit most from a stronger model. On the free tier, however, flash allows only **20 requests per day**, and each question with a search uses 3 to 6 flash calls. The end-to-end evaluation (43 cases) needed far more than that, so it ran with **flash-lite in all four agents** (500 requests per day, 15 per minute). With that setup, intent and file accuracy were 1.00 in every category, with a 13 s median latency per turn. Switching between the two is only a change in `backend/.env`; no code changes are needed.

The previous design used a local Ollama model for chat. It was removed during the migration: all LLMs now come from Gemini with a single `GOOGLE_API_KEY`.

## Embeddings and vector database (Chroma)

![Hybrid retrieval over Chroma](images/04-retrieval.svg)

**How the index was built.** Each SIGEM PDF was split into 1000-character chunks with a 200-character overlap. Each chunk was turned into a vector with `gemini-embedding-2` and stored in Chroma, in the `langchain` collection, together with its metadata: title, file name, page, issue date and description. The same metadata feeds the in-memory catalog (`catalogo.py`) that resolves references like "Decreto 116 de 2018" without any semantic search.

**Chroma runs embedded.** The backend opens the `/app/chroma_db` folder through `langchain-chroma`; there is no Chroma server or container. On the host that folder is `backend/chroma_db`, mounted as a volume and kept out of Git.

**How a search works** (`retrieval.recuperar_sigem`, used by `buscar_fragmentos`):

1. **Keyword search:** Chroma's `where_document` `$contains` filter with the two most specific terms of the query (up to 24 chunks). It catches exact numbers and names.
2. **Semantic search:** the query is embedded with `gemini-embedding-2` and searched with `similarity_search` (k = 24). It catches topics phrased with different words.
3. **Merge** both lists without duplicates.
4. **Rerank** with the multilingual cross-encoder, which scores every (query, chunk) pair on CPU. If the reranker is off or fails to load, a keyword score plus semantic position is used instead.
5. **Diversify:** at most 2 chunks per PDF (no cap when searching inside one file), and return the top 8.

> **Rule:** the embedding model used to query must be the same one used to index. Do not change `EMBEDDING_MODEL` or `COLLECTION_NAME` without re-indexing the whole collection.

## Voice with Gemini and AWS S3

![Voice question flow](images/03-voice-flow.svg)

1. The browser records with `MediaRecorder` and sends the audio to `POST /chat-voz` with the `thread_id` and profile. Accepted formats: webm, wav, mp3, m4a, mp4 and ogg, up to 15 MB.
2. `audio.py` transcribes it with `gemini-3.5-transcribe`.
3. The graph answers exactly as with text, with `origen="voz"` so the analyst knows the text came from speech (for example, numbers written out as words).
4. `audio.py` synthesizes the answer with `gemini-3.1-flash-tts-preview` (voice Kore) and wraps the PCM output as a 24 kHz mono WAV.
5. `storage.py` uploads both audios with `boto3` to `audios/{thread_id}/{uuid}.{ext}`.
6. `db.py` saves both turns with the text and the S3 **key**, never a URL.
7. The response includes presigned URLs (SigV4) that expire after one hour (`PRESIGNED_URL_EXPIRATION`). The browser downloads the audio directly from S3.

The bucket stays **private**. Because only keys are stored, `/historial` signs fresh URLs every time an old conversation is loaded.

If the audio cannot be understood (a transcript shorter than 3 characters, or the analyst returns `no_comprensible`), only the question audio is stored, an `alerta` turn is saved and no speech is generated.

## Document upload and re-indexing

Administrators can add new documents to the agent's knowledge base without touching the code or rebuilding the index.

![Document upload and indexing](images/05-document-ingestion.svg)

**Step A, upload and review** (`POST /admin/lotes`):

1. In `admin.html`, the administrator enters the token configured in `ADMIN_UPLOAD_TOKEN` and uploads up to 20 PDF or PNG files (25 MB each).
2. The backend creates a batch, saves the files under `documentos/pendientes/{lote_id}` with a SHA-256 hash, and extracts the text page by page with PyMuPDF. Pages without text (scans) and PNG images go through Tesseract OCR.
3. It suggests a title, type, number and issue date, and rejects files that already exist in Chroma.
4. The administrator edits the metadata, removes files or cancels the batch.

**Step B, background indexing** (`POST /admin/lotes/{id}/indexar`, returns 202):

1. A FastAPI `BackgroundTasks` job processes the batch and saves its progress in the batch manifest, which `admin.html` polls.
2. It skips content already indexed (same hash) and repeated titles.
3. It splits the text with `RecursiveCharacterTextSplitter` using the same 1000/200 settings as the original index.
4. It generates embeddings with `gemini-embedding-2` in batches of 25 chunks, pausing 20 s between batches to respect the Gemini quota.
5. It upserts the whole document into Chroma in one operation, so the agent never sees a half-indexed document. If an embedding call fails, the partial chunks are deleted.
6. It clears the catalog cache, so the agent sees the new document without a restart.

`POST /admin/lotes/{id}/revertir-indexacion` removes everything a batch added (by `documento_id`) and sets the batch back to pending. Originals stay in `backend/documentos` for auditing or re-indexing.

## Technologies

| Layer | Technologies |
| --- | --- |
| Frontend | HTML, CSS and JavaScript (no framework), gov.co style, `fetch`, `MediaRecorder`, `localStorage`, nginx |
| API | FastAPI, uvicorn, Pydantic, python-multipart; Python 3.14 in Docker, managed with uv |
| Agents | LangGraph (`StateGraph`, `PostgresSaver`), LangChain (`create_agent`, tools), langchain-google-genai |
| Models | Google Gemini (chat, embeddings, STT, TTS) via `google-genai` |
| Retrieval | Chroma via langchain-chroma, sentence-transformers with CPU-only torch, rapidfuzz for similar titles |
| Data | PostgreSQL 16, SQLAlchemy, psycopg 3 with a connection pool |
| Files and audio | boto3 (AWS S3), PyMuPDF, Pillow, pytesseract (Tesseract OCR) |
| Observability | Langfuse (optional): every node and Gemini call is traced, grouped by `thread_id` and tagged by profile |
| Infrastructure | Docker, Docker Compose |
| Quality | pytest (160+ tests with fake LLMs and fake Chroma), evaluation scripts in `backend/evaluacion/` |

## Known pending items

- On the free Gemini tier, `gemini-3.5-flash` allows about 4 to 6 questions with search per day. Real use needs billing enabled, or running the researcher and writer on flash-lite.
- Latency is high: a median of 13 s per turn and up to ~60 s for questions that need several tool calls.
- Chroma is embedded for now. Moving it to its own container would require switching `retrieval.py` to a Chroma HTTP client.
