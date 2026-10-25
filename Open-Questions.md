<html><body>
<p>This is a "living" table: as the team resolves a question, the status changes to <strong>Resolved</strong> and the decision made is added (the row is not deleted—it remains as a record of the rationale behind the decision).</p>

Question | Person Responsible | Status | Decision Made
-- | -- | -- | --
Which LLM/embeddings provider will be used (considering cost and municipal data privacy)? | Daniel Fernández | Closed | Originally, we used Gemini for the embedding model (gemini-embedding-2) and a local Ollama model for the LLM. Now, with the multi-agent approach, the local model was not enough, so we decided to migrate everything to Gemini models. We still use the embedding model, but now, the Investigator and Writer node use the Gemini 3.5-flash, and the validator and evaluator the flash-lite. Note that Investigator and Writer are tested with flash-lite as well, as the flash model has very few free calls per day.
Which speech-to-text/text-to-speech service will be integrated? | Miguel Machado | Closed | We also use models from the Gemini family for STT/TTS, being gemini-3.5-transcribe and gemini-3.1-flash-tts-preview, respectively.
Who will have repository administrator permissions: a single role or multiple roles (by department)? | Team, talks with Marinilla | Closed | It was decided that, for the MVP, we have one role, and any user with that role and that passes the login can index new documents to the agent.
Exactly which user profiles will be defined (how many and based on what criteria)? | Maria Camila Botero | Closed | Information about characterization profiles offered in the "User Profiles" section in the wiki.


</body>
</html>

