# Development Guide (MVP-0 Minimal)

This guide stays intentionally lightweight while the project runs in browser-only, solo MVP-0 mode.

## Prerequisites
- Free-tier accounts for **GitHub**, **Neon (PostgreSQL)**, **Make.com**, **Google AI Studio (Gemini)**, and **Notion**.
- Python (optional / on-demand) only for JSON Schema validation, evals, and delta calculations.

## Core Conventions
- **Schema changes:** update SQL DDL in GitHub before applying changes in Neon's SQL Editor.
- **Idempotency fields:** always include `run_id`, `prompt_version`, and `source_snapshot_hash` on every pipeline run.
- **Prompt versioning:** increment `prompt_version` (e.g., `v1.0`, `v1.1`) whenever extraction instructions change.
- **Secrets management:** never commit API keys, database URLs, or tokens to GitHub; store them only in Make.com / AI Studio environment settings.

## Basic Workflow
1. Register verified public sources in Neon (`sources_registry`).
2. Run Make.com + Gemini extraction with structured JSON output.
3. Validate payloads against the JSON Schema and inspect conflicts or `undetermined` outputs.
4. Perform human review, compute eval deltas, and approve eligible records through `publish_gate`.
5. Export approved snapshots to Notion.
