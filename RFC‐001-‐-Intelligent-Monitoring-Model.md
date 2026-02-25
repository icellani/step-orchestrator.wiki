**Status:** Accepted
**Author:** Igor Cellani
**Created:** 2026-02-24
**Target Version:** v0.20.0+

## 1. Summary
This RFC defines **Intelligent Monitoring Model** for STEP Orchestrator.
The monitoring system provides:
* A deterministic **Health Score (0 - 100).
* A classified *Health State (Green / Yellow / Red)
* Workload-based operational awareness
* Auto-throttling behavior
* Explainable diagnostics ouotput

The monitoring model is **SaaS-first** and relies exclusively on signals available through STEP REST API v2 and request-level telemetry.

In does not depend on infrastructure-level metrics (CPU, memory, etc.).

## 2. Motivation
STEP REST API v2 does not expose infrastructure health endpoints.
However, it exposes operational workload signals such as:
* Event processor status
* Integration endpoint queue depth
* Unread event counts
* Execution reports
* Background process status

Additionally, the client can observe:
* Latency
* HTTP 429 (rate limiting)
* HTTP 5xx (instability)
* Retry behavior

This RFC formalizes how these signals are combined into an operational intelligence layer.

The core question answered by this model:

> "Is it operationally safe to automate changes right now?"

## 3. Goals
* Produce a consistent Health Score (0–100)
* Aggregate EP/OEP/IEP signals
* Detect queue backlogs and instability
* Provide automation gating signals
* Support auto-throttling
* Remain deterministic and explainable
* Be compatible with SaaS tenants

## 4. Non-Goals
* Infrastructure monitoring replacement
* Machine learning
* Cross-tenant intelligence
* Predictive failure modeling

## 5. Monitoring Domains
Monitoring is divided into three primary operational domains:

| Domain | Description |
|:---------|:------:|
| EP | Event Processors |
| OIEP | Outbound Integration Endpoints |
| IIEP | Inbound Integration Endpoints |

Each domain receives an independent sub-score.

## 6. Health Score Model
# 6.1 Global Score Formula
```
GlobalScore =
  0.40 * EP_score +
  0.35 * OEP_score +
  0.25 * IEP_score
```
Range: **0 - 100**

# 6.2 Health State Classification

| Score | State |
|:---------|:------:|
| 85 - 100 | Green |
| 70 - 84 | Yellow |
| < 70 | Red |

## 7. Event Processor (EP) Scoring
### Component Weights

| Component | Weight |
|:---------|:------:|
| Status / Enabled | 25% |
| Queue Health | 35% |
| Error Rate | 25% |
| Responsiveness (p95) | 15% |

### Queue Thresholds (Statc Baseline)

| Unread Events | Score |
|:---------|:------:|
| 0 | 1.0 |
| 0 - 1,000 | 0.9 |
| 1,001 - 10,000 | 0.6 |
| >10,000 | 0.2 |

### Trend Penalty
If unread backlog grows withing a 15-minute window:
* +10% - multiply queuye component by 0.7
* +25% - multiply queuye component by 0.4

## 8. Outbound Integration Endpoint (OIEP) Scoring
### Component Weights

| Component | Weight |
|:---------|:------:|
| Status / Enabled | 25% |
| Queue Health | 35% |
| Error Rate | 25% |
| Responsiveness (p95) | 15% |

### Queue Thresholds (Statc Baseline)

| Unread Events | Score |
|:---------|:------:|
| 0 | 1.0 |
| 0 - 5,000 | 0.85 |
| 5,001 - 50,000 | 0.55 |
| >50,000 | 0.15 |

OIEP aggretation weighs worst-case endpoints more heavily due to publication criticality.