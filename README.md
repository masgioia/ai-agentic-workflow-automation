# ai-agentic-workflow-automation

Modular, secure, and measurable business process automation with AI agents — governed by strict reliability, traceability, and human-oversight controls.

## Current Milestone: MVP-0 — AI-Powered Market Intelligence

An operational, zero-cost pipeline tracking **AI adoption in Italy** alongside **EU AI Act and DORA** regulatory developments. Designed as a portfolio proof of **AI Specialist**, **operational AI Compliance**, and **AI Solution Architect** capabilities.

### Key Exit Criteria (MVP-0)
- **10–15 verified claims** extracted from public sources with verified licenses.
- **At least 3 explicit source conflicts** classified without conciliatory blending (`metric`, `interpretive`, `temporal`).
- **Measured deltas** between AI outputs and human review (`human_review`).

### Core Stack (Zero-Cost, Browser-Only)
- **Neon (PostgreSQL):** immutable source snapshots, claims, idempotency, and audit constraints.
- **Make.com + Gemini (AI Studio):** orchestration, chunking, citation extraction, and structured JSON output.
- **Python (targeted use only):** JSON Schema validation, evals, and delta calculation.
- **Notion:** public showcase populated only through `publish_gate` snapshots/exports, separated from internal logs.

## Documentation Map
- [Project Overview](docs/project/PROJECT_OVERVIEW.md) — purpose, principles, constraints, and scope.
- [Architecture Overview](docs/project/ARCHITECTURE_OVERVIEW.md) — end-to-end data flow, stack boundaries, and log isolation.
- [Governance](docs/project/GOVERNANCE.md) — data licensing, idempotency, conflict classes, abstention, and `publish_gate`.
- [Development Guide](docs/project/DEVELOPMENT_GUIDE.md) — minimal setup and execution rules for MVP-0.
