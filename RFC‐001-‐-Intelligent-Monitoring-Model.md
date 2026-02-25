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

## 5. Monitoring Domains