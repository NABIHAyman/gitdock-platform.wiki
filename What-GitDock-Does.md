# What GitDock does

[Home](Home) › What GitDock does

---

## The problem

A development team's work is spread across repositories. A manager who wants
to know who contributes what, which project is drifting, or who to put on a new
piece of work has to read Git history by hand. Security review of every commit
is even rarer: it happens at best at pull-request time, and at worst never.

GitDock pulls commits from GitHub as they are pushed and turns them into three
things a team can act on: **visibility** (who does what, on which project),
**motivation** (experience points, levels, badges) and **safety** (an automatic
security audit of every diff).

---

## Who uses it

| Role | What they do in GitDock |
|---|---|
| **Developer** | Sees their contributions, progress, experience points and badges; works on their tasks |
| **Tester, consultant** | Take part in projects with a scoped role |
| **Manager** | Creates projects with their team, assigns tasks, reads statistics, asks the YAM assistant who to staff |
| **Workspace owner, company administrator** | Manages the company's collaborators and projects; data is isolated per company |
| **Super administrator** | Gets a cross-company view |

Eight roles exist in the code: `ROLE_USER`, `ROLE_DEVELOPER`, `ROLE_TESTER`,
`ROLE_CONSULTANT`, `ROLE_MANAGER`, `ROLE_WORKSPACE_OWNER`,
`ROLE_COMPANY_ADMIN` and `ROLE_SUPER_ADMIN`.

---

## The workflow, end to end

```mermaid
flowchart TD
    A["1 · Sign-up<br/>activation e-mail · GitHub OAuth · invitations"] --> B
    B["2 · Project creation<br/>project + team in one step (saga)"] --> C
    C["3 · Developers push to GitHub"] --> D
    D["4 · Synchronisation<br/>webhook → normalised commits"] --> E & F
    E["5a · Real-time audit<br/>Kafka → Spark → Sentinel → 3D radar"]
    F["5b · Project data<br/>commits, diffs, KPIs, enrichment"]
    F --> G["6 · Tasks<br/>completion → experience points"]
    G --> H["7 · Insight<br/>YAM chat · anomaly detection · task-risk alerts"]
    E --> H
```

### 1. Sign-up and access — `gitdock-auth`, `gitdock-notification`

A user registers and receives an activation e-mail, or signs in with GitHub
OAuth. A manager can invite collaborators by e-mail. Every request then carries
a JWT that the API Gateway checks before routing it. The notification service
sends the e-mails from Thymeleaf templates (activation, invitation, password
reset).

### 2. Creating a project — `gitdock-project`

A manager creates a project **and** its team in one call. Behind it, a saga:
the project is saved as *pending*, the team is assigned through
`gitdock-auth`, the repository initialisation is requested from
`gitdock-sync`, and only then does the project become *active*. If a step
fails, the saga deletes the pending project and notifies the manager.
See [Architecture › Project creation](Architecture#project-creation-saga).

### 3–4. Synchronising commits — `gitdock-sync`

When a developer pushes, GitHub calls the sync service's webhook. The service
normalises the commits and fans them out: to RabbitMQ, for the project service
to store them and compute statistics, and to Kafka, for the audit pipeline.
Only GitHub is implemented; the sync service and the OAuth flow are both built
around a strategy interface meant to take other platforms.

### 5a. Auditing each commit in real time — `gitdock-sentinel`

The commit stream goes through Kafka and a Spark job that cleans it, then
Sentinel asks a language model to audit each diff for security issues. The
verdict appears live in the interface, on a 3D radar, and is published back to
RabbitMQ. See [AI services › Sentinel](AI-Services#sentinel--real-time-audit-of-commit-diffs).

![Sentinel control center](images/ui-sentinel-control-center.png)
*Sentinel control center: each tile is a commit; the one selected was flagged
for a hard-coded password (here, the intentional test fixture).*

### 5b. Exploring projects — `gitdock-project`

Branches, commits, side-by-side diffs, collaborators and project KPIs.
Commit enrichment is delegated to the sync service over RabbitMQ, and its
results are cached in Redis.

![Commit diff view](images/ui-commit-diff.png)
*Side-by-side diff of a commit (diff2html).*

### 6. Tasks and gamification — `gitdock-task`, `gitdock-gamification`

Managers create tasks and epics with priorities and statuses. When a task is
completed, the task service publishes a `TaskCompletedEvent`; the gamification
service turns it into experience points, updates levels and unlocks badges.
Badges are awarded through interchangeable strategies (experience-based or
manual).

**Smart Close** closes a task straight from a commit message: a commit that
contains `Fixes #24` marks task 24 as done, and the developer earns the task's
experience points. See [Architecture › Smart Close](Architecture#smart-close).

### 7. Insight — `gitdock-yam`, `gitdock-ai`, `AI_Alerte`

- **YAM** answers questions about the team in natural language and proposes
  developers for a need, with a button that creates the project with that team.
- **Anomaly detection** flags unusual commits (off-hours, too many files,
  critical fixes) per project.
- **Task-risk alerts** flag tasks likely to miss their deadline.

![YAM assistant](images/ui-yam-assistant.png)
*YAM proposes a team for "someone who masters Symfony and someone who masters
Vue.js", and offers to create the project with it.*

![Anomaly detection](images/ui-anomaly-detection.png)
*Anomaly detection on a project: two commits flagged, with the reasons.*

---

## Service by service

| Service | Responsibility | Talks to |
|---|---|---|
| `gitdock-gateway` | Single entry point, JWT check, routing, CORS | every service |
| `gitdock-discovery` | Service registry (Eureka) | every Java service, plus task, gamification and YAM |
| `gitdock-auth` | Accounts, JWT, GitHub OAuth, roles, companies, invitations | RabbitMQ → notification |
| `gitdock-project` | Projects, teams, commits, diffs, KPIs, project-creation saga | auth (Feign), RabbitMQ, Redis |
| `gitdock-sync` | GitHub webhooks, commit normalisation, enrichment | RabbitMQ, Kafka |
| `gitdock-notification` | E-mails and real-time notifications (STOMP) | RabbitMQ, frontend |
| `gitdock-task` | Tasks and epics | auth and project (HTTP), RabbitMQ |
| `gitdock-gamification` | Experience points, levels, badges, rankings | auth and project (HTTP), RabbitMQ, Redis |
| `gitdock-yam` | Multi-agent RAG assistant | ChromaDB, MongoDB, RabbitMQ, LLMs |
| `gitdock-sentinel` | Real-time diff audit | Kafka, ChromaDB, RabbitMQ, LLMs, frontend |
| `gitdock-ai` | Anomaly detection | PostgreSQL |
| `AI_Alerte` | Task-risk dashboard | MySQL |

Next: **[Architecture](Architecture)** →
