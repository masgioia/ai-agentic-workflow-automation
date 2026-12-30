# ADR 0003: Immutable Snapshots and Idempotency

- **Status:** Accepted
- **Date:** 2026-12-30

## Context
Repeated pipeline runs (e.g., Make.com retries) or silent updates to source web pages can introduce duplicate claims or break traceability to the exact text used during extraction.

## Decision
- Store source texts as **immutable snapshots** identified by a cryptographic hash (`source_snapshot_hash`). Updates create a new row rather than overwriting history.
- Enforce idempotency using the composite provenance key `(run_id, prompt_version, source_snapshot_hash)` backed by PostgreSQL `UNIQUE` and `CHECK` constraints.

## Consequences
- **Positive:** Safe retries without duplicate writes and exact historical reproducibility.
- **Negative:** Slightly higher storage growth and stricter payload requirements upstream.
