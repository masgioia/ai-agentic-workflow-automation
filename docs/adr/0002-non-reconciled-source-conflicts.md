# ADR 0002: Non-Reconciled Source Conflicts

- **Status:** Accepted
- **Date:** 2026-12-30

## Context
Public sources on Italian AI adoption and EU AI Act / DORA obligations frequently disagree on numbers, interpretations, or dates. Letting an LLM blend conflicting claims produces plausible but misleading summaries.

## Decision
Never reconcile or average conflicting claims automatically. Keep each conflicting claim separate and classify every conflict explicitly as one of:
- `metric` (numeric/KPI mismatch)
- `interpretive` (differing legal or operational readings)
- `temporal` (different reference dates or document versions)

## Consequences
- **Positive:** Preserves analytical rigor, auditability, and explicit uncertainty for compliance reviews.
- **Negative:** Increases output verbosity and requires human review before public promotion.
