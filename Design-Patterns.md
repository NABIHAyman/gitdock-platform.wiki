# Design patterns

[Home](Home) › Design patterns

Every pattern on this page is in the code. Each entry says **what** it is,
**where** it lives, and **why** it was chosen over the simpler alternative.
Paths are relative to `backend/gitdock-backend/`.

---

## Contents

**Architecture** — [Microservices by bounded context](#microservices-by-bounded-context) ·
[Database per service](#database-per-service) · [API Gateway](#api-gateway) ·
[Service discovery](#service-discovery) · [Event-driven messaging](#event-driven-messaging) ·
[Saga orchestration](#saga-orchestration) · [Circuit breaker and fallback](#circuit-breaker-and-fallback) ·
[Streaming pipeline](#streaming-pipeline-kafka--spark)

**Integration** — [Token propagation](#token-propagation) ·
[DTOs and mappers](#dtos-and-mappers) · [Real-time push](#real-time-push)

**Code level** — [Strategy and factory](#strategy-and-factory) ·
[Decorator](#decorator) · [Repository](#repository) · [Cache-aside](#cache-aside)

**AI** — [RAG](#retrieval-augmented-generation-rag) ·
[Semantic router and specialised agents](#semantic-router-and-specialised-agents) ·
[Structured output: the model reads, the code decides](#structured-output-the-model-reads-the-code-decides) ·
[LLM cascade, local first](#llm-cascade-local-first)

---

## Architecture

### Microservices by bounded context

**What.** Twelve services, each owning one context of the domain: identity,
projects, synchronisation, tasks, gamification, notification, and four AI
services. The contexts were modelled first (Domain-Driven Design), then turned
into services — see [Architecture › Bounded contexts](Architecture#bounded-contexts).

**Why.** The first plan was a Spring Boot monolith. During design, the team
moved to polyglot microservices to meet scalability and decoupling
requirements — a decision argued and validated with the project supervisor.
It also lets the AI parts use Python while the core stays on the JVM, and
splitting by context rather than by technical layer let each team member own a
service end to end.

**Cost, accepted.** Four languages, two message brokers and distributed
failure modes — the price of the patterns below.

### Database per service

**What.** No service reads another's tables. PostgreSQL for identity, projects,
notifications and gamification; MySQL for tasks; MongoDB for chat history;
ChromaDB for vectors; Redis for caches. See [Architecture › Data](Architecture#data).

**Why.** Shared tables would couple the services' release cycles and schemas.
Each store is also chosen for its job: relational for transactional data, a
document store for free-form chat history, a vector store for similarity search.

### API Gateway

**What.** `gitdock-gateway` (Spring Cloud Gateway) is the single entry point:
it routes by path, checks the JWT once (`security/JwtUtil.java`), applies CORS,
and rewrites paths where a service's API does not match the public one
(`/api/v1/**` → `/api/ai/**`).

**Why.** Without it, the frontend would know every service's address and each
service would validate tokens and CORS on its own.

![API Gateway pattern](images/pattern-api-gateway.png)

### Service discovery

**What.** `gitdock-discovery` runs a Eureka server. Services register under a
logical name, and the gateway routes to `lb://GITDOCK-AUTH` rather than to an
address. Registration is **polyglot**: the Java services use Spring Cloud, the
.NET service uses Steeltoe, YAM uses `py_eureka_client`, and the Symfony service
registers itself through Eureka's REST API
(`gitdock-task/src/Service/EurekaClient.php`, `src/Command/EurekaRegisterCommand.php`).

**Why.** Addresses change between a developer's machine, Docker and the
two-machine setup; logical names do not.

### Event-driven messaging

**What.** Business events travel on RabbitMQ through a **topic exchange**
(`gitdock.exchange`) with one routing key per event — `sync.request`,
`webhook.result`, `project.commit.saved`, `sentinel.audit.result`… Producers do
not know their consumers. The full map is in
[Architecture › Communication](Architecture#asynchronous-rabbitmq).

**Why.** A commit or a completed task interests several services
(notification, gamification, YAM). Publishing an event once and letting each
service subscribe keeps the producer ignorant of who reacts, and a consumer
that is down catches up when it restarts instead of failing the producer.

### Saga orchestration

**What.** Creating a project spans three services: the project row, the team
(in `gitdock-auth`) and the repository initialisation (in `gitdock-sync`).
`ProjectSagaOrchestrator` (`gitdock-project/.../service/UsesCases/`) runs the
steps in order: a local transaction saves the project as `PENDING`, a
synchronous call assigns the team, an asynchronous event (`sync.repo.init`)
starts the repository setup, and the project becomes `ACTIVE`. If a step fails,
the orchestrator **compensates**: it deletes the pending project, notifies the
manager, and raises `SagaExecutionException`. If the compensation itself fails,
it logs a critical alert for manual action.

**Why.** A distributed transaction (two-phase commit) is not available across
PostgreSQL, another service and a message broker. A saga trades atomicity for
explicit compensation. Orchestration — one class driving the steps — was chosen
over choreography because the steps have a strict order and a single place to
read the whole flow is easier to reason about.
See [Architecture › Project creation](Architecture#project-creation-saga).

### Circuit breaker and fallback

**What.** The project service's calls to `gitdock-auth` are guarded by a
Resilience4j circuit breaker (`@CircuitBreaker(name = "authService",
fallbackMethod = …)` in `ProjectServiceImpl.java`), and the Feign client
declares a fallback (`AuthServiceClient` → `AuthFallback`).

**Why.** Without it, a slow or failing auth service would block the project
service's threads until it failed too. The breaker opens after repeated
failures and answers from the fallback immediately, so the failure stays
contained.

### Streaming pipeline (Kafka + Spark)

**What.** Commits flow `gitdock-sync` → Kafka `raw-commits` → a Spark
Structured Streaming job (`gitdock-sentinel/scripts/spark_cleaner.py`) →
`cleaned-commits` → `gitdock-sentinel`.

**Why Kafka and not RabbitMQ here.** The commit stream is a high-volume,
ordered flow rather than a set of independent business events. Kafka keeps it
as a log that consumers read at their own pace; RabbitMQ removes a message
once it is consumed.

**Why a cleaning stage.** The Spark job drops what is not worth an LLM call —
empty or near-empty diffs (10 characters or fewer), very large diffs
(15,000 characters or more) and commits authored by bots (`[bot]`) — so the
most expensive step only sees useful input. It is still a standalone script,
not yet packaged as a service.

---

## Integration

### Token propagation

**What.** When a service calls another on behalf of a user, it forwards the
user's JWT: a Feign `RequestInterceptor` in the project service
(`config/FeignClientInterceptor.java`), explicit header forwarding in the
gamification and task services.

**Why.** The downstream service then applies the same authorisation as for a
direct call, instead of trusting the caller blindly.

### DTOs and mappers

**What.** Services exchange DTOs, never entities, and convert them in dedicated
mappers (`TaskMapper` in the task service, `Mappers/` in the gamification
service, the normalised `GithubCommitResponseDTO` in the sync service).

**Why.** It is the anti-corruption layer between contexts: GitHub's payload
format, or another service's model, can change without leaking into the
domain.

### Real-time push

**What.** Two channels to the browser: STOMP over WebSocket in the notification
service (endpoint `/ws-notifications`, broker `/topic`) and a plain WebSocket in
Sentinel (`/api/ws/sentinel`) that streams audit verdicts to the 3D radar.

**Why.** Polling would either lag or hammer the API. STOMP adds topics and
subscriptions for user notifications; Sentinel's broadcast needs neither, so a
plain WebSocket is enough.

---

## Code level

### Strategy and factory

**What.** Three places where the behaviour varies by case, each with an
interface, its implementations and a factory that picks one:

| Where | Interface | Implementations | Factory |
|---|---|---|---|
| Git platform sync (`gitdock-sync`) | `IGitPlatformSyncStrategy` | `GithubSyncStrategyImpl` | `GitPlatformSyncFactory` |
| OAuth sign-in (`gitdock-auth`) | `IOAuthStrategy` | `GithubOAuthStrategyImpl` | `OAuthStrategyFactory` |
| Badge awarding (`gitdock-gamification`) | `IBadgeStrategy` | `XpBadgeStrategy`, `ManualBadgeStrategy` | `BadgeStrategyFactory` |

The task service also builds tasks through a `TaskFactory`.

**Why.** Adding GitLab or Bitbucket, or a new kind of badge, means adding a
class, not editing a `switch` scattered across the code. GitHub is the only
platform implemented today; the seam for the others is there.

### Decorator

**What.** In the task service, `AuthClientDecorator` and
`ProjectClientDecorator` wrap the HTTP clients behind the same interfaces
(`AuthClientInterface`, `ProjectClientInterface`) and add logging and error
handling around every call.

**Why.** The clients stay focused on HTTP, and the cross-cutting concern is
added without touching them — or their callers, which only see the interface.

### Repository

**What.** The gamification service accesses its data through repository
interfaces (`IBadgeRepository`, `ILevelRepository`, `IUserProgressRepository`…);
the Spring services use Spring Data repositories.

**Why.** Business code depends on an interface, not on EF Core or JPA, which
keeps it testable and the persistence replaceable.

### Cache-aside

**What.** The gamification service caches leaderboards and user progress in
Redis (`IDistributedCache` in `LeaderboardController`, `UserProgressService`);
the project service keeps commit-enrichment results in Redis
(`EnrichmentResultListener`).

**Why.** Leaderboards are read far more often than they change, and are costly
to compute; enrichment results arrive asynchronously and must be available
when the next request comes in.

---

## AI

The four AI services are described in [AI services](AI-Services). These are the
patterns they rely on.

### Retrieval-augmented generation (RAG)

**What.** YAM embeds each developer's profile with SentenceTransformers and
stores it in ChromaDB (`src/rag/chroma_service.py`: `upsert_developer`,
`search_developers`). A question is embedded the same way; the closest profiles
are retrieved and given to the language model as context. Profiles are refreshed
from events (`project.commit.saved`, `collaborator.added.event`,
`task.completed`).

**Why.** A language model knows nothing about this team. Retrieval grounds its
answer in actual profiles, and keeping them fresh from events avoids a
nightly re-indexing job.

### Semantic router and specialised agents

**What.** YAM first asks a model to classify the question into one of three
intents — `team_builder`, `analytics`, `general_chat`
(`src/schemas/chat_schemas.py`) — then hands it to an agent built for that
intent, each with its own prompt and context (`src/routes/chat.py`).

**Why.** One generic prompt handling staffing, statistics and small talk would
be long, fragile and hard to test. Routing first keeps each agent's prompt
short and focused.

### Structured output: the model reads, the code decides

**What.** Model outputs are constrained to typed schemas (Pydantic, through
Pydantic-AI): the router must answer with one of the three `Literal` intents,
the team builder with a `TeamRecommendation`. The code then branches on the
typed value.

**Why.** Free text would have to be parsed and could say anything. A schema
turns the model's answer into data the code can validate before acting on it.
The model reads and classifies; routing, persistence and side effects stay in
deterministic code.

### LLM cascade, local first

**What.** YAM and Sentinel build an ordered list of models
(`src/llm/llm_factory.py`): Ollama first — "always first" in the code — and
Gemini only as a fallback, if a key is configured. `execute_with_cascade` tries
them in order until one answers.

**Why.** A local model keeps the data on the machine and costs nothing per
call; the cloud model is there for when the local one fails, not by default.
It is the chain-of-responsibility pattern applied to model providers.

← [Architecture](Architecture) · Next: **[AI services](AI-Services)** →
