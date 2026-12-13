# Demo video transcript (target: 5 to 6 minutes)

Narration is in quoted lines. Everything typed at the terminal is shown in `code`. Lines marked **Screen** describe what is on the display. Outputs shown are from the project as it is now.

Setup before recording: PowerShell open in the project folder with the venv active (`.venv\Scripts\activate`). Run `python -m pytest -q` once so the test result is ready.

## Terminal commands, in order

Type each line and press Enter. The chat exits by itself after `done`.

**Setup:**

```
.venv\Scripts\activate
cls
```

**Main session (one continuous run):**

```
python chat.py
Find me candidates with Python and 3+ years experience
Compare the top 3 matches side by side
Why did John rank higher than Jane?
Also need Docker
Why did John rank higher than Jane?
Interview questions for John
done
```

**Borderline session (a new run):**

```
python chat.py --thread borderline
Find me candidates with React, Kafka and 5+ years experience
Compare the top 3 matches side by side
Interview questions for Vikram Shah
Also need Docker
done
```

**Tests:**

```
python -m pytest -q
```

The first line of the main session goes to the `role>` prompt. Every line after that goes to the `you>` prompt.

---

## 0:00 to 0:25 Introduction

**Screen:** `docs/state_machine.md` rendered, or the README title.

"This is a resume matching agent built with LangGraph. It screens 100 resumes for one role, shortlists the top 10, and gives each one a hire, borderline or no-hire recommendation. Then it keeps talking to the recruiter: it answers comparison and why questions, writes interview questions, and re-ranks when the requirements change."

## 0:25 to 1:10 Architecture and state

**Screen:** the state diagram. Then `matching_agent.py`, scrolled to `AgentState`. Then `agent_tools.py`, scrolled to the tool names.

"The graph runs parse JD, then extract requirements, then search resumes, which is round 1. Next comes rank candidates, round 2, then generate report, round 3. After that the graph stops at human feedback and waits for the recruiter. Each reply is classified as compare, why, questions, details, refine or done. A refinement loops back through all three rounds, so the shortlist always matches the current requirements.

The state holds the conversation history, the requirements, the round 1 screen, the round 2 analysis and the previous ranking. The previous ranking is what lets the agent explain changes."

## 1:10 to 2:20 Three screening rounds

**Type:** `python chat.py`

**Type:** `Find me candidates with Python and 3+ years experience`

**Screen:** the output. It begins with `Requirements: must-have: Python; at least 3 years`, then the table of 10, then the detail block, then `Final round: 10 hire, 0 borderline, 0 no-hire.`

"Requirements are extracted first: Python is a must-have and the minimum is 3 years. Round 1 scores all 100 resumes, blending skill coverage with a BM25 retrieval score, and keeps the top 10. Round 2 lists strengths and gaps for each candidate. Round 3 gives each one a decision. All ten are hires in this sample, so the next step shows the ranking features more clearly."

## 2:20 to 3:15 Conversation: compare and why

**Type:** `Compare the top 3 matches side by side`

**Screen:** a three-row table and `Best overall: John Doe.`

"The compare request returns a side-by-side table of the top three, with the matched and missing must-haves for each."

**Type:** `Why did John rank higher than Jane?`

**Screen:** `John Doe and Jane Roe tie at 100 on the requirements. Outside the requirements, John Doe has 6 years and Jane Roe has 4 years; ...`

"The agent does not invent a reason for the ranking. Here the two tie on the requirements, so it says so, then lists what separates them: years and listed skills."

## 3:15 to 4:15 Iterative refinement

**Type:** `Also need Docker`

**Screen:** `Requirements: must-have: Python, Docker; at least 3 years`, then `Changed: added must-have Docker`, then the new table, then the `Ranking changes:` list.

"The change goes to refine requirements. The requirements are updated, and the graph runs search, rank and report again. The report then explains what changed. Sanjay Mehta moved from 7 to 5 because he now matches Docker, and several candidates entered or left the top 10."

**Type:** `Why did John rank higher than Jane?`

**Screen:** `John Doe ranks higher (100 vs 56.2) because John Doe has Docker which Jane Roe lacks; ...`

"Now the why answer uses the new requirement. Docker is the difference."

**Type:** `Interview questions for John`

**Screen:** three numbered questions, one for Python, one for Docker, one about the six years.

"The questions probe each matched skill and check the years of experience."

**Type:** `done`

**Screen:** `Session ended.`

## 4:15 to 5:15 Borderline candidates and improvement suggestions

**Type (new session):** `python chat.py --thread borderline`

**Type:** `Find me candidates with React, Kafka and 5+ years experience`

**Screen:** the header `Requirements: must-have: Kafka, React; at least 5 years`, then `Final round: 1 hire, 8 borderline, 1 no-hire.` Point at row 2, Vikram Shah, then row 5, Hana Nair.

"This query gives a mix of decisions. Vikram Shah is borderline because he has one year against the five-year minimum. The report gives a path to hire: confirm depth of experience. Hana Nair has the years but no React, so the suggestion is to show hands-on React work, such as a project, course or certificate."

**Type:** `Compare the top 3 matches side by side`

**Screen:** Lara Walsh, Vikram Shah, Chloe Okafor. Lara Walsh is the only hire.

**Type:** `Interview questions for Vikram Shah`

**Screen:** questions on Kafka and React, and one on the years of experience.

**Type:** `Also need Docker`

**Screen:** the ranking changes. Lara Malhotra moves from #6 to #5 with `score 56.2 -> 70.8`, and Hana Nair drops out of the top 10.

"Adding Docker re-runs all three rounds. Candidates who match the new requirement move up, and the agent gives the score change for each one."

**Type:** `done`

## 5:15 to 5:40 Tests

**Type:** `python -m pytest -q`

**Screen:** `20 passed`

"The project has 10 multi-turn conversation flows, which run the real graph with no network and no model key, plus unit tests for the rules. All 20 tests pass."

## 5:40 to 6:00 Limits and close

**Screen:** `README.md`, scrolled to "Design decisions and limits".

"The scoring is rule-based, so every decision can be traced to the requirements. The retrieval is BM25, not embeddings. The resumes are synthetic. Those limits are noted in the README. The agent is a LangGraph state machine with a human feedback loop, and it runs in the terminal."
