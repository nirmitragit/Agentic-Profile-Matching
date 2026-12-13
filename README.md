# Resume matching agent

A LangGraph agent that screens 100 resumes for a role, shortlists the top 10, gives each one a hire, borderline or no-hire recommendation, and then keeps talking to the recruiter: it answers comparison and "why" questions, writes interview questions, and re-ranks when the requirements change.

## Files

| File | Purpose |
|---|---|
| `matching_agent.py` | The LangGraph state machine: state, nodes, routing, and the `MatchingSession` wrapper. |
| `agent_tools.py` | The agent's tools: `extract_requirements`, `refine_requirements`, `rag_search`, `score_candidate`, `recommend`, `compare_candidates`, `explain_difference`, `generate_interview_questions`. |
| `resume_store.py` | Loads resumes through the file tools, pulls out skills and years, and builds the BM25 retrieval index. |
| `skills.py` | Skill vocabulary and aliases (`k8s` = Kubernetes, `React.js` = React). |
| `fs_tools.py` | The file tools from Milestone 1 (`read_file`, `list_files`, `write_file`, `search_in_file`), unchanged. |
| `chat.py` | Command-line chat interface. |
| `scripts/make_sample_data.py` | Generates the 100 fictional resumes (deterministic). |
| `sample_data/resumes/` | `candidate_001` to `candidate_100`, half `.txt` and half `.docx`. |
| `tests/test_flows.py` | 10 multi-turn conversation flows and unit tests for the rules. |
| `docs/state_machine.md` | State machine diagram (Mermaid). |
| `docs/sample_session.md` | A recorded session on the sample data. |

## Setup

Python 3.12 is recommended.

```powershell
cd "C:\Users\Hrishabh\Desktop\resume-matching-agent"
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python scripts\make_sample_data.py     # optional: the resumes are already in sample_data/resumes
```

## Run the chat

```powershell
python chat.py
```

```
role> Find me candidates with React and 3+ years experience
agent> Requirements: must-have: React; at least 3 years
       Round 1 screened 100 resumes and kept the top 10.
       ...table of the 10 with score and decision...
you> Compare the top 3 matches side by side
you> Why did John rank higher than Jane?
you> Also need Docker, drop React
you> Interview questions for John
you> done
```

Add `--thread NAME` to name a session. Requests that use a file path work too: a job description saved as `.txt` or `.docx` inside `sample_data/` can be given as its relative path.

## How the agent works

### State

`AgentState` in `matching_agent.py` holds:

- `messages`: the conversation history (user and assistant turns).
- `jd_text` and `requirements`: the job description and the current understanding of it (must-have skills, nice-to-have skills, minimum years).
- `screen`: round 1 results, the top 10 with a screen score and the evidence line.
- `shortlist` and `analysis`: round 2 results, the ranked ids and the full breakdown for each candidate (matched and missing skills, years, strengths, gaps).
- `previous` and `rank_changes`: the ranking before the last change, and what moved.

The checkpointer keeps this state between turns, so the requirements and shortlist persist across the conversation.

### Three screening rounds

1. **Round 1, screen (`search_resumes`).** All 100 resumes are scored. The score blends skill coverage (60%) with the BM25 retrieval score from the RAG index (40%). The top 10 are kept.
2. **Round 2, deep analysis (`rank_candidates`).** For each of the 10, the agent works out matched and missing must-haves and nice-to-haves, years against the minimum, strengths, and gaps. The shortlist is ordered by this score.
3. **Round 3, final recommendation (`generate_report`).** Each candidate gets HIRE (no gaps), BORDERLINE (one gap, either a missing must-have or short years), or NO HIRE. Borderline candidates get suggestions for what would move them to HIRE. The report also lists ranking changes since the last turn.

### Conversation and refinement

After the report, the agent pauses at `human_feedback` (LangGraph `interrupt()`). The user's reply is classified:

- **compare**: "compare the top 3", "compare John and Jane". Shows a side-by-side table.
- **why**: "why did John rank higher than Jane?" Explains the difference from the score breakdown. If the question assumes the wrong order, the answer says so. If the two tie on the requirements, it says that and lists what separates them.
- **questions**: "interview questions for John". Questions probe each matched skill, ask about each gap, and check years.
- **details**: "details for John". Strengths, gaps, and the skills found.
- **refine**: "also need Docker", "drop React", "Kafka is nice to have", "at least 5 years". The requirements change, the agent re-runs rounds 1 to 3, and the report explains which candidates moved, and why, against the previous ranking.
- **done**: ends the session.

## State machine

See [docs/state_machine.md](docs/state_machine.md) for the diagram. In short:

```
START -> parse_jd -> extract_requirements -> search_resumes -> rank_candidates -> generate_report
      -> human_feedback --refine--> refine_requirements --changed--> search_resumes
                       |                    \--no change--> human_feedback
                       |--question--> answer_question --> human_feedback
                       \--done--> END
```

## Tests

```powershell
python -m pytest -q
```

`tests/test_flows.py` runs 10 conversation flows through the real graph (no model key or network needed) and checks the rules behind them. The flows cover:

1. Natural-language query to a top-10 shortlist, with every shortlisted candidate meeting the must-have.
2. "Compare the top 3" side by side.
3. "Why did John rank higher than Jane?" in three cases: the right order, the wrong order (the agent corrects it), and a tie.
4. Adding a requirement mid-conversation, with re-ranking and an explanation of changes.
5. Making a nice-to-have, then dropping a must-have.
6. A change the agent can't act on, and a non-request.
7. Interview questions and candidate details.
8. Ending the session.
9. A vague request that gets asked for skills.
10. Borderline candidates get improvement suggestions.

## Design decisions and limits

- **No LLM in the loop.** Requirement extraction, intent classification, scoring, and the report are rule-based. This keeps results deterministic and the tests fast. The clearest upgrade would be to have a model handle intent and wording, while the scoring stays rule-based so the decisions remain auditable.
- **Retrieval is BM25, not embeddings.** It works offline and is easy to explain. Semantic matches such as "front-end" for "frontend" are not handled, beyond the aliases in `skills.py`.
- **The skill vocabulary is fixed** (`skills.py`). A skill not in the list is ignored. `Go` can also match the word "go" in prose, so the vocabulary is a trade-off.
- **Years are estimated.** An explicit "N years" phrase is used if present; otherwise the span of job date ranges in the Experience lines. Resumes with no dates show no years.
- **The sample resumes are synthetic.** They are generated, so most candidates score 100 on a simple request. The tie-break is the screen score, and "why" explains ties.
- **The file tools are from Milestone 1** (`resume-file-assistant`), copied unchanged. They refuse paths outside `sample_data/`.
