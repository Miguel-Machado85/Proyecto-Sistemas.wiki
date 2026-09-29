Session 1 – Frontend: Interface and User Characterization
- [ ] The interface loads correctly on desktop and mobile
- [ ] The characterization flow works without errors
- [ ] The resulting profile is saved in localStorage and persists when the page is reloaded
- [ ] If a saved profile already exists, the user goes straight to the chat without repeating the survey
- [ ] The "active profile" badge displays correctly once the profile has been selected
- [ ] The logic that maps answers to a profile (format + familiarity + complexity) assigns the correct profile in all possible cases

Session 2 – Text Chat
- [ ] The text field validates that the question is not empty before sending it
- [ ] Each message sent correctly includes: message, thread_id, and active profile
- [ ] The agent's response is displayed in the chat without formatting errors
- [ ] The "Typing…" state is shown while waiting for the response and disappears when it arrives
- [ ] Backend connection errors are handled with a clear message for the user
- [ ] The conversation history is correctly retrieved when the user returns (/historial endpoint)

Session 3 – Voice Chat
- [ ] Microphone permissions are requested correctly, and the error is handled if they are denied
- [ ] Audio recording starts and stops correctly (microphone button with visual state)
- [ ] The recorded audio is correctly transcribed to text
- [ ] The agent's response is synthesized into audio and is playable
- [ ] Both audios (question and response) remain available when the history is reloaded
- [ ] The audio format and maximum size are validated before processing
- [ ] An empty audio or one with no detectable speech does not generate a made-up response, but instead a notice to the user

Session 4 – RAG Agent and Profile Adaptation
- [ ] The agent exclusively uses the buscar_en_sigem tool to answer about procedures, formats, or regulations
- [ ] The agent does NOT respond with external knowledge when the question is about SIGEM
- [ ] Each profile (P0, P1, P2, P3) generates a clearly distinct response style for the same question
- [ ] Regulatory/legal content is explained in understandable language according to the active profile, without altering the legal meaning
- [ ] The agent maintains conversation memory within the same thread_id
- [ ] When there are no relevant results in SIGEM, the agent clearly states so instead of making up an answer
- [ ] Greeting, out-of-context, and ambiguous-query responses are triggered correctly

Session 5 – Persistence (Database and Storage)
- [ ] Each conversation turn (user and agent) is correctly saved in the database
- [ ] Audio files are correctly uploaded to S3 and only the key is stored
- [ ] Signed audio URLs are generated correctly and expire as expected
- [ ] The history per thread_id is retrieved completely and in the correct order
- [ ] Tables are created automatically when the application starts if they do not exist

Session 6 – SIGEM Content Administration
- [ ] Design and implement the administration panel for uploading/updating documents
- [ ] Implement document CRUD (upload, replace, delete, categorize)
- [ ] Implement OCR for documents delivered as images
- [ ] Implement the incremental reindexing pipeline (detection of new/modified documents)
- [ ] Display the reindexing status (in progress, completed, error)
- [ ] Implement the document change history (who, when, what type of change)

Session 7 – Infrastructure and Deployment
- [ ] The backend starts up correctly with Docker (environment variables, dependencies)
- [ ] The frontend starts up correctly with Docker
- [ ] docker-compose brings up the entire system (frontend + backend + database) without errors
- [ ] Sensitive variables (API keys, S3/DB credentials) are kept out of the source code, in environment variables
- [ ] The system responds correctly in a clean environment (not only on the developer's machine)

Session 8 – Quality, Testing, and PRD Compliance
- [ ] Every agent response can be traced back to the SIGEM documents the information came from
- [ ] Text response time stays below approximately 8 seconds in normal testing
- [ ] The complete end-to-end flow was tested: characterization → question (text and voice) → profile-adapted response → history
- [ ] All 4 profiles (P0–P3) were tested with the same question to confirm that the language changes as expected
- [ ] The "not found" and "ambiguous question" test cases were documented


