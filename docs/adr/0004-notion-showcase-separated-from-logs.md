# ADR 0004: Notion Showcase Separated from Operational Logs

- **Status:** Accepted
- **Date:** 2026-12-30

## Context
Exposing raw runtime logs, failed validations, synthetic test records, or unverified AI drafts in a public portfolio increases compliance risk and reduces readability for stakeholders.

## Decision
Keep operational state, raw metadata, failed payloads, and `synthetic=true` test rows isolated inside Neon and internal workflows. Publish to Notion **only** detached snapshots/exports that pass `publish_gate`.

## Consequences
- **Positive:** Clean public showcase, lower leakage risk, and clear separation between internal debugging and external reporting.
- **Negative:** Requires an explicit promotion/export step instead of live direct mirroring.
