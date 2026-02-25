This document describes the strategic evolution of the STEP Orchestrator monitoring system.

The roadmap defines three maturity levels:
* v1 — Deterministic Operational Monitoring
* v2 — Adaptive Workload Intelligence
* v3 — Autonomous Risk-Aware Control Plane

Each level builds incrementally while preserving determinism and explainability.

## Overview
``` mermaid
flowchart LR
  V1["v1<br/>Deterministic Monitoring"]
  V2["v2<br/>Adaptive Intelligence"]
  V3["v3<br/>Autonomous Risk-Aware Control"]

  V1 --> V2
  V2 --> V3
```
## v1 - Deterministic Operational Monitoring
### Foundation Layer
Aligned with RFC-0001

Core Characteristics
* Static threshold-based scoring
* HealthScore (0–100)
* EP/OEP/IEP monitoring
* Queue depth analysis
* HTTP telemetry (429, 5xx, p95 latency)
* Hard safety gates
* Auto-throttle (Green/Yellow/Red)

## Architecture Focus
``` mermaid
flowchart TB
  STEP["STEP REST API v2"]
  COLLECT["Collectors EP/OEP/IEP"]
  SCORE["Static Scoring Engine"]
  STATE["Green/Yellow/Red"]
  GOV["Governance Gate"]

  STEP --> COLLECT
  COLLECT --> SCORE
  SCORE --> STATE
  STATE --> GOV
```
## Capabilities
* Detect overload conditions
* Detect endpoint failures
* Block unsafe automation
* Reduce QPS under instability
* Provide explainable diagnostics

Limitations
* Same thresholds for all tenants
* No baseline awareness
* Peak-hour false positives possible
* No contextual anomaly detection

## v2 — Adaptive Workload Intelligence

### Context-Aware Monitoring
Aligned with RFC-002.

Core Enhancements
* Rolling baseline learning (μ, σ)
* Adaptive thresholds (μ + kσ)
* Sigma-based anomaly detection
* Trend + deviation combination
* Cold-start fallback
* Tenant-specific intelligence

## Architecture Evolution
``` mermaid
flowchart TB
  SNAP["Historical Snapshots"]
  BASE["Baseline Analyzer"]
  ADAPT["Adaptive Threshold Engine"]
  SCORE["Blended Scoring (Static + Adaptive)"]
  STATE["Health State"]

  SNAP --> BASE
  BASE --> ADAPT
  ADAPT --> SCORE
  SCORE --> STATE
```
## New Capabilities
* Detect abnormal relative behavior
* Reduce false positives
* Identify early anomaly signals
* Escalate based on velocity + deviation
* Provide statistical explainability

## Behavioral Improvements
| Area | v1 | v2 |
|:---------|:------:|:------:|
| Queue handling | Static limit | Tenant-specific baseline |
| Error rate detection | Fixed % | Deviation-aware |
| Backlog growth | % only | σ + % combined |
| Sensitivity | Global | Contextual |