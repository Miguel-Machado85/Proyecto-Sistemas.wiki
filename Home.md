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
<!--StartFragment--><html><head></head><body><h1>Arquitectura técnica</h1>
<h2>Resumen</h2>
<p>El sistema tiene 3 piezas que corren en contenedores Docker separados, orquestados con <code>docker-compose.yml</code> en la raíz del repo: un <strong>frontend</strong> estático, un <strong>backend</strong> que expone el agente, y tiene el modelo de Ollama local como servicio interno, y una <strong>base de datos</strong> de postgres para guardar el thread_id de cada persona, sus mensajes y URLs de un bucket s3 si se usó audio. Además, al ser un RAG, tenemos una <strong>base vectorial</strong> (Chroma).</p>
<pre><code>Proyecto-Sistemas/
├── backend/
│   ├── agente_sigem/       (paquete Python — ver abajo)
│   ├── main.py
│   ├── pyproject.toml / uv.lock
│   ├── .env                (no se sube a git)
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
<li><strong>Sin framework</strong> (React/Vue/Angular descartados a propósito) — HTML, CSS y JavaScript plano, para mantener control total sobre el diseño (basado en el estilo de gov.co) y no sumarle una curva de aprendizaje extra al equipo.</li>
<li><strong><code>index.html</code></strong> contiene: el menú principal (header gov.co + escudo de la Alcaldía de Marinilla), el cuestionario de caracterización (US-02), el área de chat con scroll y el campo de pregunta con botón de micrófono. Con el botón de micrófono, se implementó una captura de audio que se envía como endpoint al backend.</li>
<li><strong>Caracterización (US-02):</strong> flujo de preguntas en JavaScript que calcula un perfil (P0 a P3) y lo guarda en <code>localStorage</code>. El chat permanece oculto hasta que el usuario completa el cuestionario o lo omite explícitamente.</li>
<li><strong>Chat:</strong> cada mensaje del usuario y del agente se agrega como una burbuja al contenedor <code>#chat-messages</code> (con scroll automático al último mensaje). Valida que la pregunta no esté vacía antes de enviarla.</li>
<li><strong>Conexión al backend:</strong> <code>fetch()</code> directo a <code>http://localhost:8001/chat</code> (configurable vía la constante <code>API_BASE_URL</code>). Sin ningún framework de por medio — el navegador le habla al backend por HTTP normal.</li>
<li><strong>Servido por:</strong> un contenedor nginx (<code>frontend/Dockerfile</code>) que solo entrega los archivos estáticos — no hay lógica de servidor del lado del frontend.</li>
</ul>
<h2>Backend</h2>
<ul>
<li><strong>Framework:</strong> FastAPI, elegido sobre Flask por su soporte nativo de async — relevante porque las llamadas al LLM tardan varios segundos, y FastAPI puede seguir atendiendo otras peticiones mientras tanto.</li>
<li><strong>Estructura del paquete <code>agente_sigem/</code>:</strong>
<ul>
<li><code>config.py</code> — variables de entorno (modelos, conexión a Chroma, API keys). Todo configurable sin tocar código.</li>
<li><code>agent.py</code> — define la tool <code>buscar_en_sigem</code> (retriever sobre Chroma) y el grafo de LangGraph (nodo <code>asistente</code> ↔ nodo <code>tools</code>, con memoria vía <code>MemorySaver</code>).</li>
<li><code>api.py</code> — expone <code>/health</code>, <code>/chat</code>, <code>/chat-voz</code> y <code>/historial</code>. El segundo recibe <code>{ mensaje, thread_id }</code>, invoca el grafo, devuelve <code>{ respuesta, thread_id, pasos, tiempo_ms }</code> y guarda la respuesta con el thread_id para la persistencia. El tercero hace lo mismo, solo que recibe un archivo de audio que se transforma con el modelo stt de Gemini, responde con el grafo y guarda para persistencia. El cuarto busca el contenido de un thread_id para darle contexto al agente con una conversación ya iniciada.</li>
<li><code>audio.py</code> — Manejo y transformacion tts y stt, usnado los modelos de Gemini con el mismo google-api-key que usamos para los embeddings.</li>
<li><code>db.py</code> — Define la estructura de la base de datos para Postgres, para definir los atributos a guardar, y las consultas como guardar un nuevo mensaje, y conseguir el historial si existe de un thread_id</li>
<li><code>storage.py</code> — Se encarga de guardar tanto los mensajes entre el agente y el usuario para asegurar persistencia en Postgres, y opcionalmente guardar archivos de audio, si se usó, en un bucket conectado de s3 en aws.</li>
</ul>
</li>
<li><strong>Orquestación del agente:</strong> LangGraph, elegido sobre LangChain solo.</li>
<li><strong>Patrón del agente:</strong> "router con herramientas" — una sola llamada al LLM decide si la pregunta es ambigua (pide aclaración) o cuál herramienta de búsqueda usar, sin necesidad de un agente autónomo complejo.</li>
</ul>
<h3>Modelos usados (y por qué están mezclados)</h3>

Función | Modelo/proveedor | Por qué
-- | -- | --
Chat (genera la respuesta final) | Ollama, local | Gratis — no requiere API key ni consume presupuesto por cada mensaje, que es el costo más alto de una conversación.
Embeddings (indexar y buscar en SIGEM) | Gemini (gemini-embedding-001) | Hace los embeddings, y usando el mismo el agente lo usa como retriever para hacer la busqueda semántica.
TTS | Gemini | Ya que usamos embeddings con el google api key que tenemos, aprovechamos esto también.
STT | Gemini | Misma razón de TTS.


<p>No hay ningún problema técnico en mezclar proveedores entre LLM y embeddings — son dos herramientas independientes; la única regla real es que el modelo de embeddings sea el mismo al indexar y al consultar.</p>
<h2>Base vectorial (Chroma)</h2>
<ul>
<li>Este backend no hace ingesta, solo consulta, dado que la información debe ser únicamente la existente en el SIGEM.</li>
</ul>
<h2>Docker</h2>
<ul>
<li><strong>Tres contenedores</strong> (no uno solo sirviendo ambas cosas), porque el frontend ya estaba construido asumiendo un origen aparte (CORS abierto en <code>api.py</code>, <code>fetch</code> a una URL absoluta) — esta arquitectura no requirió cambiar nada de lo ya construido.</li>
<li><code>backend/Dockerfile</code>: imagen basada en <code>python:3.14-slim</code> + <code>uv</code> para las dependencias, expone el puerto 8001, corre <code>uvicorn agente_sigem.api:app</code> y tiene una variable interna para conseguir Ollama por docker también..</li>
<li><code>frontend/Dockerfile</code>: imagen <code>nginx:alpine</code>, sirve <code>index.html</code> y <code>assets/</code> como archivos estáticos, expone el puerto 80 (mapeado a 8080 en el host).</li>
<li><code>Postgres</code>: Una imagen de Postgres con un volumen integrado para persistir las sesiones, guardar nuevas y buscar los historiales para que el contexto del agente siempre se llene.</li>
<li><code>docker-compose.yml</code> en la raíz orquesta los 3 servicios. El frontend le sigue hablando al backend por <code>localhost:8001</code> (no por el nombre interno <code>backend</code>), porque quien hace el <code>fetch</code> es el navegador del usuario, no un contenedor.</li>
<li><code>.env</code> vive dentro de <code>backend/</code> (no en la raíz), porque es ahí donde <code>docker-compose.yml</code> lo busca (<code>env_file: ./backend/.env</code>), y está en <code>.gitignore</code> para no subir la API key de Gemini a GitHub.</li>
</ul>
<h2>Pendientes conocidos</h2>
<ul>
</ul></body></html><!--EndFragment-->
</body>
</html>