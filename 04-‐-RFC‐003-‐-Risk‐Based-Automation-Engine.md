*Status:* Accepted

*Depends On:* RFC-001 (Monitoring), RFC-002 (Adaptive Learning)

*Target:* v0.4.0+

⸻

# 1. Executive Overview

The Risk-Based Automation Engine (RBAE) determines how automation is executed based on:
* 📦 Change Plan Risk
* 📊 System Health State
* 📈 Adaptive Anomalies

It decides:
* Allow
* Allow (Throttle)
* Require Manual Override
* Block

``` mermaid
flowchart LR
  PLAN["Change Plan"]
  RISK["Risk Classifier"]
  HEALTH["Health Engine<br/>(RFC-001/002)"]
  MATRIX["Risk × Health Matrix"]
  DECISION["Execution Decision"]

  PLAN --> RISK
  HEALTH --> MATRIX
  RISK --> MATRIX
  MATRIX --> DECISION
```

# 2. Risk Classification Model
Risk is computed from four weighted dimensions.

``` mermaid
flowchart TB
  VOL["Volume<br/>(30%)"]
  TYPE["Operation Type<br/>(35%)"]
  SCOPE["Scope<br/>(20%)"]
  CONC["Concurrency<br/>(15%)"]

  VOL --> SCORE
  TYPE --> SCORE
  SCOPE --> SCORE
  CONC --> SCORE

  SCORE["Weighted Risk Score<br/>(1–5)"]
  SCORE --> LEVEL["Risk Level"]
```

## Risk Level Mapping

``` mermaid
flowchart LR
  A[1.0–1.9] --> LOW["Low"]
  B[2.0–2.9] --> MED["Medium"]
  C[3.0–3.9] --> HIGH["High"]
  D[≥4.0] --> CRIT["Critical"]
```
# 3. Risk x Health Matrix
Health States (RFC-001):
* 🟢 Green
* 🟡 Yellow
* 🔴 Red

``` mermaid
flowchart TB
  RISK["Risk Level"]
  HEALTH["Health State"]
  MATRIX["Decision Matrix"]
  RESULT["Execution Mode"]

  RISK --> MATRIX
  HEALTH --> MATRIX
  MATRIX --> RESULT
```
## Decision Matrix (Visual Logic)
``` mermaid
flowchart TD
  GREEN["Green"]
  YELLOW["Yellow"]
  RED["Red"]

  LOW["Low Risk"]
  MED["Medium Risk"]
  HIGH["High Risk"]
  CRIT["Critical Risk"]

  LOW --> GREEN_ALLOW["Allow"]
  LOW --> YELLOW_THROTTLE["Throttle"]
  LOW --> RED_BLOCK["Block"]

  MED --> GREEN_ALLOW2["Allow"]
  MED --> YELLOW_THROTTLE2["Throttle"]
  MED --> RED_BLOCK2["Block"]

  HIGH --> GREEN_ALLOW3["Allow"]
  HIGH --> YELLOW_BLOCK["Block"]
  HIGH --> RED_BLOCK3["Block"]

  CRIT --> GREEN_OVERRIDE["Manual Override"]
  CRIT --> YELLOW_BLOCK2["Block"]
  CRIT --> RED_BLOCK4["Block"]
```
# 4. Execution Modes
``` mermaid
flowchart LR
  DEC[Decision]

  DEC --> FULL[Full Execution<br/>100% QPS]
  DEC --> THROTTLED[Throttled Execution<br/>Reduced QPS<br/>Smaller Chunks]
  DEC --> OVERRIDE[Manual Override Required]
  DEC --> BLOCKED[Blocked Execution]
```
# 5. Runtime Feedback Loop (Dynamic Re-Evaluation)
Risk decision are not static.

Execution is continuously re-evaluated.

``` mermaid
sequenceDiagram
  participant Executor
  participant Monitoring
  participant RiskEngine

  Executor->>Monitoring: Check Health
  Monitoring-->>Executor: Updated State
  Executor->>RiskEngine: Recalculate Risk
  RiskEngine-->>Executor: Adjust Mode
```
If:
* Health drops → Throttle
* Health turns Red → Abort
* Adaptive anomaly detected → Escale Risk

# 6. Integration with Adaptive Monitoring (RFC-002)
``` mermaid
flowchart TD
  ANOM["Adaptive Anomaly"]
  ANOM --> ESC["Escalate Risk Level +1"]
  ESC --> MATRIX
```

Example:
* Medium + Yellow → normally allowed (throttle)
* If anomaly present → treated as High + Yellow → Block

# 7. Governance Explainability
All decisions must be transparent
``` mermaid
flowchart TB
  INPUT["Plan + Health"]
  ENGINE["Risk Engine"]
  OUTPUT["Decision + Reasons + Recommendations"]

  INPUT --> ENGINE
  ENGINE --> OUTPUT
```
Example output:
``` json
{
  "riskLevel": "High",
  "healthState": "Yellow",
  "decision": "Blocked",
  "reasons": [
    "High risk requires Green state",
    "Current health is Yellow",
    "OEP backlog anomaly detected"
  ]
}
``` 
RFC-003 is the bridge from intelligence → autonomous governance.

# 9. Architectural Role
``` mermaid
flowchart TB
  MON["Monitoring Engine"]
  RISK["Risk Engine"]
  GOV["Governance Layer"]
  EXEC["Change Execution"]

  MON --> GOV
  RISK --> GOV
  GOV --> EXEC
```
Monitoring tells us *system stability*.

Risk tells us *change impact*.

Governance decides *what is allowed*.

# 10. Strategic Outcome
With RFC-003 implemented, STEP Orchestrator becomes:
* Health-aware
* Risk-aware
* Execution-adaptive
* Fuly explainable

It is no longer just an API executor.

It is a *risk-adaptive automation control plane for STEP SaaS.*