# EvalHub — Technical Overview

Focuses on what the system is, how it's built, and how pieces connect. Skip to "Data Model" if you already know the use-case.*

---

## What EvalHub Is

EvalHub is a **Kubernetes-native LLM evaluation orchestration platform** built by Red Hat and shipped as part of OpenShift AI (RHOAI). Its job is to let data scientists and platform engineers run reproducible, structured evaluations of language models against standard benchmarks and custom datasets — without knowing the internals of any particular evaluation framework (lm-evaluation-harness, RAGAS, DeepEval, Garak, etc.).

Key design goals:
- **Framework-agnostic**: abstract over many eval frameworks via an adapter SDK.
- **Tenant-isolated**: each namespace/tenant sees only its own jobs.
- **Traceable**: results stored persistently, comparable over time (MLflow integration).
- **CI-friendly**: CLI + REST API for automation.

---

## Repository Map

| Repo | Language | Role |
|---|---|---|
| `eval-hub/eval-hub` | Go | Core API server, orchestration, persistence |
| `eval-hub/eval-hub-sdk` | Python | Adapter SDK + Python REST client |
| `trustyai-explainability/trustyai-service-operator` | Go | Kubernetes operator managing EvalHub lifecycle |

### `eval-hub/eval-hub` — the API Server

The central Go binary (`cmd/eval_hub`). Written in Go with `net/http`, `slog`, SQLite/PostgreSQL, and Prometheus. Three other binaries share the repo:

- `cmd/eval_runtime_sidecar` — runs inside every evaluation job pod as a sidecar; handles authenticated HTTP forwarding back to the API server and OCI artifact publishing.
- `cmd/eval_runtime_init` — init container logic for job pod startup (e.g. git clone test data).
- `cmd/evalhub_mcp` — an MCP server exposing EvalHub resources and tools to AI agents.

Internal package layout:

```
internal/eval_hub/
  abstractions/       # Storage and Runtime interfaces
  handlers/           # HTTP handler implementations
  storage/sql/        # SQLite + PostgreSQL backends
  runtimes/           # local and k8s job runners
  config/             # Viper-based config loading
  executioncontext/   # Per-request context (tenant, user, logger)
  evalcards/          # OCI publishing of EvalCard artifacts
  metrics/            # Prometheus instrumentation

pkg/api/              # Shared request/response types (CollectionResource, EvaluationJobResource, …)
pkg/evalhubclient/    # Go REST client
pkg/mlflowclient/     # MLflow REST client
pkg/ociclient/        # OCI registry client
```

### `eval-hub/eval-hub-sdk` — the Python SDK

Three sub-packages:
- `evalhub.adapter` — base class `FrameworkAdapter` with one method to implement: `run_benchmark_job(config: JobSpec, callbacks: JobCallbacks) -> JobResults`. Framework authors subclass this, implement evaluation logic, and register via YAML.
- `evalhub.client` — REST client for submitting jobs and polling results.
- `evalhub.models` — shared data structures (`JobSpec`, `JobResults`, `EvalCardMetadata`, `EnvironmentCardMetadata`).

The adapter runs inside a Kubernetes pod alongside the sidecar container. The sidecar handles all authenticated outbound communication so the adapter code stays framework-focused.

### `trustyai-service-operator` — the Kubernetes Operator

Manages four services: TrustyAI Service, FMS-Guardrails, LM-Eval, and EvalHub. For EvalHub specifically it:
- Deploys and configures the API server as a Kubernetes Deployment.
- Provisions secrets (DB credentials, OCI registry tokens, MLflow URL).
- Manages the EvalHub `CustomResource` lifecycle.
- Integrates with kube-rbac-proxy to enforce authentication (the operator wires the proxy in front of EvalHub; the proxy injects `X-Tenant` and `X-User` headers that EvalHub trusts).

---

## Data Model

The core entities stored in the EvalHub database:

### Provider

Represents an evaluation backend. System providers are loaded from `config/providers/*.yaml` at startup (lm-evaluation-harness, LightEval, RAGAS, Garak, GuideLLM, MTEB). Tenant-scoped providers can also be registered at runtime.

Key fields: `id`, `name`, `description`, scope (`system` or `tenant`), connection info.

### Collection

A named, reusable group of benchmarks with shared pass criteria. Think of it as a test suite definition. Collections are the primary way to express "evaluate this model on reasoning" or "evaluate for safety."

```
CollectionConfig:
  name, description, category, tags
  pass_criteria:
    threshold: float  # weighted-average pass score
  benchmarks: []CollectionBenchmarkConfig
    - id            # benchmark ID within the provider
      provider_id   # which framework runs this
      weight        # contribution to collection score
      primary_score.metric
      pass_criteria.threshold
      parameters    # provider-specific (num_fewshot, apply_chat_template, …)
```

System collections ship in `config/collections/*.yaml` (reasoning-v1, safety-and-fairness-v1, coding-v1, leaderboard-v2, etc.) and are loaded at startup. Tenants can create their own.

### EvaluationJob

The runtime entity created when a user submits an evaluation. Maps N benchmarks (usually from a collection) to a target model.

Key fields:
- `model` — model endpoint URL or identifier
- `benchmarks[]` — resolved from collection or specified directly
- `status` — lifecycle state machine: `pending → running → completed/failed/cancelled`
- `results[]` — per-benchmark metric scores once complete
- `overall_state`, `pass` — aggregated result
- `eval_card_ref` — OCI artifact reference to the published EvalCard

### EvalCard

An EvalCard is a **self-contained disclosure artifact** generated per completed evaluation job and published to an OCI registry. The name is EvalHub-specific but the concept is borrowed from the broader ML community's **Model Card** convention (introduced by Google, widely adopted on Hugging Face) — a structured document attached to an AI artifact that records what it is, how it was produced, and under what conditions. EvalHub applies this idea to an evaluation run rather than a model.

**Purpose**: reproducibility and transparency. An EvalCard lets anyone — including stakeholders with no access to your infrastructure — understand exactly what conditions produced a benchmark score and reproduce or audit the run. It bridges the gap between "this model scores 0.82 on RAG eval" and "this model, served with vLLM 0.4.1 on an A100, scored 0.82 on RAG eval run #14 using these exact benchmark parameters."

**Contents** (from `pkg/cards/evaluation_card.go`):

- **`EvalCardMetadata`** — what was evaluated: task types (QA, summarization, reasoning), languages, capabilities tested, benchmark IDs and versions
- **`EnvironmentCardMetadata`** — the environment: hardware (GPU type, memory), software (framework and version), model identity (name, quantization, serving config), and the EvalHub job ID for traceability

The EvalCard is generated by the SDK adapter at job completion (which knows the eval details) and pushed to the OCI registry by the sidecar (which knows the infrastructure context). The job record stores the resulting OCI reference as `eval_card_ref`.

**EvalCard vs MLflow run**: they store overlapping information but serve different purposes:

| | EvalCard | MLflow run |
| --- | --- | --- |
| Format | Self-contained document (OCI artifact) | Rows in a queryable database |
| Queryable? | No — fetch by exact OCI reference only | Yes — filter, sort, compare across runs |
| Primary consumer | Anyone auditing or reproducing a result | Engineers doing trend analysis |
| Travels with the model? | Yes — an OCI artifact attachable anywhere | No — lives inside the MLflow service |
| Environment detail | Rich — hardware, software, serving config | Minimal (what you explicitly log) |
| Lifetime | Permanent — immutable content-addressed blob | As long as the MLflow service runs |

MLflow answers "which run was best?"; the EvalCard of that run answers "exactly what did that run consist of?"

**Current limitation**: OCI registries are not queryable. There is no "list all EvalCards for collection X" API — you must know the exact OCI reference to fetch a card. This is why the Gallery design avoids relying on OCI for example results and reads scores from postgres instead (see the Gallery design doc).

### OCI Registry

OCI stands for **Open Container Initiative**, the body that standardizes container formats and runtimes. An OCI registry is originally a container image registry — the kind of service Docker Hub, Quay.io, or an OpenShift internal registry provides.

The OCI specification has since been extended to store **arbitrary artifacts**, not just container images. The manifest format is generic enough to reference any blob. This makes OCI registries a general-purpose artifact store for Helm charts, ML model weights, WebAssembly modules, or structured documents like EvalCards.

EvalHub uses an OCI registry for EvalCards because:

- It is already part of any Kubernetes/OpenShift deployment — no new infrastructure
- Access control reuses existing registry credentials and RBAC
- References are content-addressable and immutable — a given OCI ref always points to the exact same bytes
- The sidecar already has OCI client code (`pkg/ociclient`) for authentication and push

The tradeoff: optimized for immutable storage and distribution, not for querying or listing by metadata.

---

## Request Flow (Evaluation Job Lifecycle)

```
User (CLI/SDK/REST)
  └─ POST /api/v1/evaluations/jobs
       │  body: {model, benchmarks[] or collection_id}
       ▼
  eval-hub API server
    1. Validates request, resolves collection → benchmark list
    2. Creates EvaluationJobResource in DB (state: pending)
    3. Creates MLflow experiment run (if configured)
    4. Delegates to Runtime.RunEvaluationJob(job)
       │
       ├── [local runtime] → spawns subprocess per benchmark
       │
       └── [k8s runtime]  → creates Kubernetes Job + ConfigMap
                              per benchmark
                                │
                                ▼
                         Job Pod (adapter container + sidecar)
                           1. Init container clones test data (if git ref)
                           2. Adapter calls FrameworkAdapter.run_benchmark_job()
                           3. Adapter calls callbacks.report_status() → sidecar
                           4. Sidecar forwards to eval-hub: PATCH /evaluations/jobs/{id}
                           5. On completion, sidecar pushes EvalCard to OCI registry
    5. eval-hub aggregates benchmark results → overall_state
    6. MLflow run updated with final metrics
```

User polls `GET /api/v1/evaluations/jobs/{id}` or uses `--wait` flag.

---

## Authentication & Multi-tenancy

In cluster mode, kube-rbac-proxy sits in front of EvalHub. It authenticates the token and forwards two headers:
- `X-Tenant`: the Kubernetes namespace (tenant boundary)
- `X-User`: the authenticated identity

EvalHub enforces tenant isolation at the storage layer: all queries are scoped to `(tenant, owner)`. System-scope resources (providers, collections) are readable by all tenants.

In local/dev mode (`--local` flag), these headers are not required.

---

## Persistence

Single `Storage` interface with SQLite (development) and PostgreSQL (production) backends. The main stored types are `EvaluationJob`, `Collection`, and `Provider`. System resources (built-in providers and collections) are loaded from YAML at startup via `LoadSystemResources`, which upserts them idempotently.

---

## What Defines an Evaluation

A single benchmark run is fully specified by four things:

| Input | Where it comes from |
| --- | --- |
| **`provider_id`** | Which framework executes it (e.g., `lm_evaluation_harness`, `lighteval`, `ragas`) |
| **`benchmark_id`** | The named benchmark within that provider (e.g., `gsm8k_platinum_cot_llama`, `leaderboard_mmlu_pro`) |
| **`parameters`** | Provider-specific config: `num_fewshot`, `apply_chat_template`, `pass_at_k`, `num_samples`, etc. |
| **`model`** | The model endpoint URL or identifier — supplied at job submission time, not on the collection |

The **dataset is implicit in the benchmark ID**, not a separate runtime input. Within `lm_evaluation_harness`, `gsm8k` always fetches the GSM8K dataset from HuggingFace — the framework hardcodes that mapping. You don't pass a dataset to EvalHub; you name a benchmark and the provider knows where its data lives.

An optional `test_data_ref` (git ref + path) can override the default data version for reproducibility — the init container clones it at job start. Without it, the provider uses its built-in data source.

So: **`provider + benchmark_id + parameters`** fully defines the evaluation logic and dataset. The model is the only runtime variable.

---

## MLflow Integration

MLflow is an open-source ML experiment tracking platform. Its core capability is logging *runs*: for each run you record input parameters, output metrics, and artifacts, then query and compare them over time via a web UI or API.

EvalHub uses MLflow as its **long-term results store**, distinct from postgres:

| Layer | What it stores | Lifetime |
| --- | --- | --- |
| **Postgres** | Job state, status events, per-benchmark scores | Transient — current job records |
| **MLflow** | Metrics per completed job, queryable by experiment/model | Persistent — historical trend data |

Integration flow:

1. On job submission, EvalHub creates an MLflow experiment run (if MLflow is configured).
2. On job completion, final per-benchmark metrics are logged to that MLflow run.
3. Results are then queryable in MLflow: "how has this model's reasoning score trended across the last 10 evals?"

EvalHub has a dedicated `pkg/mlflowclient` package (experiments, runs, artifacts, workspaces). MLflow is **optional** — deployments without it work normally; metrics are still available in postgres on the job record, just without the historical trend layer.

This layering is intentional: postgres is authoritative for current job state; MLflow is additive for analytics. Features that need only current scores (e.g., Gallery example results) should read from postgres, not MLflow, to avoid a hard dependency on an optional component.

---

## Observability

- **Prometheus** metrics on a dedicated port (default 8081), not exposed outside the cluster.
- **OpenTelemetry** tracing (optional, configured via `OTEL_*` env vars).
- **slog** structured logging with per-request fields (request ID, tenant, user).
- **MLflow** experiment tracking: each eval job maps to an MLflow run with metrics logged at completion (optional — see MLflow Integration above).

---

## Inputs and Outputs Summary

| Direction | What |
|---|---|
| **In: user → API** | Model endpoint URL, benchmark/collection selection, optional parameters |
| **In: system startup** | YAML-defined providers and collections from `config/` |
| **In: job pod → API** | Status events, per-benchmark metric results (via sidecar) |
| **Out: API → user** | Job status, per-benchmark scores, pass/fail, overall state |
| **Out: OCI registry** | EvalCard artifact per completed job |
| **Out: MLflow** | Experiment run with metrics for trend analysis |

---

## Key Technology Choices

| Concern | Choice | Notes |
|---|---|---|
| Language | Go (server), Python (SDK/adapters) | Standard for K8s-native services |
| Storage | SQLite / PostgreSQL | SQLite for dev, Postgres for prod |
| Job execution | Kubernetes Jobs | Tenant-isolated, restartable |
| Artifact storage | OCI registry | EvalCards as OCI artifacts |
| Experiment tracking | MLflow | Separate service, optional |
| Auth | kube-rbac-proxy | Operator wires it; EvalHub trusts headers |
| Config | Viper + YAML | Hot-reloading via file watcher |
