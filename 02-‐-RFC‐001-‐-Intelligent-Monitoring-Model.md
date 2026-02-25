**Status:** Accepted

**Author:** Igor Cellani

**Created:** 2026-02-24

**Target Version:** v0.20.0+

## 1. Summary
This RFC defines **Intelligent Monitoring Model** for STEP Orchestrator.
The monitoring system provides:
* A deterministic **Health Score (0 - 100)**.
* A classified **Health State (Green / Yellow / Red)**.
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

``` mermaid
flowchart TD
  EP["EP Score<br/>(40%)"] --> GLOBAL
  OEP["OEP Score<br/>(35%)"] --> GLOBAL
  IEP["IEP Score<br/>(25%)"] --> GLOBAL

  GLOBAL["Global Score 0-100"]
  GLOBAL --> STATE["State Classification"]
```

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

```mermaid
flowchart TD
  STATUS["Status / Enabled<br/>(25%)"]
  QUEUE["Queue Health<br/>(35%)"]
  ERROR["Error Rate<br/>(25%)"]
  LATENCY["Responsiveness p95<br/>(15%)"]

  STATUS --> EP_SCORE
  QUEUE --> EP_SCORE
  ERROR --> EP_SCORE
  LATENCY --> EP_SCORE

  EP_SCORE["EP Score 0-100"]
```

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


``` mermaid
flowchart TD
  CURRENT["Current Unread Events"]
  BASELINE["Previous Window (15m)"]
  DELTA["Growth %"]

  CURRENT --> DELTA
  BASELINE --> DELTA

  DELTA -->|"> +10%"| PENALTY1["Multiply Queue Score × 0.7"]
  DELTA -->|"> +25%"| PENALTY2["Multiply Queue Score × 0.4"]
```

If unread backlog grows withing a 15-minute window:
* +10% - multiply queuye component by 0.7
* +25% - multiply queuye component by 0.4

## 8. Outbound Integration Endpoint (OIEP) Scoring

``` mermaid
flowchart TD
  STATUS["Status / Enabled<br/>(25%)"]
  QUEUE["Queue Health<br/>(35%)"]
  ERROR["Error Rate<br/>(25%)"]
  LATENCY["Responsiveness p95<br/>(15%)"]

  STATUS --> OIEP_SCORE
  QUEUE --> OIEP_SCORE
  ERROR --> OIEP_SCORE
  LATENCY --> OIEP_SCORE

  OIEP_SCORE["OIEP Score 0-100"]
```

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

## 9. Inbound Integration Endpoint (IIEP) Scoring

``` mermaid
flowchart TD
  STATUS["Status / Enabled<br/>(30%)"]
  QUEUE["Queue Health<br/>(35%)"]
  ERROR["Error Rate<br/>(20%)"]
  LATENCY["Responsiveness p95<br/>(15%)"]

  STATUS --> IIEP_SCORE
  QUEUE --> IIEP_SCORE
  ERROR --> IIEP_SCORE
  LATENCY --> IIEP_SCORE

  IIEP_SCORE["OIEP Score 0-100"]
```

### Component Weights

| Component | Weight |
|:---------|:------:|
| Status / Enabled | 30% |
| Queue Health | 35% |
| Error Rate | 20% |
| Responsiveness (p95) | 15% |

IIEP primarily reflects ingestion stability and inbound load health.

## 10. HTTP Telemetry Signals
In addition to workload signals, global HTTP telemetry is collected:
* p95 latency
* 429 rate (rate limiting)
* 5xx rate (server instability)
* Retry counts

## 11. Hard Safety Gates

``` mermaid
flowchart TD
  SCORE["Computed Global Score"]
  GATES["Hard Safety Gates"]

  GATES -->|"429 > 2%"| RED
  GATES -->|"5xx > 1%"| RED
  GATES -->|"Critical Endpoint Down"| RED
  GATES -->|"Extreme Backlog Growth"| RED

  SCORE --> STATE["State Classification"]
  RED["Force State = Red"]
```

Regardless of computed score, the system transitions to Red if:
* 429 rate > 2% (15-minute window)
* 5xx rate > 1% (15-minute window)
* Critical EP/OEP status = error/down
* Queue backlog extremely high and growing rapidly

Hard gates override score-based classification.

## 12. Auto-Throttle Behavior

HealthState influences REST client QPS:

| State | QPS Behavior |
|:---------|:------:|
| Green | 100% configured QPS |
| Yellow | 50% configured QPS |
| Red | 10% QPS or write-blocked |

## 13. Monitoring Data Model
Snapshots include:
* timestamp
* endpoint ID
* domain (EP/OEP/IEP)
* status
* unread events
* error count
* p95 latency
* 429 rate
* 5xx rate

Storage modes:
* JSONL (file-based)
* SQLite (indexed)

## 14. MCP Tools

# diagnostics.health_summary

Returns:
* Global score
* Domain scores
* Health state
* Top issues
* Recommendations
* Suggested QPS

# diagnostics.health_trends

Returns:
* Latency trends
* 429/5xx trends
* Backlog trends

# diagnostics.top_offenders

Filters endpoints by:
* unread backlog
* error rate
* latency

## 15. Governance Integration

The monitoring model feeds directly into:
* governance.check_policy
* Risk-Based Automation Engine (RFC-003)

HealthState affects:
* Change execution permission
* Execution speed (throttled/full)
* Manual override requirement
* Write blocking

## 16. Explainability Requirement

All health decisions must provide:
* Domain breakdown
* Contributing metrics
* Triggered gates
* Recommendations

Example output:

``` json
{
  "globalScore": 72,
  "state": "Yellow",
  "epScore": 80,
  "oepScore": 65,
  "iepScore": 78,
  "topIssues": [
    "OEP_12 backlog growing +18% (15m)",
    "429 rate 2.3%"
  ],
  "recommendations": [
    "Reduce QPS",
    "Investigate outbound receiver"
  ]
}
```

## 17. Design Principles
* Deterministic scoring
* No hidden heuristics
* Fully explainable decisions
* Safety overrides always prioritized
* Compatible with SaaS constraints
* Independent of infrastructure monitoring

## 18. Backward Compatibility
This monitoring model is additive and does not alter:
* REST invocation semantics
* MCP protocol
* Existing tools behavior

## 19. Future Evolution
This RFC serves as the foundation for:
* RFC-002 (Adaptive Threshold Learning)
* RFC-003 (Risk-Based Automation)
* Potential predictive models (future)

## 20. Conclusion

The Intelligent Monitoring Model transforms STEP Orchestrator from a reactive API client into an operationally aware control plane.

It enables:
* Safe automation
* Workload intelligence
* Rate-limit awareness
* Transparent governance decisions
* SaaS-compatible monitoring strategy

STEP Orchestrator becomes not just an automation tool, but a governed execution engine for STEP environments.