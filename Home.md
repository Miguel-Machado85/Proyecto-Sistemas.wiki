# SIGEM Conversational Assistant — Project Wiki

**Product Goal:**
To develop an intelligent agent that enables residents of the municipality of Marinilla and municipal government staff to easily and efficiently access information available in the SIGEM regulatory system, providing an inclusive experience for all types of users, regardless of their level of technical expertise.

This Wiki documents the context, technical decisions, and team conventions. The complete backlog (epics, stories, tasks) resides in the [GitHub Project](https://github.com/users/Miguel-Machado85/projects/3/views/1)(#) — this Wiki does not duplicate it, but merely references it.

## Navigation

- [[Product Goal]]
- [[Scope]]
- [[Epics]]
- [[Sprint goals]]
- [[Technical Architecture]]
- [[User Profiles]]
- [[Team Conventions]]
- [[Open Questions]]

---
<html><body>
<!--StartFragment--><html><head></head><body><h1>Technical Arquitecture</h1>
<h2>Summary</h2>
<p>The system consists of three components running in separate Docker containers, orchestrated via a <code>docker-compose.yml</code> file at the repository root: a static <strong>frontend</strong>; a <strong>backend</strong> that exposes the agent and runs the local Ollama model as an internal service; and a PostgreSQL <strong>database</strong> to store each user's <code>thread_id</code> and messages, as well as S3 bucket URLs if audio was used. Additionally, since it is a RAG system, we include a <strong>vector database</strong> (Chroma).</p>
<pre><code>Proyecto-Sistemas/
├── backend/
│   ├── agente_sigem/       (Python packet — view below)
│   ├── main.py
│   ├── pyproject.toml / uv.lock
│   ├── .env                (doesn't get pushed to the repo)
│   ├── .gitignore
│   └── Dockerfile
├── frontend/
│   ├── index.html
│   ├── assets/
│   └── Dockerfile
└── docker-compose.yml
</code></pre>
<h2>Frontend</h2>
<ul>
<li><strong>No framework</strong> (React, Vue, and Angular intentionally excluded) — uses plain HTML, CSS, and JavaScript to maintain full control over the design (based on the gov.co style) and avoid adding an extra learning curve for the team.</li>
<li><strong><code>index.html</code></strong> contains: the main menu (gov.co header + Marinilla Mayor's Office coat of arms), the characterization questionnaire (US-02), the scrollable chat area, and the question input field with a microphone button. The microphone button implements audio capture, which is sent to the backend endpoint.</li>
<li><strong>Characterization (US-02):</strong> a JavaScript-based question flow that calculates a profile (P0 to P3) and saves it to <code>localStorage</code>. The chat remains hidden until the user completes the questionnaire or explicitly skips it.</li>
<li><strong>Chat:</strong> each user and agent message is added as a bubble to the <code>#chat-messages</code> container (with automatic scrolling to the latest message). It validates that the question is not empty before sending.</li>
<li><strong>Backend connection:</strong> direct <code>fetch()</code> call to <code>http://localhost:8001/chat</code> (configurable via the <code>API_BASE_URL</code> constant). No intermediate framework—the browser communicates with the backend via standard HTTP.</li>
<li><strong>Served by:</strong> an Nginx container (<code>frontend/Dockerfile</code>) that serves only static files—there is no server-side logic on the frontend.</li>
</ul>
<h2>Backend</h2>
<ul>
<li><strong>Framework:</strong> FastAPI, chosen over Flask for its native async support—relevant because LLM calls take several seconds, and FastAPI can continue handling other requests in the meantime.</li>
<li><strong>Structure of the <code>agente_sigem/</code> package:</strong>
<ul>
<li><code>config.py</code> — Environment variables (models, Chroma connection, API keys). Everything is configurable without modifying code.</li>
<li><code>agent.py</code> — Defines the <code>buscar_en_sigem</code> tool (a retriever over Chroma) and the LangGraph graph (<code>assistant</code> node ↔ <code>tools</code> node, with memory via <code>MemorySaver</code>).</li>
<li><code>api.py</code> — Exposes <code>/health</code>, <code>/chat</code>, <code>/chat-voz</code>, and <code>/historial</code>. The second endpoint receives <code>{ message, thread_id }</code>, invokes the graph, returns <code>{ response, thread_id, steps, time_ms }</code>, and saves the response associated with the <code>thread_id</code> for persistence. The third does the same but receives an audio file—which is converted using Gemini's STT model—before generating a response via the graph and saving it. The fourth retrieves the content for a given <code>thread_id</code> to provide context to the agent regarding an ongoing conversation.</li>
<li><code>audio.py</code> — Handles TTS and STT processing and conversion, using Gemini models with the same Google API key used for embeddings.</li>
<li><code>db.py</code> — Defines the PostgreSQL database structure (attributes to be stored) and queries for operations such as saving a new message and retrieving existing history for a <code>thread_id</code>.</li>
<li><code>storage.py</code> — Manages the storage of messages exchanged between the agent and the user to ensure persistence in PostgreSQL, and optionally saves audio files (if used) to a connected AWS S3 bucket.</li>
</ul>
</li>
<li><strong>Agent orchestration:</strong> LangGraph, chosen over LangChain alone.</li>
<li><strong>Agent pattern:</strong> "Router with tools" — a single LLM call decides whether the question is ambiguous (requesting clarification) or which search tool to use, without the need for a complex autonomous agent.</li>
</ul>
<h3>Models used</h3>

Function | Model/Provider | Reason
-- | -- | --
Chat (generates the final response) | Ollama, local | Free — requires no API key and consumes no budget per message, which is the highest cost in a conversation.
Embeddings (indexing and searching SIGEM) | Gemini (gemini-embedding-001) | Generates embeddings; the agent also uses this same model as a retriever to perform semantic searches.
TTS | Gemini | Since we are already using embeddings with our existing Google API key, we leverage this for TTS as well.
STT | Gemini | Same reason as TTS.


<p>There are no technical issues with mixing providers for LLMs and embeddings—they are two independent tools; the only real rule is that the embedding model used for indexing must be the same as the one used for querying.</p>
<h2>Vector database (Chroma)</h2>
<ul>
<li>This backend handles querying only, not ingestion, since the information must come exclusively from the existing SIGEM data.</li>
</ul>
<h2>Docker</h2>
<ul>
<li><strong>Three containers</strong> (rather than a single one serving both functions), because the frontend was already built assuming a separate origin (CORS enabled in <code>api.py</code>, <code>fetch</code> calls using an absolute URL)—this architecture required no changes to the existing code.</li>
<li><code>backend/Dockerfile</code>: image based on <code>python:3.14-slim</code> + <code>uv</code> for dependencies; exposes port 8001, runs <code>uvicorn agente_sigem.api:app</code>, and includes an internal variable to access Ollama via Docker as well.</li>
<li><code>frontend/Dockerfile</code>: <code>nginx:alpine</code> image; serves <code>index.html</code> and <code>assets/</code> as static files; exposes port 80 (mapped to 8080 on the host).</li>
<li><code>Postgres</code>: A Postgres image with an integrated volume to persist sessions, save new ones, and retrieve histories so the agent's context is always populated.</li>
<li><code>docker-compose.yml</code> at the root orchestrates the three services.</li>
</ul> The frontend still communicates with the backend via <code>localhost:8001</code> (not the internal name <code>backend</code>), because the <code>fetch</code> request is made by the user's browser, not a container.</li>
<li>The <code>.env</code> file resides inside <code>backend/</code> (not at the root), because that is where <code>docker-compose.yml</code> looks for it (<code>env_file: ./backend/.env</code>), and it is included in <code>.gitignore</code> to prevent uploading the Gemini API key to GitHub.</li>
</ul>
<h2>Known pending items</h2>
<ul>
</ul>