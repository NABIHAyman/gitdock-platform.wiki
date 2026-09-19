# CI/CD

[Home](Home) › CI/CD

GitHub Actions, one workflow per ecosystem, plus repository-wide security
checks. Workflows live in `.github/workflows/`.

---

## Contents

- [Pipelines](#pipelines)
- [Security](#security)
- [Supply-chain rules](#supply-chain-rules)
- [What blocks a build, and why](#what-blocks-a-build-and-why)
- [Pinned actions](#pinned-actions)
- [Status](#status)

---

## Pipelines

```mermaid
flowchart LR
    PR["push / pull request"] --> F{"path filters"}
    F -->|Java paths| J["Java services<br/>mvn verify + JaCoCo"]
    F -->|Python paths| P["Python services<br/>ruff + pytest"]
    F -->|gamification| D[".NET service<br/>build + test"]
    F -->|task| H["PHP service<br/>composer + PHPStan + PHPUnit"]
    F -->|frontend| W["Frontend<br/>npm ci + build"]
    F -->|images| C["Container images<br/>build + Trivy"]
    PR --> S["Security<br/>Gitleaks + Trivy fs"]
    PR --> Q["CodeQL<br/>4 languages"]
    T["tag v*"] --> PUB["Publish images<br/>amd64 + arm64 → GHCR"]
```

| Workflow | Runs on | What it does |
|---|---|---|
| **Java services** (`java.yml`) | Java paths, manual | Detects the changed services, then for each: Temurin JDK 21, Maven cache, `./mvnw verify` with JaCoCo coverage. PostgreSQL and RabbitMQ service containers back the integration tests. Test and coverage reports are uploaded as artefacts |
| **Python services** (`python.yml`) | Python paths, manual | For each changed service: Ruff, then CPU-only PyTorch, dependencies and pytest **when the service has a test suite** |
| **.NET service** (`dotnet.yml`) | Gamification paths, manual | .NET 9, NuGet cache, restore, Release build, tests |
| **PHP service** (`php.yml`) | Task paths, manual | PHP 8.3 with the `amqp` extension, Composer cache, `composer validate`, install, PHPStan, PHPUnit |
| **Frontend** (`frontend.yml`) | Frontend paths, manual | Node 22, npm cache, `npm ci`, production build |
| **Container images** (`containers.yml`) | Image paths, `v*` tags, manual | **build** job: packages the jar first for Java services, builds the amd64 image, scans it with Trivy. **publish** job, on tags only: amd64 + arm64, SBOM and provenance, push to GHCR. The two development images of the task service are built and scanned, never published |
| **Security** (`security.yml`) | Every push and PR, weekly, manual | Gitleaks over the full history; Trivy over dependencies and infrastructure files |
| **CodeQL** (`codeql.yml`) | Every push and PR, weekly, manual | `security-extended` analysis of Java, Python, C# and JavaScript/TypeScript, without a build step |
| **Dependabot** (`dependabot.yml`) | Weekly | Actions, Maven, pip, NuGet, Composer, npm and Docker base images |

**Only what changed is rebuilt.** Java, Python and image workflows first run a
detection job (`dorny/paths-filter`) and build only the services a change
touches. A change to shared files — the Maven parent POM, the wrapper, the
workflow itself — rebuilds them all. Every workflow can also be started by
hand, which builds everything.

**Common hygiene.** Read-only permissions by default, each job granted only what
it needs (only the publish job may write packages); one run per branch at a
time, pull-request runs cancelled when superseded; `persist-credentials: false`
on every checkout; no `${{ }}` expression inside a `run:` block — values go
through `env:`; a timeout on every job.

---

## Security

| Check | Scope | Result goes to |
|---|---|---|
| **Gitleaks** | Full Git history, on every push and PR | Fails the build |
| **Trivy** (fs) | Dependency manifests and infrastructure files | Code scanning tab |
| **Trivy** (image) | Each built image | Code scanning tab |
| **CodeQL** | Java, Python, C#, JavaScript/TypeScript | Code scanning tab |

The Git history was cleaned of secrets before publication, and Gitleaks keeps
it that way. The repository's `.gitleaks.toml` adds two narrow, documented
exceptions to the default rules: the redaction marker left by the clean-up, and
one intentional test fixture — a fake hard-coded password that Sentinel's test
producers inject so that the audit has something to catch. The fixture
exception applies to that exact value, in those files only.

---

## Supply-chain rules

- **Every action is pinned to a full commit SHA**, never to a tag that can be
  moved. The SHA was resolved from the action's official release tag, and every
  input used was checked against the action's `action.yml` at that commit.
- **Seven-day cooldown.** A release younger than seven days is not adopted:
  that is how long a compromised or broken release usually takes to be noticed.
  The same rule applies to Ruff and to the Composer base image, pinned by
  version and digest. Dependabot enforces it for future updates.
- **Major updates ignored.** Dependabot groups minor and patch updates per
  ecosystem and ignores major ones (Spring Boot 4, .NET 10, Vite 8...), which
  are migrations to plan. jjwt minor updates are ignored too: 0.12 removed the
  parser API that auth and the gateway use.
- **Advisories checked.** The Trivy action and the path-filter action each had a
  published advisory; the pinned versions are the fixed ones.
- **Official package indexes only.** Python images install from PyPI; a
  third-party mirror found in two Dockerfiles was removed.

---

## What blocks a build, and why

| Check | Blocking? | Why |
|---|---|---|
| Builds and tests (Java, .NET, PHP, frontend, images) | **Yes** | The core signal |
| Ruff: syntax errors, invalid comparisons, undefined names (`E9`, `F63`, `F7`, `F82`) | **Yes** | Real bugs |
| Ruff: full default rules and formatting | Advisory | The Python code has not been through a formatting pass yet; findings show as annotations |
| PHPStan | Advisory | Never run on this codebase before; the level still has to be calibrated |
| Trivy | Advisory | The Spring Boot 3.3 dependency set carries known, already-fixed vulnerabilities; blocking would keep the build red until Dependabot's updates are merged |
| Gitleaks | **Yes** | The history is clean and must stay clean |

The advisory checks are meant to become blocking once their backlog is cleared.

---

## Pinned actions

| Action | Version | Pinned commit SHA | Released |
|---|---|---|---|
| `actions/cache` | v6.1.0 | `55cc8345863c7cc4c66a329aec7e433d2d1c52a9` | 2026-06-23 |
| `actions/checkout` | v7.0.1 | `3d3c42e5aac5ba805825da76410c181273ba90b1` | 2026-07-17 |
| `actions/setup-dotnet` | v6.0.0 | `a98b56852c35b8e3190ac28c8c2271da59106c68` | 2026-07-16 |
| `actions/setup-java` | v6.0.1 | `de7274f081f381c8f8158605e0321c36c376e2e6` | 2026-09-09 |
| `actions/setup-node` | v7.0.0 | `820762786026740c76f36085b0efc47a31fe5020` | 2026-07-14 |
| `actions/setup-python` | v7.0.0 | `5fda3b95a4ea91299a34e894583c3862153e4b97` | 2026-07-20 |
| `actions/upload-artifact` | v7.0.1 | `043fb46d1a93c77aae656e7c1c64a875d1fc6a0a` | 2026-04-10 |
| `aquasecurity/trivy-action` | v0.36.0 | `ed142fd0673e97e23eac54620cfb913e5ce36c25` | 2026-04-22 |
| `docker/build-push-action` | v7.3.0 | `53b7df96c91f9c12dcc8a07bcb9ccacbed38856a` | 2026-07-01 |
| `docker/login-action` | v4.6.0 | `dbcb813823bdd20940b903addbd779551569679f` | 2026-07-29 |
| `docker/metadata-action` | v6.2.0 | `dc802804100637a589fabce1cb79ff13a1411302` | 2026-07-02 |
| `docker/setup-buildx-action` | v4.3.0 | `37fe631027851001ddb9b187196cc803df7f5f0e` | 2026-08-17 |
| `docker/setup-qemu-action` | v4.3.0 | `1f40c72289eff860ee54a304f1438e3cff362e0a` | 2026-09-01 |
| `dorny/paths-filter` | v4.0.3 | `ceb8a2b8f2d89434be7ff52d3de7ec3738c5cc9d` | 2026-08-05 |
| `github/codeql-action` | v4.38.0 | `b96794f015dfd88f77b49b1c93e0fa7110f94c63` | 2026-09-09 |
| `gitleaks/gitleaks-action` | v3.0.0 | `e0c47f4f8be36e29cdc102c57e68cb5cbf0e8d1e` | 2026-05-30 |
| `shivammathur/setup-php` | 2.37.2 | `f3e473d116dcccaddc5834248c87452386958240` | 2026-06-08 |

---

## Status

All eight workflows pass on `main`. Their first runs surfaced problems a static
read could not, fixed since:

- tests still written against removed classes (`EmailSenderService` in auth,
  `JwtService` in project) or an old route prefix (`/api/ai` in YAM);
- a Symfony `bin/console` excluded by the .NET `[Bb]in/` ignore rule, and a
  missing default `.env`;
- a component import whose case only Windows tolerated;
- unpinned Python dependencies that had moved on (pydantic-ai dropped
  `GeminiModel`, now `GoogleModel`; pymongo 4.9 broke motor 3.4);
- test databases and settings the CI had not provided yet.

← [AI services](AI-Services) · Back to **[Home](Home)**
