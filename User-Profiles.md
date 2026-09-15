<html>
<body>
<!--StartFragment--><html><head></head><body><h1>User Characterization (US-02)</h1>
<h2>Characterization profiles (content for issue #20)</h2>
<p>Before the user starts talking to the agent, the system needs to know who they are (or at least what type of user they are) in order to adapt the language and format of the response.</p>
<p>That is why four profiles were defined.</p>
<p>The reason these four profiles were defined is that they cover the full range of users mentioned in the PRD, in epic EP01, story US-02: people who cannot read or write, people who prefer simple language, people who use technical language, and a mandatory neutral profile for cases where the user does not take part in the initial characterization. This definition is based on original research and on the acceptance criteria already established in the PRD for story US-02.</p>

Profile | Description | Language level | Response format | User example
-- | -- | -- | -- | --
Profile 1 (no digital experience / cannot read or write) | User with difficulty reading, writing, or navigating platforms | Very simple, short sentences, no technical terms or legal jargon | Audio (input and output), with simple text as visual support | Elderly adult, person with low level of schooling
Profile 2 (general citizen) | Uses basic technology but is not familiar with legal language | Simple, explains any legal term before using it | Text, with the option to enable audio | Average citizen inquiring about a specific procedure
Profile 3 (official / technical user) | Familiar with internal processes and/or regulations | Technical, can cite articles/regulations directly | Text | City hall official, contractors, lawyer
Profile 0 neutral (default) | Activated if the characterization is skipped | Intermediate, neither too technical nor too basic | Text | Any user who does not answer the initial question


<h2>Initial characterization question flow (content for issue #21)</h2>
<p><strong>Objective:</strong> identify the user's profile in a maximum of 3 questions, without it feeling like a long form, and without blocking access if the user does not want to answer.</p>
<h3>Proposed sequence</h3>
<p><strong>Screen 1: Welcome + question 1</strong></p>
<blockquote>
<p>"How do you prefer to receive the information?"</p>
</blockquote>
<ul>
<li>Audio (with audio emoji)</li>
<li>Text (with a text emoji)</li>
<li>Both</li>
<li><em>(secondary link, not a button)</em> "I'd rather not answer"</li>
</ul>
<p><strong>Screen 2: Question 2</strong> (only if question 1 was answered)</p>
<blockquote>
<p>"How familiar are you with legal procedures and documents?"</p>
</blockquote>
<ul>
<li>A little</li>
<li>Somewhat</li>
<li>A lot</li>
<li>"I'd rather not answer"</li>
</ul>
<p><strong>Screen 3: Question 3</strong> (optional, only to refine further)</p>
<blockquote>
<p>"Do you prefer simple or more technical explanations?"</p>
</blockquote>
<ul>
<li>Simple</li>
<li>Technical</li>
</ul>
<p><strong>Skip rule:</strong> if the user selects "I'd rather not answer" at any point, or closes/skips the characterization, the system automatically assigns the neutral profile (P0), leaving it available to be adjusted later from within the conversation.</p>
<h3>Mapping of answers to profile</h3>
<ul>
<li>Audio + Low familiarity → <strong>P1</strong></li>
<li>Text + Low/Some familiarity → <strong>P2</strong></li>
<li>Text + High familiarity / Technical → <strong>P3</strong></li>
<li>No answer → <strong>P0</strong></li>
</ul>
<h2>Default profile (content for issue #24)</h2>
<p>Intermediate language (neither as technical as P3, nor as simplified as P1), text response format, with no automatic audio activation.</p>
<p><strong>Justification:</strong></p>
<ul>
<li>It is the safest profile when nothing is known about the user, since it avoids assuming that someone is an official (technical language) or that they need a more simplified level (which could feel condescending to someone who doesn't need it).</li>
<li>It meets the US-02 acceptance criterion: "when the user chooses not to answer, the system applies a default profile (neutral language) and allows it to be adjusted later."</li>
</ul></body></html><!--EndFragment-->
</body>
</html>