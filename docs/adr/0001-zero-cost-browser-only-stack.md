# ADR 0001: Zero-Cost, Browser-Only Stack

- **Status:** Accepted
- **Date:** 2026-12-30

## Context
MVP-0 requires a working, verifiable AI-Powered Market Intelligence pipeline with zero infrastructure budget (€0), minimal local footprint, and clear governance boundaries.

## Decision
Use a browser-only, free-tier stack:
- **Neon (PostgreSQL)** for relational storage, constraints, and audit logs.
- **Make.com + Gemini (AI Studio)** for orchestration and structured extraction.
- **Python (targeted use only)** for JSON Schema validation, evals, and delta calculations.
- **Notion** for the public showcase.

## Consequences
- **Positive:** Zero cost, fast setup, no local daemons or heavy infrastructure maintenance.
- **Negative:** Free-tier rate limits and manual orchestration steps for high-risk gates.
