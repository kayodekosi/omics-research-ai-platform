# Architecture - Omics Research AI Platform

## Components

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

- **app** (FastAPI): `/ask`, `/documents`, `/health`, `/metrics` and the web UI. Stateless, so Swarm can run several replicas.
- **Guardrails** (`app/guardrails.py`): input length and prompt-injection checks before the model; grounding and empty-answer checks after it.
- **Retriever** (`app/retrieval.py`): stores passages with a 256-dimension embedding in PostgreSQL + pgvector (or in memory for tests). The built-in hashing embedder needs no external service; swap in a real embedding model for production quality.
- **LLM client** (`app/llm.py`): any OpenAI-compatible chat endpoint, including the optional vLLM service (GPU profile).
- **Monitoring**: Prometheus scrapes `/metrics`; Grafana ships with a dashboard for request rate, latency and refusals.
- **Elasticsearch**: full-text search over the same documents (keyword side of hybrid search).
- **Kafka**: event stream for incoming data; `ingest/` can be extended into a consumer.
- **OpenTelemetry collector**: receives traces from the app.

## Request flow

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

## Request sequence

```mermaid
sequenceDiagram
  participant U as User
  participant A as API
  participant G as Guardrails
  participant R as Retriever (pgvector)
  participant L as LLM
  U->>A: POST /ask {question}
  A->>G: check_input()
  alt unsafe or out of scope
    G-->>A: refuse
    A-->>U: refusal (logged)
  else allowed
    A->>R: search(question, k)
    R-->>A: top-k passages
    A->>L: system prompt + passages + question
    L-->>A: draft answer
    A->>G: check_output()
    A-->>U: answer + sources
  end
```

---
Copyright (c) 2026 Kayode Okosi.
