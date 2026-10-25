Session 1 – Frontend: Interface and User Characterization
- [x] The interface loads correctly on desktop and mobile
- [x] The characterization flow works without errors
- [x] The resulting profile is saved in localStorage and persists when the page is reloaded
- [x] If a saved profile already exists, the user goes straight to the chat without repeating the survey
- [x] The "active profile" badge displays correctly once the profile has been selected
- [x] The logic that maps answers to a profile (format + familiarity + complexity) assigns the correct profile in all possible cases

Session 2 – Text Chat
- [x] The text field validates that the question is not empty before sending it
- [x] Each message sent correctly includes: message, thread_id, and active profile
- [ ] The agent's response is displayed in the chat without formatting errors
- [x] The "Typing…" state is shown while waiting for the response and disappears when it arrives
- [x] Backend connection errors are handled with a clear message for the user
- [x] The conversation history is correctly retrieved when the user returns (/historial endpoint)

Session 3 – Voice Chat
- [x] Microphone permissions are requested correctly, and the error is handled if they are denied
- [x] Audio recording starts and stops correctly (microphone button with visual state)
- [x] The recorded audio is correctly transcribed to text
- [x] The agent's response is synthesized into audio and is playable
- [x] Both audios (question and response) remain available when the history is reloaded
- [x] The audio format and maximum size are validated before processing
- [x] An empty audio or one with no detectable speech does not generate a made-up response, but instead a notice to the user

Session 4 – RAG Agent and Profile Adaptation
- [x] The agent exclusively uses the buscar_en_sigem tool to answer about procedures, formats, or regulations
- [x] The agent does NOT respond with external knowledge when the question is about SIGEM
- [x] Each profile (P0, P1, P2, P3) generates a clearly distinct response style for the same question
- [x] Regulatory/legal content is explained in understandable language according to the active profile, without altering the legal meaning
- [x] The agent maintains conversation memory within the same thread_id
- [x] When there are no relevant results in SIGEM, the agent clearly states so instead of making up an answer
- [x] Greeting, out-of-context, and ambiguous-query responses are triggered correctly

Session 5 – Persistence (Database and Storage)
- [x] Each conversation turn (user and agent) is correctly saved in the database
- [x] Audio files are correctly uploaded to S3 and only the key is stored
- [x] Signed audio URLs are generated correctly and expire as expected
- [x] The history per thread_id is retrieved completely and in the correct order
- [x] Tables are created automatically when the application starts if they do not exist

Session 6 – SIGEM Content Administration
- [x] Design and implement the administration panel for uploading/updating documents
- [x] Implement document CRUD (upload, replace, delete, categorize)
- [x] Implement OCR for documents delivered as images
- [x] Implement the incremental reindexing pipeline (detection of new/modified documents)
- [x] Display the reindexing status (in progress, completed, error)
- [x] Implement the document change history (who, when, what type of change)

Session 7 – Infrastructure and Deployment
- [x] The backend starts up correctly with Docker (environment variables, dependencies)
- [x] The frontend starts up correctly with Docker
- [x] docker-compose brings up the entire system (frontend + backend + database + chroma) without errors
- [x] Sensitive variables (API keys, S3/DB credentials) are kept out of the source code, in environment variables
- [x] The system responds correctly in a clean environment (not only on the developer's machine)

Session 8 – Quality, Testing, and PRD Compliance
- [x] Every agent response can be traced back to the SIGEM documents the information came from
- [ ] Text response time stays below approximately 8 seconds in normal testing
- [x] The complete end-to-end flow was tested: characterization → question (text and voice) → profile-adapted response → history
- [ ] All 4 profiles (P0–P3) were tested with the same question to confirm that the language changes as expected
- [x] The "not found" and "ambiguous question" test cases were documented


