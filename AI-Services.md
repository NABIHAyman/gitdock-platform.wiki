# AI services

[Home](Home) › AI services

Four services apply AI or machine learning, each to a different problem. Paths
are relative to `backend/gitdock-backend/`.

| Service | Problem | Approach |
|---|---|---|
| [YAM](#yam--multi-agent-rag-assistant) | "Who should work on this?" "How is the team doing?" | LLM router, specialised agents, RAG over developer profiles |
| [Sentinel](#sentinel--real-time-audit-of-commit-diffs) | Security issues slipping into commits | Streaming pipeline, LLM audit with a typed verdict |
| [Anomaly detection](#anomaly-detection--gitdock-ai) | Unusual commits nobody notices | Isolation Forest, explained by rules |
| [Task-risk prediction](#task-risk-prediction--ai_alerte) | Tasks about to miss their deadline | XGBoost classifier |

---

## One rule: the model reads, the code decides

A model is good at reading unstructured input — a question, a diff, a set of
commit statistics — and poor at being the last word. Every AI service here
keeps the model to reading and classifying, and leaves decisions and side
effects to code:

- **YAM** — the model must return one of three typed intents; the code routes.
- **Sentinel** — the model must return a typed report (`is_clean`, a list of
  vulnerabilities with a severity from `LOW` to `CRITICAL`); the code indexes,
  broadcasts and publishes it.
- **Anomaly detection** — the model flags an outlier; explicit rules say why.

---

## YAM — multi-agent RAG assistant

**Service:** `gitdock-yam` · FastAPI · port 8012 · behind the gateway at `/api/yam/**`

YAM answers questions about a team in natural language and proposes developers
for a need. The team builder's answer comes with a button that creates the
project with the proposed team.

![YAM assistant](images/ui-yam-assistant.png)

### How a question is answered

```mermaid
flowchart TD
    Q["Question"] --> R{"Router<br/>LLM → typed intent"}
    R -->|team_builder| TB["Team-builder agent"]
    R -->|analytics| AN["Analytics agent"]
    R -->|general_chat| GC["General agent"]
    TB --> RAG["RAG search<br/>SentenceTransformers + ChromaDB"]
    RAG --> TB
    TB --> OUT["TeamRecommendation<br/>(typed) + 'create project' action"]
    AN --> OUT2["Answer"]
    GC --> OUT2
    H[("MongoDB<br/>chat history")] -.-> TB & AN & GC
```

1. **Routing.** A first model call classifies the question into
   `team_builder`, `analytics` or `general_chat`. The answer must match the
   Pydantic schema `IntentClassification` (`src/schemas/chat_schemas.py`), whose
   `intent` field is a `Literal` of those three values.
2. **Agent.** The code hands the question to the matching agent, each with its
   own prompt and context (`src/routes/chat.py`). Agents are Pydantic-AI agents.
3. **Retrieval.** The team builder embeds the need and retrieves the closest
   developer profiles from ChromaDB (`src/rag/chroma_service.py`,
   `search_developers`), then asks the model to choose among them, as a typed
   `TeamRecommendation`.
4. **History.** Conversations are kept in MongoDB
   (`src/mongodb/chat_history_service.py`).

### Keeping profiles fresh

Profiles are not rebuilt by a batch job: YAM listens to RabbitMQ
(`src/messaging/rabbitmq_consumer.py`) for `project.commit.saved` and
`collaborator.added.event` on `gitdock.exchange`, and `task.completed` on
`task.exchange`, and re-embeds the developer concerned
(`upsert_developer`).

![YAM RAG sequence](images/sequence-yam-rag.png)

![YAM context model](images/context-yam.png)

---

## Sentinel — real-time audit of commit diffs

**Service:** `gitdock-sentinel` · FastAPI · port 8010 (8013 in Compose)

Sentinel audits every commit diff for security issues as it is pushed, and
shows the verdict live.

![Sentinel control center](images/ui-sentinel-control-center.png)

### Pipeline

```mermaid
flowchart LR
    SY["gitdock-sync"] -->|raw-commits| K[["Kafka"]]
    K --> SP["Spark job<br/>drop empty, huge<br/>and bot commits"]
    SP -->|cleaned-commits| K
    K --> SE["Sentinel consumer"]
    SE --> L["LLM cascade<br/>Ollama → Gemini"]
    L -->|SentinelAnalysisReport| SE
    SE --> C[("ChromaDB<br/>code chunks")]
    SE -->|WebSocket| FE["3D radar"]
    SE -->|sentinel.audit.result| MQ[["RabbitMQ"]]
```

1. **Clean.** A Spark Structured Streaming job reads `raw-commits` and drops
   diffs of 10 characters or fewer, diffs of 15,000 characters or more, and
   bot commits, before writing `cleaned-commits`.
2. **Audit.** The Kafka consumer (`src/messaging/kafka_consumer.py`) sends each
   diff to `SentinelAnalyzer.analyze_commit` (`src/llm/sentinel_analyzer.py`).
   The model must answer with a `SentinelAnalysisReport`
   (`src/schemas/sentinel_schema.py`): `is_clean`, a one-sentence `summary`, and
   a list of `Vulnerability` items, each with a `severity` (`LOW`, `MEDIUM`,
   `HIGH`, `CRITICAL`), a `type`, the offending `line_snippet` and a
   `recommendation`.
3. **Index.** The diff is stored as a code chunk in Sentinel's own ChromaDB
   collection (`src/rag/chroma_service.py`, `upsert_code_chunk`).
4. **Publish.** The verdict is broadcast to every connected browser over
   WebSocket (`/api/ws/sentinel`), where the 3D radar renders it, and published
   to RabbitMQ with the routing key `sentinel.audit.result`.

### Test tooling

`scripts/` contains producers used to exercise the pipeline without real
pushes: `chaos_producer.py` and `chaos_producer_lite.py` inject synthetic
commits — including a deliberately vulnerable one with a fake hard-coded
password, which the audit is expected to flag — and `gh_replayer.py` and
`smart_fetcher.py` replay real GitHub history. A `DRY_RUN` setting is also
available.

![Sentinel audit sequence](images/sequence-sentinel-audit.png)

![Sentinel context model](images/context-sentinel.png)

---

## LLM cascade (YAM and Sentinel)

Both services build their model list in `src/llm/llm_factory.py`: Ollama
"always first", Gemini "only as a fallback", and Gemini only if a key is
configured. `execute_with_cascade` tries them in order until one answers.

| | Ollama (local) | Gemini (cloud) |
|---|---|---|
| Role | Default | Fallback |
| Data | Stays on the machine | Leaves the machine |
| Cost | None per call | Per call |

---

## Anomaly detection — `gitdock-ai`

**Service:** `gitdock-ai` · FastAPI · port 8000 · behind the gateway at `/api/v1/**`

Flags commits that stand out in a project's history.

1. **Detect.** An Isolation Forest (scikit-learn, `contamination=0.15`) is fitted
   on five scaled features per commit: `total_changes`, `additions`,
   `deletions`, `files_count` and `hour` (`src/core/anomaly_engine.py`).
2. **Explain.** For each commit flagged as an outlier, explicit rules give the
   reasons: more than 1,200 changed lines ("massive volume"), more than 12
   files ("too many files"), committed between 23:00 and 7:00 ("off-hours"),
   or a message mentioning fix, bug or error ("critical fix").

The model says *that* a commit is unusual; the rules say *why*, in terms a
manager can act on. A Streamlit dashboard is also included.

![Anomaly detection](images/ui-anomaly-detection.png)

---

## Task-risk prediction — `AI_Alerte`

**Service:** `AI_Alerte` · Streamlit dashboard (`app.py`)

Predicts which tasks are at risk of missing their deadline.

- **Training** (`train.py`): features built by `features.py` from task data
  (commits, days since last update, days to deadline…), a risk label, and an
  `XGBClassifier`; the model is saved as `model.pkl`.
- **Dashboard** (`app.py`): the "AI Reminder" view loads live tasks from MySQL,
  predicts their risk, and lists the tasks that are high-risk or due within
  48 hours. An exporter writes them to CSV.

![Task-risk context model](images/context-ai-alert.png)

← [Design patterns](Design-Patterns) · Next: **[CI/CD](CI-CD)** →
