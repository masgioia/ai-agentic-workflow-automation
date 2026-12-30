# Architecture Overview

## End-to-End Flow (MVP-0)

1. **Source Ingestion (Human-Gated):** Public URLs with verified licenses are registered in Neon (`sources_registry`) with an immutable SHA-256 snapshot hash (`source_snapshot_hash`).
2. **Orchestration & Extraction (Make.com + Gemini):** Make.com retrieves source snapshots, chunks text, and calls Gemini (AI Studio) to produce structured JSON claims with citations, abstention flags (`undetermined`), and conflict types.
3. **Validation Layer (Python / JSON Schema):** Validates output conformance against strict JSON Schemas, computes evaluation deltas against human review, and rejects malformed payloads before database insertion.
4. **System of Record (Neon / PostgreSQL):** Enforces data integrity via SQL constraints (`NOT NULL`, `CHECK`, `UNIQUE`), preserving run provenance (`run_id`, `prompt_version`, `source_snapshot_hash`) and blocking duplicate writes.
5. **Public Showcase (Notion):** Receives only rows passing `publish_gate` as detached snapshots/exports.

## Trust Boundaries & Isolation

- **Internal Logs vs. Public Showcase:** Operational logs, raw run metadata, failed validations, and unapproved drafts stay strictly inside Neon/internal workflows. Notion exposes only curated, `publish_gate`-approved exports.
- **Database Enforcement:** Schema constraints act as the final defense regardless of which upstream tool (Make.com, script, or manual entry) submits data.
- **Synthetic Data Isolation:** Synthetic records are explicitly flagged (`synthetic=true`) and blocked from public views unless labeled for a dedicated test export.
