# Omics Research AI Platform

> AI helps scientists turn omics data into testable ideas.

**Status: proposed project - starter code.** This repository is the starting point for a planned project prepared for a job application. The service runs end to end, but it is not a finished product and claims no users or results.

## What it does

The platform is a web service where researchers upload genomics, proteomics or metabolomics datasets. It runs a large language model that reads the data and proposes testable hypotheses. Results are shown in clear visual panels and can be downloaded as reports. The system is built for secure, multi‑tenant use in regulated labs.

**Problem.** Scientists spend weeks cleaning data and brainstorming ideas, and they lack safe tools to let AI suggest hypotheses.

**Solution.** Provide a secure, multi‑tenant portal that automates data ingestion, runs an LLM with domain fine‑tuning, and returns actionable hypotheses with audit logs.

**Who it is for.** Biomedical researchers and bioinformaticians working with omics data.

## How a request flows

```mermaid
flowchart TD
  S0["1. User logs in and creates project"]
  S0 --> S1
  S1["2. Upload omics files"]
  S1 --> S2
  S2["3. Data validation and storage"]
  S2 --> S3
  S3["4. Select analysis and run LLM"]
  S3 --> S4
  S4["5. View and export results"]
  S4 --> S5
  S5["6. Logging and safety checks"]
```

1. **User logs in and creates project** - The researcher authenticates and opens a new workspace.
2. **Upload omics files** - Files such as CSV, FASTQ, or mzML are sent to the platform.
3. **Data validation and storage** - The system checks format, encrypts the data, and stores it in secure storage.
4. **Select analysis and run LLM** - The user chooses hypothesis generation; the LLM processes the data.
5. **View and export results** - Generated hypotheses appear in a dashboard and can be downloaded.
6. **Logging and safety checks** - All actions are logged and any unsafe output is flagged.

## Architecture

```mermaid
flowchart LR
  U(["User / client"]) --> A["app: FastAPI API + web UI"]
  A --> G["Guardrails"]
  A --> DB[("PostgreSQL + pgvector")]
  A --> L["LLM endpoint (vLLM)"]
  P["Prometheus"] -- scrapes /metrics --> A
  GR["Grafana"] --> P
  A --> ES[("Elasticsearch")]
  K[["Kafka"]] --> A
  A -- traces --> O["OpenTelemetry collector"]
```

More detail, including the request sequence: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Quick start (local, Docker Compose)

```bash
cp .env.example .env        # set LLM_BASE_URL, LLM_API_KEY and LLM_MODEL
make up                     # or: docker compose up -d --build
make seed                   # load the sample documents
curl -s localhost:8000/health
curl -s -X POST localhost:8000/ask -H 'content-type: application/json' -d '{"question": "Explain Omics Research AI Platform in simple words"}'
```

- Web UI: http://localhost:8000  ·  API docs: http://localhost:8000/docs
- Prometheus: http://localhost:9090  ·  Grafana: http://localhost:3000 (admin / the GRAFANA_PASSWORD in .env)

With no LLM configured the API still runs: `/ask` returns the retrieved passages and says the model is not set up.

## Production (Docker Swarm)

```bash
docker swarm init                       # once, on the manager node
export LLM_API_KEY=... POSTGRES_PASSWORD=... GRAFANA_PASSWORD=...
./scripts/deploy-swarm.sh              # creates the secrets and runs: docker stack deploy -c docker-stack.yml omics-research-ai-platform
```

The stack runs 2 API replicas with rolling, start-first updates, keeps passwords in Swarm secrets, and pins the database to a node labelled `db=true`. See [docs/OPERATIONS.md](docs/OPERATIONS.md).

## Repository layout

```
app/                FastAPI service (API, guardrails, retrieval, LLM client, metrics)
app/prompt.txt      system prompt of the assistant
web/index.html      small chat UI served at /
db/init.sql         pgvector schema
ingest/             loads documents into the store
data/               sample documents
eval/               evaluation questions and runner
tests/              unit tests (pytest)
monitoring/         Prometheus config, Grafana datasource and dashboard
docker-compose.yml  local stack
docker-stack.yml    Docker Swarm stack
scripts/            deploy-swarm.sh
.github/workflows/  CI: tests, image build, push to GHCR
docs/               architecture, build plan, operations, security, evaluation
```

## Build plan

- [ ] **1. Initialize repo and CI/CD** - Create a Git repo, set up Jenkins pipelines and Docker Compose for reproducible builds.
- [ ] **2. Provision secure storage** - Deploy encrypted S3 buckets and a PostgreSQL instance with pgvector for vector search; test access controls.
- [ ] **3. Build ingestion pipeline** - Use Python and Apache Airflow to move uploaded files through Kafka queues into the database; verify end‑to‑end flow.
- [ ] **4. Deploy retrieval engine** - Index metadata in Elasticsearch; run sample queries to confirm indexing works.
- [ ] **5. Serve domain‑fine‑tuned LLM** - Run vLLM on NVIDIA Triton, apply LoRA weights via Unsloth; check latency with a test prompt.
- [ ] **6. Create hypothesis workflow** - Orchestrate LLM calls with LangGraph, add guardrails for grounded generation and refusal; unit‑test edge cases.
- [ ] **7. Add observability and isolation** - Instrument services with OpenTelemetry, collect metrics in Prometheus, display dashboards in Grafana; verify tenant isolation.
- [ ] **8. End‑to‑end testing and docs** - Run a full scenario from upload to export; write user guide and API docs.

## Planned tools

Python · Docker · vLLM · Elasticsearch · PostgreSQL · Prometheus · LangGraph

## Risks and checks

- Data privacy breach – run regular security audits and encryption checks.,- Model hallucination – enforce grounded generation and human‑in‑the‑loop review.,- Resource contention between tenants – monitor SLOs and auto‑scale GPU pods.

## Success targets

- Security audit passes with no data leakage findings.,- Expert reviewers rate 80% of generated hypotheses as biologically plausible.,- System uptime measured by Prometheus stays above 99% over a month.

## Try asking

- Explain Omics Research AI Platform in simple words,- How would Omics Research AI Platform work for the organisation, step by step?,- Which tools would you use to build Omics Research AI Platform, and why?,- How would you test that Omics Research AI Platform works well?

## Configuration

| Variable | Purpose | Default |
|---|---|---|
| `LLM_BASE_URL` | OpenAI-compatible endpoint (vLLM, OpenRouter, OpenAI, Azure OpenAI...) | empty = no LLM |
| `LLM_MODEL` | model name | `gpt-4o-mini` |
| `LLM_API_KEY` | API key (in Swarm: the `llm_api_key` secret) | empty |
| `DATABASE_URL` | PostgreSQL with pgvector | in-memory store if empty |
| `STRICT_GROUNDING` | refuse when nothing relevant is retrieved | `true` |
| `DOCS_TOKEN` | token for `POST /documents` | empty = endpoint off |

## Copyright

Copyright (c) 2026 Kayode Okosi. Released under the MIT License (see LICENSE).
