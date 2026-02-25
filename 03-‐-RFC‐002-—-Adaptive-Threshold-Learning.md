**Status:** Accepted

**Author:** Igor Cellani

**Created:** 2026-02-24

**Target Version:** v0.3.0+

**Depends On:** RFC-001 — Intelligent Monitoring Model

**Related:** RFC-003 — Risk-Based Automation Engine

## 1. Summary
This RFC introduces Adaptive Threshold Learning to the Intelligent Monitoring Model (RFC-001).

Instead of relying exclusively on static thresholds (e.g., unread events > 10,000), the system will:
* Learn historical baseline behavior
* Compute statistical norms (μ and σ)
* Detect anomalies relative to historical patterns
* Adjust scoring dynamically
* Preserve deterministic explainability

This enables tenant-specific intelligence without introducing machine learning complexity.

## 2. Motivation
Static thresholds are simple but insufficient in environments where:
* Workload volume varies significantly
* Backlogs are normal during peak hours
* Some tenants process 10x more data than others
* Integration endpoints behave burstily

Example:
	•	5,000 unread events may be critical in one tenant
	•	50,000 unread events may be normal in another

Adaptive learning allows the system to detect:

> “Abnormal relative to baseline” instead of “Above a fixed number.”

## 3. High-Level Architecture
``` mermaid
flowchart TB
  SNAP["Monitoring Snapshots"]
  SNAP --> BASE["Baseline Analyzer"]
  BASE --> THRESH["Dynamic Threshold Engine"]
  THRESH --> SCORE["Scoring Engine - RFC-001"]
  SCORE --> STATE["Health State"]
  STATE --> GOV["Governance Engine"]
```

## 4. Goals
* Compute tenant-specific baselines
* Reduce false positives
* Preserve deterministic scoring
* Improve health gating precision
* Maintain explainability

## 5. Non-Goals
* Neural networks
* Predictive ML
* Cross-tenant learning
* Black-box scoring

This is statistical adaptation, not artificial intelligence.

## 6. Baseline Learning Model

### 6.1 Rolling Window

Baseline is computed over:
* Default: 7 days
* Minimum required data: 24 hours
* Configurable via:

```
MONITORING_BASELINE_DAYS=7
MONITORING_MIN_BASELINE_HOURS=24
```
### 6.2 Metrics Eligible for Learning

Per endpoint:
* Unread event backlog
* Error rate
* P95 latency
* 429 rate
* 5xx rate

## 7. Statistical Model

For each metric:
* μ = mean
* σ = standard deviation

Dynamic threshold:

```
DynamicThreshold = μ + (k × σ)
```
Where:
* k = sigma factor (default 2.5)
* Configurable via:
```
MONITORING_SIGMA_FACTOR=2.5
```

### Statistic Model Diagram

``` mermaid
flowchart TD
  DATA["Historical Snapshots"]
  DATA --> MEAN["Compute Mean (mu)"]
  DATA --> STD["Compute Std Dev (sigma)"]
  MEAN --> FORMULA
  STD --> FORMULA
  FORMULA["mu + (k * sigma)"]
  FORMULA --> DYN["Dynamic Threshold"]
```
## 8. Anomaly Severity Levels
| Deviation from μ | Severity |
|:---------|:------:|
| < 1σ | Normal |
| 1σ - 2σ | Warning |
| 2σ - 3σ | Degraded |
| > 3σ | Critical |

### Anomaly Classification Diagram

``` mermaid
flowchart LR
  VALUE["Current Metric Value"]
  VALUE --> COMP["Compare to μ"]
  COMP -->|<1σ| NORMAL
  COMP -->|1σ-2σ| WARN
  COMP -->|2σ-3σ| DEG
  COMP -->|>3σ| CRIT
```
## 9. Adaptative Queue Handling
Instead of fixed unread thresholds:

Static model (RFC-001):

> * 10,000 unread → degraded

Adaptive model:

If:

``` go
currentUnread > μ_unread + (3.5 * σ_unread)
```
Then escalate to critical.

### Quee Adaptation Diagram
``` mermaid
flowchart TD
  CURR["Current Unread"]
  BASE["Baseline μ"]
  SIGMA["σ"]
  CALC["μ + kσ"]
  CURR --> CHECK
  BASE --> CALC
  SIGMA --> CALC
  CALC --> CHECK
  CHECK -->|Above threshold| PENALTY
  CHECK -->|Far above| CRITICAL
```

## 10. Trend + Deviation Combination
Adaptive learning combines:
* Statical deviation (σ)
* Growth velocity (% increase over 15m)

If both:

> * 2σ deviation
> * +15% growth rate

Then severity increases one level.

### Combinated Detection Model
``` mermaid
flowchart TD
  DEV["Deviation from μ"]
  TREND["Growth % over 15m"]
  DEV --> DECISION
  TREND --> DECISION
  DECISION -->|Both high| ESCALATE["Escalate Severity"]
```

## 12. Cold Start Handling
If baseline data < minimum required:
* Use static thresholds only
* Mark endpoint as "learning"
* Do not apply adaptive penalties

## 13. Hard Safety Gates (Unaffected)
Adaptive learning does NOT override hard gates defined in RFC-001
* 429 rate > 2%
* 5xx rate > 1%
* Critical endpoint down
Hard gates always force Red state.

## 14. Explainability Requirement
The system must expose:
* Baseline μ
* σ
* Current value
* Sigma deviation
* Dynamic threshold

Example:

```json
{
  "endpointId": "OEP_12",
  "metric": "unreadEvents",
  "current": 42000,
  "mean": 15000,
  "stdDev": 8000,
  "sigmaDeviation": 3.37,
  "adaptiveThreshold": 35000,
  "severity": "Critical"
}
```
## 15. Integration with Governance
Adaptive anomaly:
* May elevate HealthState
* May escalate RiskLevel (RFC-003)
* May trigger stronger throttling
* May block medium/high-risk plans

## 16. Operational Safeguards

To prevent instability:
* Ignore outliers beyond 5σ during baseline computation
* Cap σ floor to avoid zero variance
* Recompute baseline periodically (not per request)

## 17. Configuration Parameters

```
MONITORING_ENABLE_ADAPTIVE=true
MONITORING_BASELINE_DAYS=7
MONITORING_MIN_BASELINE_HOURS=24
MONITORING_SIGMA_FACTOR=2.5
MONITORING_ANOMALY_ESCALATION=true
```
## 18. Design Principles
* Deterministic
* Transparent
* Configurable
* Tenant-specific
* Backward-compatible
* No hidden heuristics

## 19. Relationship to Other RFCs
| RFC | Role |
|:---------|:------:|
| RFC-001 | Defines static scoring model |
| RFC-002 | Adds adaptative statistical intelligence |
| RFC-003 | Uses health + risk to govern execution |

## Conclusion
Adaptive Threshold Learning transforms monitoring from static rule-based evaluation into statistically aware workload intelligence.

It enables:
* Reduced false positives
* Tenant-specific thresholds
* Early anomaly detection
* Safer automation gating
* Deterministic explainability

This RFC strengthens STEP Orchestrator’s position as a governed, intelligent control plane for STEP SaaS environments.