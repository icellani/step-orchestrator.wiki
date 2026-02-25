Thank you for your interest in contributing to *STEP Orchestrator*.

This project aims to become a *governed, risk-aware control plane for Stibo Systems STEP SaaS environments*, and we value high-quality, thoughtful contributions.

This document explains:
* How to contribute
* Architectural principles to follow
* Coding standards
* Review expectations
* Governance requirements

# 1. Guiding Principles

All contributions must respect the core philosophy of STEP Orchestrator:

### ✅ Deterministic

No hidden heuristics or non-explainable behavior.

### ✅ Explainable

Every decision (especially governance decisions) must be traceable and understandable.

### ✅ SaaS-First

No assumptions about:
* Local STEP deployments
* SDK/OSGi access
* Admin Portal internal APIs

Everything must operate through REST API v2 unless explicitly designed otherwise.

### ✅ Safety Over Performance

We prefer safe automation over fast automation.

# 2. Contribution Areas

We welcome contributions in:
* Monitoring improvements (EP/OEP/IEP)
* Adaptive learning enhancements
* Risk engine refinement
* Governance policy extensions
* REST client resilience
* Documentation improvements
* Observability improvements
* Test coverage expansion
* Developer experience improvements

# 3. What We Do NOT Accept
* Breaking governance safeguards
* Disabling hard safety gates
* Removing idempotency guarantees
* Introducing non-deterministic automation behavior
* Adding SDK-dependent functionality (without clear isolation)

# 4. Development Workflow

Step 1 — Fork & Branch

Create a feature branch:

``` bash
git checkout -b feature/my-improvement
```
Branch naming convention:
* feature/*
* fix/*
* docs/*
* refactor/*
* rfc/*

## Step 2 — Align with RFCs

Before implementing major changes:
* Check relevant RFC (001, 002, 003)
* If architecture changes → open an RFC PR first
* If modifying governance logic → provide clear reasoning

Large changes require design alignment.

## Step 3 — Code Standards

### Language
Go (idiomatic, clean, minimal abstraction leakage)

### Requirements
* No global state unless justified
* Context-aware functions
* Explicit error handling
* No panic in normal flow
* Test coverage for non-trivial logic
* Deterministic behavior

# 5. Architectural Boundaries
Please respect module separation:
``` code
internal/monitoring/   → Health & adaptive logic
internal/risk/         → Risk classification
internal/policy/       → Governance decisions
internal/tools/        → MCP tools
internal/step/client/  → REST client
internal/storage/      → Persistence
```
# 6. Testing Expectations
All significant logic must include tests.

Minimum expectations:
* Unit tests for scoring logic
* Unit tests for risk classification
* Unit tests for matrix decisions
* Edge case validation (429 spikes, extreme backlog, etc.)
* No network dependency in tests (use mocks)

Run:

``` bash
go test ./...
```
Before submiting PR.

# 7. Monitoring-Specific Contributions
 modifying monitoring:

You must:
* Preserve explainability
* Avoid hidden weighting changes
* Document threshold modifications
* Update RFC-001 or RFC-002 if model changes

Monitoring must remain transparent.

# 8. Risk Engine Contributions
If modifying risk logic:

You must:
* Maintain deterministic scoring
* Document weighting adjustments
* Update Risk × Health matrix documentation
* Provide example decision outputs

No opaque “magic numbers”.

# 9. Governance Safeguards
The following must NEVER be weakened without strong justification:
* DELETE blocked by default
* Hard gates (429 > 2%, 5xx > 1%)
* Health-aware execution gating
* Plan sealing before apply
* Idempotency guarantees

These are foundational safety guarantees.

# 10. Pull Request Requirements
Every PR should include:
* Clear description
* Why the change is needed
* Which RFC it relates to
* Impact analysis
* Tests (if applicable)

For significant logic changes, include:
* Example before/after behavior
* Updated diagrams if architecture changes

# 11. Documentation Contributions
Documentation is first-class.

We encourage:
* Diagram improvements (Mermaid)
* RFC refinements
* Clarification of governance decisions
* Architecture deep dives
* Developer onboarding improvements

If architecture evolves → update C4 diagrams.

# 12. Issue Reporting
When reporting issues, include:
* STEP version (if known)
* Context/workspace used
* Health state at time of issue
* Plan risk level (if applicable)
* Logs (sanitized)
* Expected vs actual behavior

The more reproducible, the better.

# 13. Design Discussions
For large features:
1. Open a GitHub Discussion
1. Or submit RFC draft PR
1. Gather feedback
1. Then implement

We prefer thoughtful architecture over rushed features.

# 14. Code Review Philosophy
Reviews focus on:
* Determinism
* Safety
* Explainability
* Architectural consistency
* Maintainability
* SaaS compatibility

Performance optimizations must not compromise safety.

# 15. Long-Term Vision Alignment

Contributions should move the project toward:
* v1 — Deterministic Monitoring
* v2 — Adaptive Intelligence
* v3 — Autonomous Risk-Aware Control Plane

If a change does not strengthen monitoring, governance, or automation safety, it likely does not belong here.

# 16. Community Expectations

Be respectful.
Be technical.
Be constructive.
Challenge ideas, not people.

We are building enterprise-grade governance software.

# 17. Final Note

STEP Orchestrator is designed to protect production environments.

Every line of code must respect that responsibility.

If you’re contributing — thank you.
You are helping shape a governed automation future for STEP ecosystems.
