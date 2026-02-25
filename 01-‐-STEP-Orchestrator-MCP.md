This page describes the STEP Orchestrator architecture using the **C4 model** (Context, Container, Component) and a key end-to-end runtime flow.

STEP Orchestrator is a **SaaS-first MCP Server for Stibo Systems STEP REST API v2**, designed to operate STEP environments safely at scale with:
* Diagnostics
* Intelligent Monitoring (EP/OEP/IEP)
* Governance & Policy Gates
* Risk-Based Automation
* Change Automation (Plan/Apply/Verify/Rollback best-effort)
* Auditability and Idempotency

Core workflow enforced:

**PLAN → POLICY → APPLY → VERIFY → AUDIT**

## C4 Level 1 - System Context

```mermaid
flowchart LR
  A["Human / Automation / LLM Agent"] -->|"MCP over STDIO<br/>tools/list, tools/call"| B["STEP Orchestrator<br/>MCP Server"]
  B -->|"HTTPS<br/>STEP REST API v2<br/>context + workspace + auth"| C["Stibo Systems STEP<br/>(SaaS Tenant)"]
```
### Notes
* In SaaS environments, infrastructure-level health endpoints are not typically exposed via REST.
* STEP Orchestrator focuses on **workload and operational signals** plus request-level telemetry.


## C4 Level 2 - Container Diagram

```mermaid
flowchart TB
  subgraph ClientSide["External"]
    U["MCP Client<br/>(LLM / CLI / Automation)"]
  end

  subgraph Orchestrator["STEP Orchestrator (MCP Server)"]
    MCP["MCP Server (STDIO)<br/>tools/list, tools/call"]
    GOV["Governance & Policy Engine<br/>PLAN→POLICY gate<br/>Risk-Based Automation (RFC-003)"]
    MON["Monitoring Engine (RFC-001/002)<br/>EP/OEP/IEP collectors<br/>Health Score + Trends<br/>Auto-throttle"]
    CHG["Change Orchestrator<br/>plan/apply/verify/rollback"]
    REST["STEP REST API v2 Client<br/>auth + context/workspace<br/>retry/backoff + QPS"]
    PERS["Persistence<br/>file (JSON/JSONL) or SQLite<br/>plans/executions/audit/snapshots"]
  end

  subgraph STEP["STEP SaaS Tenant"]
    API["STEP REST API v2"]
  end

  U -->|"MCP over STDIO"| MCP

  MCP --> GOV
  MCP --> MON
  MCP --> CHG

  GOV --> CHG
  MON --> GOV
  MON --> REST
  CHG --> REST

  GOV --> PERS
  MON --> PERS
  CHG --> PERS

  REST -->|"HTTPS"| API
```

### Notes
* The **REST Client** enforces context (required) and workspace (default Main) on every request.
* Retry / backoff (428 / 5xx) and rate limit (QPS control) are centralized in the REST client.
* Monitoring is workload-focused (queues, endpoint status, background process) and drives **governance gates** and **auto-throttle**.

## C4 Level 3 - Component Diagram (Inside STEP Orhcestrator)

```mermaid
flowchart TB
  subgraph MCPServer["MCP Server"]
    REG["Tool Registry"]
    DISPATCH["Tool Dispatcher"]
    PROTO["Protocol Adapter<br/>(JSONL STDIO)"]
    PROTO --> DISPATCH
    REG --> DISPATCH
  end

  subgraph Monitoring["Monitoring Engine (RFC-001/002)"]
    EPC["EP Collector<br/>/event-processors/*"]
    OEPC["OEP Collector<br/>/outbound-integration-endpoints/*"]
    IEPC["IEP Collector<br/>/inbound-integration-endpoints/*"]
    STORE["Snapshot Store<br/>(file/SQLite)"]
    BASE["Baseline Analyzer<br/>(adaptive thresholds)"]
    SCORE["Scoring Engine<br/>(endpoint + aggregate)"]
    THROTTLE["Auto-Throttle Controller<br/>(dynamic QPS)"]
    EPC --> STORE
    OEPC --> STORE
    IEPC --> STORE
    STORE --> BASE
    STORE --> SCORE
    BASE --> SCORE
    SCORE --> THROTTLE
  end

  subgraph Governance["Governance Engine (RFC-003)"]
    POLICY["Policy Evaluator<br/>(allow/deny, default deny DELETE)"]
    RISK["Risk Classifier<br/>(volume/type/scope/concurrency)"]
    MATRIX["Risk × Health Matrix<br/>(allow/throttle/override/block)"]
    EXPLAIN["Decision Explainer<br/>(reasons + recommendations)"]
    POLICY --> MATRIX
    RISK --> MATRIX
    MATRIX --> EXPLAIN
  end

  subgraph Change["Change Orchestrator"]
    PLAN["Plan Builder<br/>(sealed plan + hash)"]
    EXEC["Executor<br/>(chunking + idempotency + retries)"]
    VERIFY["Verifier<br/>(sample/full)"]
    ROLLBACK["Rollback Engine<br/>(best-effort)"]
    AUDIT["Audit Writer<br/>(JSONL)"]
    PLAN --> EXEC
    EXEC --> VERIFY
    EXEC --> AUDIT
    VERIFY --> AUDIT
    ROLLBACK --> AUDIT
  end

  subgraph StepClient["STEP REST Client"]
    AUTH["Auth Middleware<br/>(Bearer/Basic)"]
    INJECT["Context/Workspace Injector"]
    RETRY["Retry/Backoff Middleware"]
    METRICS["Metrics Collector"]
    LIMIT["Rate Limiter<br/>(dynamic)"]
  end

  DISPATCH --> Monitoring
  DISPATCH --> Governance
  DISPATCH --> Change

  Monitoring --> Governance
  Governance --> Change

  Monitoring --> StepClient
  Change --> StepClient

  THROTTLE --> LIMIT

  StepClient -->|"HTTPS"| STEPAPI["STEP REST API v2"]
```
### Notes
* Monitoring produces a **HealthScore (0 - 100)** and **state (Greeen / Yellow / Red)**.
* Governance combines **RiskLevel* with **HealthState** to decide execution mode.
* Auto-throttle adjusts QPS dynamically based on the current health state.

## Runtime Flow - PLAN → POLICY → APPLY → VERIFY → AUDIT

```mermaid
sequenceDiagram
  autonumber
  participant C as MCP Client
  participant S as STEP Orchestrator
  participant M as Monitoring Engine
  participant G as Governance Engine
  participant R as STEP REST Client
  participant P as Persistence (file/SQLite)
  participant API as STEP REST API v2

  C->>S: "change.plan(ChangeSpec)"
  S->>P: "store Plan (sealed + hash)"
  S-->>C: "planId"

  C->>S: "governance.check_policy(planId)"
  S->>M: "health_summary(window=15m)"
  M->>P: "read snapshots + baseline"
  M-->>S: "HealthScore + State + issues"
  S->>G: "evaluate(planId, HealthScore)"
  G-->>S: "Decision (allow/throttle/block) + reasons"
  S-->>C: "PolicyResult"

  C->>S: "change.apply(planId)"
  S->>G: "re-check policy + execution mode"

  alt Blocked
    S-->>C: "error (blocked + explanation)"
  else Allowed
    loop For each chunk
      S->>R: "invoke operation(s) with idempotency"
      R->>API: "HTTPS request(s) (context/workspace)"
      API-->>R: "response(s)"
      R-->>S: "results + metrics (429/5xx, latency)"
      S->>P: "persist execution progress + audit event"
      S->>M: "update monitoring snapshots (optional)"
    end
    S-->>C: "executionId"
  end

  C->>S: "change.verify(executionId, sample|full)"
  S->>R: "GET/search checks"
  R->>API: "HTTPS verification calls"
  API-->>R: "verification responses"
  R-->>S: "verification results"
  S->>P: "store verify results + audit"
  S-->>C: "verify status"
```
### Notes
* Writes are never executed without a passing policy decision.
* Execution is chunked and idempotent (operationId).
* Health can be re-evaluated between chunks to stop or throttle if conditions degrade.

## Operational Signals Used for Monitoring (EP/OEP/IEP)

Monitoring is built on two categories of signals:

### A) Request-Level Telemetry (always available)
* Latency (p50/p95/p99)
* HTTP status distribution (2xx/4xx/5xx)
* Rate limiting (429) and Retry-After behavior
* Retry counts and timeouts

### B) Workload/Queue Signals (REST API v2 endpoints)
* Event processors: status + queue status + unread events + statistics (if available)
* Outbound integration endpoints: status + queue status + unread events + statistics
* Inbound integration endpoints: status + statistics + worker processes (if available)

These signals are combined into a HealthScore and surfaced via MCP diagnostic tools.

## Key Design Principles
* **SaaS-first**: no dependency on STEP SDK/OSGi extensions
* **Governance-first**: PLAN→POLICY is mandatory for writes
* **Explainable decisions**: health/risk gates return explicit reasons and recommendations
* **Resilient REST integration**: retry/backoff for 429/5xx, QPS limiter, correlation IDs
* **Auditability**: execution and monitoring events are persisted (file/SQLite)