# Architecture

[Home](Home) › Architecture

---

## Contents

- [Overview](#overview)
- [Communication](#communication) — HTTP, RabbitMQ, Kafka, WebSocket
- [Data](#data) — one store per service
- [Main flows](#main-flows) — sequence diagrams
- [Bounded contexts](#bounded-contexts) — one model per service
- [Deployment topology](#deployment-topology)
- [Known integration issues](#known-integration-issues)

---

## Overview

GitDock is split along business boundaries: each service owns one bounded
context and its own data. The frontend reaches them through a single API
Gateway, which resolves most services through Eureka. Services call each other
over HTTP only when they need an answer right away; everything else travels as
events.

```mermaid
flowchart LR
    FE["Frontend<br/>Vue 3 · :5173"]
    GH(("GitHub<br/>webhooks"))

    subgraph entry["Entry point"]
        GW["API Gateway<br/>Spring Cloud · :8080"]
        EU["Eureka<br/>:8761"]
    end

    subgraph core["Core services"]
        AUTH["gitdock-auth<br/>Spring Boot · :8081"]
        PROJ["gitdock-project<br/>Spring Boot · :8083"]
        SYNC["gitdock-sync<br/>Spring Boot · :8084"]
        NOTIF["gitdock-notification<br/>Spring Boot · :8085"]
        TASK["gitdock-task<br/>Symfony · :8089"]
        GAME["gitdock-gamification<br/>ASP.NET Core · :5292"]
    end

    subgraph ai["AI services"]
        YAM["gitdock-yam<br/>multi-agent RAG · :8012"]
        SENT["gitdock-sentinel<br/>diff audit · :8010"]
    end

    RMQ[["RabbitMQ"]]
    KAFKA[["Kafka"]]
    SPARK["Spark job"]
    CHROMA[("ChromaDB")]
    LLM["LLM cascade<br/>Ollama → Gemini"]

    FE -->|REST| GW
    FE -.->|STOMP| NOTIF
    FE -.->|WebSocket| SENT
    GW --> AUTH & PROJ & SYNC & NOTIF & TASK & GAME & YAM
    GW & AUTH & PROJ & SYNC & NOTIF -.->|register| EU
    PROJ -->|Feign + Resilience4j| AUTH
    GAME -->|HTTP| AUTH & PROJ
    TASK -->|HTTP| AUTH & PROJ

    GH -->|push events| SYNC
    SYNC -->|raw-commits| KAFKA
    KAFKA -->|raw-commits| SPARK
    SPARK -->|cleaned-commits| KAFKA
    KAFKA -->|cleaned-commits| SENT

    AUTH & PROJ & SYNC & TASK & SENT -->|events| RMQ
    RMQ --> PROJ & SYNC & NOTIF & GAME & YAM

    YAM & SENT --> CHROMA
    YAM & SENT --> LLM
```

The API Gateway routes by path:

| Path | Target |
|---|---|
| `/api/auth/**` | `gitdock-auth`, through Eureka |
| `/api/projects/**` | `gitdock-project`, through Eureka |
| `/api/sync/**` | `gitdock-sync`, through Eureka |
| `/api/notifications/**`, `/ws-notifications/**` | `gitdock-notification` |
| `/api/tasks/**` | `gitdock-task` |
| `/api/badges/**`, `/api/levels/**`, `/api/tags/**`, `/api/xpconfig/**`, `/api/Contributors/**`, `/api/UserBadge/**`, `/api/UserProgress/**`, `/api/Leaderboard/**` | `gitdock-gamification` |
| `/api/yam/**` | `gitdock-yam` |
| `/api/v1/**` (rewritten to `/api/ai/**`) | `gitdock-ai` |

---

## Communication

### Synchronous (HTTP)

Used only when the caller cannot proceed without the answer.

| From | To | How | Why |
|---|---|---|---|
| `gitdock-project` | `gitdock-auth` | Feign client, circuit breaker with fallback, JWT forwarded by an interceptor | Assign a team, look up users |
| `gitdock-gamification` | `gitdock-auth`, `gitdock-project` | HTTP clients, JWT forwarded | User summaries, collaborators grouped by project |
| `gitdock-task` | `gitdock-auth`, `gitdock-project` | Symfony HTTP client behind a logging decorator | Users and project of a task |
| `gitdock-sync` | `gitdock-auth` | Feign client | Stored OAuth token used to call GitHub |

### Asynchronous (RabbitMQ)

Most events go through one **topic exchange**, `gitdock.exchange`, with an
explicit routing key per event. The task service publishes on its own
`task.exchange`.

| Exchange | Routing key | Producer | Consumer | Purpose |
|---|---|---|---|---|
| `gitdock.exchange` | `notification.routing.key` | auth, project, sync | notification | E-mails and in-app notifications |
| `gitdock.exchange` | `sync.repo.init` | project (saga) | sync | Initialise the repository of a new project |
| `gitdock.exchange` | `sync.request` / `sync.result` | project / sync | sync / project | On-demand synchronisation |
| `gitdock.exchange` | `webhook.result` | sync | project | Commits received from a GitHub push |
| `gitdock.exchange` | `enrich.request` / `enrich.result` | project / sync | sync / project | Commit enrichment; results cached in Redis |
| `gitdock.exchange` | `project.commit.saved` | project | YAM, task | Refresh the developer profiles used by RAG; Smart Close |
| `gitdock.exchange` | `collaborator.added.event` | project | YAM, gamification | Profile refresh; gamification bookkeeping |
| `gitdock.exchange` | `sentinel.audit.result` | Sentinel | project | Store each audit verdict |
| `task.exchange` | `task.completed` | task | gamification, YAM | Experience points; profile refresh |
| `user.exchange` | `user.deleted` | auth | — | Account deletion |

### Streaming (Kafka)

| Topic | Producer | Consumer |
|---|---|---|
| `raw-commits` | `gitdock-sync` | Spark job (`gitdock-sentinel/scripts/spark_cleaner.py`) |
| `cleaned-commits` | Spark job | `gitdock-sentinel` (group `gitdock-sentinel-group-v4`) |

Kafka carries the commit stream rather than RabbitMQ because it is a stream to
be replayed and processed in order, not a set of independent business events.
See [Design patterns › Streaming pipeline](Design-Patterns#streaming-pipeline-kafka--spark).

### Real time (to the browser)

| Channel | Server | Used for |
|---|---|---|
| STOMP over WebSocket, endpoint `/ws-notifications`, broker `/topic` | `gitdock-notification` | In-app notifications |
| WebSocket `/api/ws/sentinel` | `gitdock-sentinel` | Audit verdicts on the 3D radar |

---

## Data

Each service owns its store; no service reads another's database.

| Service | Store | Content |
|---|---|---|
| `gitdock-auth` | PostgreSQL | Users, roles, companies, tokens |
| `gitdock-project` | PostgreSQL, Redis | Projects, teams, commits; enrichment cache |
| `gitdock-notification` | PostgreSQL | Notifications |
| `gitdock-gamification` | PostgreSQL, Redis | Experience, levels, badges; leaderboard and progress cache |
| `gitdock-task` | MySQL | Tasks, epics |
| `gitdock-yam` | ChromaDB, MongoDB | Developer-profile embeddings; chat history |
| `gitdock-sentinel` | ChromaDB (its own instance) | Indexed code chunks of audited diffs |
| `gitdock-ai` | PostgreSQL (reads) | Commit data for anomaly detection |
| `AI_Alerte` | MySQL (reads) | Task data for risk prediction |

---

## Main flows

### Project creation (saga)

The project service orchestrates a local transaction, a synchronous call and an
asynchronous request, and compensates if any of them fails.

![Project creation saga](images/sequence-project-saga.png)

### GitHub push

![GitHub webhook sequence](images/sequence-github-webhook.png)

### Commit audit pipeline

```mermaid
sequenceDiagram
    autonumber
    participant GH as GitHub
    participant SY as gitdock-sync
    participant K as Kafka
    participant SP as Spark job
    participant SE as gitdock-sentinel
    participant L as LLM cascade
    participant C as ChromaDB
    participant FE as Frontend (radar)
    participant MQ as RabbitMQ

    GH->>SY: push webhook
    SY->>K: raw-commits
    K->>SP: raw-commits
    SP->>K: cleaned-commits
    K->>SE: cleaned-commits
    SE->>L: audit the diff (Ollama, then Gemini if needed)
    L-->>SE: structured verdict
    SE->>C: index the code chunk
    SE-->>FE: WebSocket broadcast
    SE->>MQ: sentinel.audit.result
```

![Sentinel audit sequence](images/sequence-sentinel-audit.png)

### YAM question

![YAM RAG sequence](images/sequence-yam-rag.png)

### Notifications

![Notification sequence](images/sequence-notifications.png)

### Smart Close

Closing a task from a commit message. The project service saves the commit
and publishes `project.commit.saved`. In the task service, the
`app:smart-close:consume` command (its own container, `task-smart-close`)
receives it; `SmartCloseService` looks for `Fixes #ID` in the message
(`/Fixes\s+#(\d+)/i`) and, if task `ID` belongs to the same project, is
assigned and is not already done or cancelled, closes it through
`TaskService::markAsDone()`. That publishes `task.completed`, which the
gamification service turns into experience points.

![Smart Close sequence](images/sequence-smart-close.png)

---

## Bounded contexts

Each service models one context of the domain. The diagrams below come from the
design phase.

| Context | Service | Model |
|---|---|---|
| Identity and security | `gitdock-auth` | ![](images/context-auth.png) |
| Projects and repositories | `gitdock-project` | ![](images/context-project.png) |
| Tasks and objectives | `gitdock-task` | ![](images/context-task.png) |
| Gamification | `gitdock-gamification` | ![](images/context-gamification.png) |
| Notification | `gitdock-notification` | ![](images/context-notification.png) |
| Decision assistant | `gitdock-yam` | ![](images/context-yam.png) |
| DevSecOps audit | `gitdock-sentinel` | ![](images/context-sentinel.png) |
| Task-risk prediction | `AI_Alerte` | ![](images/context-ai-alert.png) |

---

## Deployment topology

The platform runs on Docker Compose in two stacks: the main stack (every core
service, the databases, RabbitMQ, the YAM vector store, Ollama) and the Sentinel
stack (Kafka, Kafka UI, a dedicated ChromaDB). During development they ran on
two machines joined by a private network — one for the main stack, one with a
GPU for Sentinel and Ollama. Configuration still names them `windows-host` and
`ubuntu-host`; the environment files override both. The
[README](https://github.com/NABIHAyman/gitdock-platform#deployment) gives the
step-by-step deployment.

---

## Known integration issues

Listed honestly, for anyone picking the project up.

- **Gamification commit events.** The gamification service listens for
  `commit.saved.event` and `pr.merged.event`, but no service publishes those
  keys; the project service publishes `project.commit.saved`. Experience points
  therefore come from completed tasks, not yet from commits.
- **Spark job run by hand.** It is a standalone script, not yet a service.
- The development audit in
  [`gitdock-dev-intelligence.txt`](https://github.com/NABIHAyman/gitdock-platform/blob/main/gitdock-dev-intelligence.txt)
  lists the other issues found during integration.

← [What GitDock does](What-GitDock-Does) · Next: **[Design patterns](Design-Patterns)** →
