# SIGEM Conversational Assistant — Project Wiki

**Product Goal:**
Allow anyone, no matter their reading capabilities or expertise to ask for information or relevant documents from Marinilla's SIGEM system, adapting the answer according to the user's profile, understanding the question and sourcing the answer directly from the repository.

This Wiki documents the context, technical decisions, and team conventions. The complete backlog (epics, stories, tasks) resides in the [GitHub Project](https://github.com/users/Miguel-Machado85/projects/3/views/1) — this Wiki does not duplicate it, but merely references it.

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

> Describes the `feature-Sprint7` branch: the multi-agent system (PR #94), the admin document upload (PR #95) and document delivery with Google Drive and Chroma as a separate service (PR #96).

## Introductory poster

![Poster](images/poster.jpeg)

## Summary

SIGEM answers questions about Marinilla's regulations: the decrees, resolutions, agreements, laws and forms in the SIGEM repository (71 indexed PDFs). Citizens and municipal staff can ask by text or by voice. Every answer is adapted to the user's profile (P0 to P3) and cites the document and page it comes from. When the user asks for a document itself ("send me Decree 83 of 2018", "I need the PDF"), the agent also delivers the original file as a download button.

The system runs as four Docker containers:

- A static **frontend** in plain HTML, CSS and JavaScript, served by nginx.
- A **backend** in FastAPI that runs a **multi-agent system** built with LangGraph on Google Gemini models. It also holds a local reranker and the document ingestion pipeline.
- A **Chroma** server, the vector database with the document fragments and their embeddings. The backend reaches it over the network.
- A **PostgreSQL** database for the visible chat history, the agent's conversation memory and the links between each document and its original file.

Two external stores complete the picture: a private **AWS S3** bucket keeps the voice recordings and synthesized answers, and a **Google Drive** folder keeps the original PDFs that users can download.

![SIGEM overall architecture](images/01-architecture.svg)

*The browser loads the pages from nginx (port 8080), but API calls and PDF downloads go straight to the backend (port 8001), and audio is played straight from S3 using a presigned URL.*

## Repository structure

```
Proyecto-Sistemas/
├── Compose.yml                 (orchestrates frontend, backend, chroma and db)
├── CLAUDE.md                   (work log and verified technical notes)
├── docs/
│   ├── MIGRACION_AGENTICA.md   (multi-agent migration spec)
│   └── ARCHIVOS_AGENTE.md      (document delivery, Drive and Chroma-as-a-service spec)
├── frontend/
│   ├── index.html              (citizen chat)
│   ├── admin.html              (document upload and indexing)
│   ├── assets/
│   └── Dockerfile
└── backend/
    ├── agente_sigem/           (Python package, see below)
    ├── scripts/                (migrar_chroma.py, autorizar_drive.py, sincronizar_drive.py)
    ├── evaluacion/             (retrieval and end-to-end evaluation scripts and results)
    ├── tests/                  (pytest suite with fake LLMs, fake Chroma and fake Drive)
    ├── catalogo_chroma/        (exported catalog of indexed documents)
    ├── documentos/             (uploaded originals, mounted as a volume, not in Git)
    ├── secrets/                (Drive OAuth client and token, mounted read-only, not in Git)
    ├── chroma_db/              (old embedded index, only the source of the migration, not in Git)
    ├── main.py
    ├── pyproject.toml
    ├── .env.example            (copy to .env; .env is not pushed)
    └── Dockerfile
```

## Docker

| Service | Image | Port (host → container) | Role | Persistence |
| --- | --- | --- | --- | --- |
| `frontend` | `nginx:alpine` | 8080 → 80 | Serves `index.html`, `admin.html` and `assets/` as static files. No server-side logic. | — |
| `backend` | `python:3.14-slim` + `uv` | 8001 → 8001 | FastAPI + LangGraph. Holds the graph, retrieval, the reranker, ingestion, Tesseract OCR and the file repository client. Starts once `db` and `chroma` are healthy. | `./backend/documentos`, `./backend/secrets` (read-only), `hf-cache` volume |
| `chroma` | `chromadb/chroma:1.5.9` | 127.0.0.1:8000 → 8000 (debugging and migration only) | Vector database server, collection `langchain`. | `chroma-data` volume |
| `db` | `postgres:16-alpine` | 55432 → 5432 | `turnos` (chat history), `checkpoint*` (graph memory) and `archivos_documento` (links to the originals). | `postgres-data` volume |

- `Compose.yml` sets `DATABASE_URL` to the `db` service, `CHECKPOINTER=postgres`, and `CHROMA_MODO=http` with `CHROMA_HOST=chroma`, so conversations survive restarts and the backend talks to the Chroma server.
- The Chroma server version must match the `chromadb` package of the backend (both pinned to `1.5.9`); if one is upgraded, the other must be too. Its healthcheck uses bash `/dev/tcp`, because the image has neither `curl` nor Python.
- The backend image installs **CPU-only torch** (no CUDA), which keeps it around 2 GB, and runs as a non-root user.
- `RERANKER_PRECARGAR=true` loads the reranker at startup in the background, so the first question does not wait ~30 s. Its weights are cached in the `hf-cache` volume; `HF_HUB_OFFLINE=1` skips Hugging Face entirely once they are cached.
- The frontend still calls `http://localhost:8001` (not the internal name `backend`), because those requests come from the user's browser, not from a container. CORS is open in `api.py`.
- `backend/.env` holds the secrets (`GOOGLE_API_KEY`, AWS keys, `ADMIN_UPLOAD_TOKEN`, Langfuse keys, Drive folder) and is listed in `.gitignore`. The Drive OAuth files live in `backend/secrets/`, ignored by Git and Docker. Use `backend/.env.example` as the template.

```bash
cp backend/.env.example backend/.env
docker compose -f Compose.yml up -d --build
```

## Frontend

- **No framework** (React, Vue and Angular intentionally excluded): plain HTML, CSS and JavaScript keep full control over the gov.co-based design and avoid an extra learning curve.
- **`index.html`** contains the gov.co header with the Marinilla Mayor's Office coat of arms, the characterization questionnaire, the chat and the question input with a microphone button.
- **Characterization (US-02):** a question flow computes a profile (P0 to P3) and saves it in `localStorage`. The chat stays hidden until the user completes or skips it.
- **Chat:** each message is a bubble in `#chat-messages`. Agent answers show the cited sources (`fuentes`); the steps the agents took (`pasos`) are logged to the browser console. The `thread_id` lives in `localStorage`, so reloading the page restores the conversation through `/historial`. Typing a document name triggers autocomplete from `/documentos/sugerencias`.
- **Download button:** when the API returns `archivos`, the answer bubble shows one "Download <title> (PDF)" button per file, for both text and voice answers. The click fetches the file and saves it, so a 404 or 503 becomes a friendly chat message instead of an error page. The button has an explicit label, an `aria-label`, a touch target of at least 44 px and a visible focus ring (profile P1).
- **Voice (US-05):** the microphone records with `MediaRecorder` and sends the audio to `/chat-voz`.
- **`admin.html`:** upload, review and indexing screen for new documents. Every call sends the `X-Admin-Token` header.

## Backend

**Framework:** FastAPI, chosen over Flask for native async support. Agent turns take several seconds; they run in a thread pool (`run_in_threadpool`) while the API keeps serving other requests. On startup, the `lifespan` hook creates the database tables, opens the Postgres checkpointer, compiles the graph and preloads the reranker.

### Endpoints

| Endpoint | Purpose |
| --- | --- |
| `POST /chat` | Receives `{mensaje, thread_id, perfil}`, runs the graph and returns `{respuesta, thread_id, pasos, fuentes, candidatos, archivos, tiempo_ms}`. Saves both turns in Postgres. |
| `POST /chat-voz` | Same, from an audio file. Returns the transcript, the answer, `archivos` and presigned URLs for both audios. |
| `GET /documentos/{archivo}/descargar` | Returns the original PDF of an indexed document (see [Document delivery](#document-delivery-with-google-drive)). |
| `GET /historial/{thread_id}` | Full history of a thread, with freshly signed audio URLs. |
| `GET /documentos/sugerencias?q=` | Title autocomplete from the document catalog (no semantic search). |
| `GET /health`, `GET /health/llm` | Process health and, with Chroma as a server, whether Chroma responds (`503` if it does not); and whether the Gemini API key and model are valid. |
| `/admin/lotes/*` | Upload, review, index, cancel and roll back document batches. Requires `X-Admin-Token`. |

If Gemini returns HTTP 429 (quota exhausted), `/chat` answers with a friendly "service busy" message instead of a 500, and the turn is not saved so the user can retry.

### `agente_sigem/` package

| Module | Responsibility |
| --- | --- |
| `config.py` | All settings from environment variables: models, graph limits, reranker, Chroma, ingestion, Postgres, S3, Drive, Langfuse. |
| `api.py` | FastAPI app, chat, voice, history and download endpoints, startup (`lifespan`). |
| `agent.py` | Builds and compiles the LangGraph graph (`construir_grafo`). |
| `estado.py` | Shared graph state (`EstadoAgente`) and structured-output schemas (`AnalisisConsulta`, `EvaluacionEvidencia`, `RespuestaRedactor`). |
| `nodos/` | One module per node: `analista`, `investigador`, `evaluador`, `redactor`, `respuesta_directa`. |
| `prompts.py` | System prompts per agent, style per profile (P0–P3), writer modes and fixed replies. |
| `tools.py` | The researcher's tools: four search tools plus `preparar_descarga`. |
| `retrieval.py` | Chroma client (`CHROMA_MODO=local\|http`), hybrid search (keyword + semantic) and the document catalog. |
| `reranker.py` | Cross-encoder reranking; falls back to the original order if it cannot load. |
| `catalogo.py` | Catalog of indexed documents built from Chroma metadata: resolves "Decreto 83 de 2018", file codes, listings and similar titles. |
| `repositorio_archivos.py` | Where the original files live: `RepositorioDrive` (Google Drive API) or `RepositorioLocal` (a folder, for tests and development). Upload, download, trash and list. |
| `llm.py` | Gemini chat model factory with retries, and quota-error detection. |
| `checkpointer.py` | `PostgresSaver` (or `MemorySaver` for local tests) for conversation memory. |
| `db.py` | `turnos` table (visible history with the S3 `audio_key`) and `archivos_documento` table (links to the originals). |
| `audio.py` | Speech-to-text and text-to-speech with Gemini. |
| `storage.py` | Uploads audio to S3 and generates presigned URLs. |
| `admin.py` / `ingest.py` | Protected admin endpoints and the upload, OCR, chunking, indexing and original-upload pipeline. |
| `tracing.py` | Optional Langfuse callback handler. |

### Three stores in Postgres

- **`turnos` table** (`db.py`, SQLAlchemy): what the user sees. One row per message with `thread_id`, role (`usuario`, `agente` or `alerta`), text and the S3 `audio_key`.
- **Checkpointer tables** (`checkpointer.py`, `PostgresSaver`): the graph's internal state per `thread_id`, mainly the conversation messages and the active document. This is what lets the user ask "and what else does it say?" in the next turn.
- **`archivos_documento` table** (`db.py`): one row per document that has an original file. The key is the same `nombre_archivo` used in the Chroma metadata, and the row stores the provider (`drive` or `local`), the file id in that provider (`id_externo`), title, MIME type, size and SHA-256. Keeping it in Postgres means the Chroma collection is never modified to add download links.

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
- Decides whether the user asks for the **file** (`solicita_archivo`) and, if so, whether they also want the **content** explained (`incluye_contenido`). A file request is not a new intent: it stays `consulta_sigem` or `seguimiento`, because the document still has to be identified.
- **Fail-open:** if the call fails, it continues as `consulta_sigem` with the original message, so an internal error never blocks the user.

| Message | `solicita_archivo` | `incluye_contenido` | Result |
| --- | --- | --- | --- |
| "What does Decree 001 of 2019 say?" | false | — | Explanation with citations. |
| "Download Decree 001 of 2019" / "send me the PDF" / "where can I see the full Law 387?" | true | false | Only the button, with one or two sentences. |
| "Give me / I need / I want / pass me Decree 083 of 2018" | true | true | Explanation with citations **and** the button. |
| "Pass me the taxi decree and tell me the minimum fare" | true | true | Same. |
| With an active document: "send it to me" | true | true or false | Delivers the active document. |
| "Send me the file" with no reference and no active document | — | — | Clarification question. |

`consulta_sigem` and `seguimiento` go to the researcher; everything else goes to `respuesta_directa`.

### `respuesta_directa` (no LLM)

Replies with fixed texts from `prompts.py` for greetings and out-of-scope questions, returns the analyst's clarification question for ambiguous ones, and flags unintelligible audio (`es_alerta`).

### 2. Researcher (`nodos/investigador.py`)

A ReAct sub-agent (`langchain.agents.create_agent`) that chooses which tools to call, and in what order, to gather evidence.

- Receives the standalone query, the filters, the active document and, on a retry, the evaluator's reason.
- Limited to 10 steps (`INVESTIGADOR_MAX_PASOS`) and starts with an empty history on every attempt.
- Collects evidence, sources, candidates and files (at most 3) without duplicates. Each tool call is recorded as a step in `pasos`.

| Tool | When it is used | What it returns |
| --- | --- | --- |
| `buscar_documento_por_referencia` | The user names a document: "Decreto 83 de 2018" or "document 18399". | Chunks from that document; `candidatos` if several documents share the number; similar titles if none exists. |
| `listar_documentos` | Inventory questions: "which decrees are there from 2019?" | Titles, dates, descriptions and the total match count. |
| `buscar_fragmentos` | Topic questions without a named document: "how much does a taxi cost?" | Up to 8 chunks from hybrid search (see below). |
| `leer_documento` | Summarize or expand a document already identified: "tell me more". | Up to 12 chunks in page order. |
| `preparar_descarga` | Only when the analyst set `solicita_archivo`: after identifying the document. | `archivos` (`titulo`, `archivo`, relative `url_descarga`) or "not available for download". |

All tools return JSON and never raise exceptions: an error comes back as `{"error": "..."}` so the agent can read it and adjust.

**Two layers of control for file delivery.** The analyst decides, and the code guarantees the decision is respected: `preparar_descarga` is only added to the researcher's tool list when `solicita_archivo` is true (in every other turn the model does not even see it), the API returns `archivos: []` if the analyst did not mark the request, and the download URL is built by the backend, never by the model.

### 3. Evaluator (`nodos/evaluador.py`)

Checks whether the retrieved chunks actually answer the question (Corrective RAG pattern).

- Reviews up to 8 chunks with structured output (`suficiente`, `motivo`, `consulta_reformulada`).
- If the evidence is enough, it passes to the writer. If not, it rewrites the query and sends the turn back to the researcher, up to `MAX_INTENTOS_BUSQUEDA=2` researcher passes.
- No-LLM shortcuts, in this order: only ambiguous candidates → writer (clarification; no file is delivered when several documents are possible); a file to deliver and no evidence → writer; attempts exhausted → writer.
- **Fail-open:** if the call fails, it passes to the writer with whatever evidence exists.

### 4. Writer (`nodos/redactor.py`)

Writes the final answer in the style of the user's profile.

- **P0** neutral, **P1** no digital experience (short sentences, step lists), **P2** general citizen, **P3** official or technical staff.
- Cites inline as `[Decreto 001 de 2019, p. 3]` and returns only the sources it actually cited.
- Five modes: `respuesta` (answer with evidence), `aclaracion` (choose between candidates), `entrega` (file only, a short message), `descarga_no_disponible` (the document exists but has no original yet) and `sin_resultados`. If it reports that the evidence had nothing relevant, no sources are shown.
- Never writes URLs, and only mentions the download button when the turn really carries a file: that sentence is added to its prompt by the code, not left to the model.
- Updates the active document (`documento_activo`), including a delivered file, so follow-up questions work.

### Shared state

`EstadoAgente` (`estado.py`) is saved per `thread_id` by the checkpointer.

| Kept across turns | Turn input | Reset every turn |
| --- | --- | --- |
| `messages` (only the question and the final answer of each turn), `documento_activo` | `perfil` (P0–P3), `origen` (`texto` or `voz`) | `analisis`, `consulta_actual`, `evidencia`, `fuentes`, `candidatos`, `archivos`, `archivos_no_disponibles`, `intentos_busqueda`, `pasos`, `es_alerta` |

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

**Why flash and flash-lite.** The analyst and evaluator do classification with structured output, which flash-lite handles well, and flash-lite has its own, larger quota. We proposed `gemini-3.5-flash` for the researcher and writer because tool use and writing benefit most from a stronger model. On the free tier, however, flash allows only **20 requests per day**, and each question with a search uses 3 to 6 flash calls. The end-to-end evaluations needed far more than that, so they ran with **flash-lite in all four agents** (500 requests per day, 15 per minute). Switching between the two is only a change in `backend/.env`; no code changes are needed.

**Evaluation results** (54 cases in 14 categories, flash-lite in the four agents): intent, file, candidate, alert, `solicita_archivo`, `incluye_contenido` and delivery accuracy were 1.00, with 0 errors. Retrieval against the Chroma server (33 original cases, with reranker) gave hit@8 0.79 and MRR 0.67; the cases that differ from the earlier baseline are references that the analyst and the tools now resolve before searching. Details and the cases still pending re-evaluation are in `docs/ARCHIVOS_AGENTE.md` and `backend/evaluacion/`.

The previous design used a local Ollama model for chat. It was removed during the migration: all LLMs now come from Gemini with a single `GOOGLE_API_KEY`.

## Embeddings and vector database (Chroma)

![Hybrid retrieval over Chroma](images/04-retrieval.svg)

**How the index was built.** Each SIGEM PDF was split into 1000-character chunks with a 200-character overlap. Each chunk was turned into a vector with `gemini-embedding-2` and stored in Chroma, in the `langchain` collection, together with its metadata: title, file name, page, issue date and description. The same metadata feeds the catalog (`catalogo.py`) that resolves references like "Decreto 116 de 2018" without any semantic search.

**Chroma runs as its own service.** The backend connects to the `chroma` container over the network with `chromadb.HttpClient`; it no longer opens a folder inside its own process. This makes retrieval scalable: Chroma can get its own resources, several backend replicas can share the same index, ingestion and queries no longer compete for a SQLite file inside the API process, and moving Chroma to another machine is only a change of `CHROMA_HOST`.

| Variable | Value | Description |
| --- | --- | --- |
| `CHROMA_MODO` | `local` (default) or `http` | `local`: the `CHROMA_PERSIST_DIR` folder (tests, development and migration source). `http`: the server. **Compose uses `http`.** |
| `CHROMA_HOST`, `CHROMA_PORT`, `CHROMA_SSL` | `chroma`, `8000`, `false` in Compose | Server address. |
| `COLLECTION_NAME`, `EMBEDDING_MODEL` | `langchain`, `models/gemini-embedding-2` | **Do not change**: the index was built with them. |

**Migration without regenerating embeddings** (`backend/scripts/migrar_chroma.py`): it reads `chroma_db` in pages of 500 (from a temporary copy, the original is never touched), creates the target collection with the same distance setting (l2), writes with `upsert` (idempotent, it can be re-run if interrupted) and checks the count, the ids and the top 8 of 10 random chunks using their own stored embedding as the query, so it spends no Gemini quota.

```bash
docker compose -f Compose.yml up -d chroma
cd backend && CHROMA_MODO=http uv run python scripts/migrar_chroma.py
```

**Catalog with several replicas.** The catalog used by `buscar_documento_por_referencia`, `listar_documentos` and `preparar_descarga` stores the `collection.count()` it was built with and rebuilds itself when the count changes, so a document indexed by another process appears without a restart.

**How a search works** (`retrieval.recuperar_sigem`, used by `buscar_fragmentos`):

1. **Keyword search:** Chroma's `where_document` `$contains` filter with the two most specific terms of the query (up to 24 chunks). It catches exact numbers and names.
2. **Semantic search:** the query is embedded with `gemini-embedding-2` and searched with `similarity_search` (k = 24). It catches topics phrased with different words.
3. **Merge** both lists without duplicates.
4. **Rerank** with the multilingual cross-encoder, which scores every (query, chunk) pair on CPU. If the reranker is off or fails to load, a keyword score plus semantic position is used instead.
5. **Diversify:** at most 2 chunks per PDF (no cap when searching inside one file), and return the top 8.

> **Rule:** the embedding model used to query must be the same one used to index. Do not change `EMBEDDING_MODEL` or `COLLECTION_NAME` without re-indexing the whole collection.

## Document delivery with Google Drive

The agent can hand the user the **original PDF** of a document. The originals live in a Google Drive folder (or in a local folder during development), behind `repositorio_archivos.py`. The `archivos_documento` table links each `nombre_archivo` from Chroma to its file in Drive.

**How a file reaches the user:**

1. The analyst marks `solicita_archivo`; the researcher identifies the document and calls `preparar_descarga`, which checks it against the catalog and against `archivos_documento`.
2. The API returns `archivos` with a relative `url_descarga` (`/documentos/{archivo}/descargar`), and `index.html` shows the button.
3. `GET /documentos/{archivo}/descargar` downloads the file from Drive and streams it back with `Content-Disposition: attachment` and the original name, so the Drive folder can stay private. With `DRIVE_MODO_ENTREGA=redirect` it answers `302` to the Drive link instead.
4. Errors are friendly: `404` if the document is not in the catalog or has no original, `503` if Drive is unavailable. The parameter is only compared with catalog names and is never used as a disk path.

**Settings:** `ARCHIVOS_BACKEND=drive|local`, `GOOGLE_DRIVE_FOLDER_ID` (accepts the id or the full folder URL), `GOOGLE_OAUTH_CLIENT_FILE`, `GOOGLE_OAUTH_TOKEN_FILE` and `DRIVE_MODO_ENTREGA=stream|redirect`. If the token is missing, damaged or expired, the API still starts and only downloads answer `503`. The code never deletes from Drive permanently: removing a file sends it to the trash.

**Folder access.** The folder is shared **by email** with the Google account the backend uses, with the **Editor** role (Viewer is enough to download; Editor is needed for ingestion to upload). The general link access stays as Viewer or restricted, never "anyone with the link can edit". Files uploaded by the backend use that account's storage. In the long run the folder should belong to a project account rather than a person.

**Creating the Drive credentials (once):**

1. In **Google Cloud Console**, create or choose a project and enable the **Google Drive API**. The Gemini API key does not work for Drive: Drive needs an identity (OAuth).
2. In **Google Auth Platform**, set the branding (name `SIGEM`, support email) and the audience as **External**. In *Testing* mode, add the authorizing account as a test user; the token expires after 7 days. In *Production* the token does not expire, but Google requires a home page and a privacy policy URL.
3. Create an OAuth client of type **Desktop app** and save its JSON as `backend/secrets/oauth-client.json`.
4. In `backend/.env`, set `ARCHIVOS_BACKEND=drive` and `GOOGLE_DRIVE_FOLDER_ID`.
5. Run `cd backend && uv run python scripts/autorizar_drive.py`, sign in with the account that has access to the folder and accept the unverified-app warning. This writes `backend/secrets/oauth-token.json`. The scope is full `drive`; `drive.file` does not work because it only sees files created by the app itself.
6. Link the documents already indexed with their PDF. The script runs as a simulation by default:
   ```bash
   DATABASE_URL=postgresql://sigem:sigem@localhost:55432/sigem CHROMA_MODO=http uv run python scripts/sincronizar_drive.py
   DATABASE_URL=... CHROMA_MODO=http uv run python scripts/sincronizar_drive.py --aplicar [--subir-faltantes ./folder_with_pdfs]
   ```
   The report lists three groups: linked, **in Chroma but not in Drive** (not downloadable until uploaded) and in Drive but not indexed. Doubtful matches are not linked.
7. To renew an expired token, repeat step 5.

## Voice with Gemini and AWS S3

![Voice question flow](images/03-voice-flow.svg)

1. The browser records with `MediaRecorder` and sends the audio to `POST /chat-voz` with the `thread_id` and profile. Accepted formats: webm, wav, mp3, m4a, mp4 and ogg, up to 15 MB.
2. `audio.py` transcribes it with `gemini-3.5-transcribe`.
3. The graph answers exactly as with text, with `origen="voz"` so the analyst knows the text came from speech (for example, numbers written out as words). A spoken file request also returns `archivos`.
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
2. It skips content already indexed (same hash) and repeated titles. Skipped documents are not uploaded.
3. It **uploads the original to the file repository** (Drive). If the upload fails, the document is not indexed and the batch result explains why: a document the agent can find but not deliver is worse than a visible error.
4. It splits the text with `RecursiveCharacterTextSplitter` using the same 1000/200 settings as the original index.
5. It generates embeddings with `gemini-embedding-2` in batches of 25 chunks, pausing 20 s between batches to respect the Gemini quota.
6. It upserts the whole document into the Chroma server in one operation, so the agent never sees a half-indexed document.
7. It registers the `archivos_documento` row that links the document to its original. When the batch ends, the catalog cache is cleared, so every tool (including `preparar_descarga`) sees the new documents without a restart.

If step 6 or 7 fails, the document's chunks are deleted from Chroma and its original goes to the Drive trash. The manifest keeps the `id_externo` of every original. If the final title cannot be read as type and number (for example "Decreto 045 de 2026"), the result includes a warning: the document will be found by its content, but not by reference.

`POST /admin/lotes/{id}/revertir-indexacion` removes everything a batch added: its chunks in Chroma (by `documento_id`), its originals (to the Drive trash) and their rows. If it fails halfway it can be retried. Local copies stay in `backend/documentos` for auditing or re-indexing.

## Technologies

| Layer | Technologies |
| --- | --- |
| Frontend | HTML, CSS and JavaScript (no framework), gov.co style, `fetch`, `MediaRecorder`, `localStorage`, nginx |
| API | FastAPI, uvicorn, Pydantic, python-multipart; Python 3.14 in Docker, managed with uv |
| Agents | LangGraph (`StateGraph`, `PostgresSaver`), LangChain (`create_agent`, tools), langchain-google-genai |
| Models | Google Gemini (chat, embeddings, STT, TTS) via `google-genai` |
| Retrieval | Chroma server (`chromadb` 1.5.9, `HttpClient`) via langchain-chroma, sentence-transformers with CPU-only torch, rapidfuzz for similar titles |
| Data | PostgreSQL 16, SQLAlchemy, psycopg 3 with a connection pool |
| Files and audio | boto3 (AWS S3), Google Drive API v3 (google-api-python-client, google-auth, google-auth-oauthlib), PyMuPDF, Pillow, pytesseract (Tesseract OCR) |
| Observability | Langfuse (optional): every node and Gemini call is traced, grouped by `thread_id` and tagged by profile |
| Infrastructure | Docker, Docker Compose |
| Quality | pytest (347 tests with fake LLMs, fake Chroma and fake Drive), evaluation scripts in `backend/evaluacion/` |

## Known pending items

- On the free Gemini tier, `gemini-3.5-flash` allows about 4 to 6 questions with search per day. Real use needs billing enabled, or running the researcher and writer on flash-lite.
- Latency is high: a median of about 13 s per turn and up to ~60 s for questions that need several tool calls.
- The download button does not reappear when an old thread is reloaded: `archivos` is not saved in `turnos`, so the text is shown but not the button.
- Two indexed documents (`2401_decretono187.pdf` and `2403_decretono184.pdf`) are not in the Drive folder; they answer "not available for download" until they are uploaded with `sincronizar_drive.py --subir-faltantes`.
- The Drive OAuth app is in *Testing* mode, so the token must be renewed every 7 days until it is published.
- "Document 18399" (search by file code) only works with the original documents, whose file name starts with the SIGEM code.
- `admin.html` does not show the `advertencias` field of a batch result (only errors).
- 16 evaluation cases are still waiting to be re-run with the final writer prompt, because the daily flash-lite quota ran out.