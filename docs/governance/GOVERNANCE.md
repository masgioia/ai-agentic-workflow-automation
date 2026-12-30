# Governance & Reliability Rules

## 1. Source Licensing & Synthetic Data
- Only **public sources with verified licenses** (`license_verified=true`) may enter the operational pipeline.
- Any test, mock, or synthetic record must be explicitly marked with `synthetic=true`.
- Default SQL flags start restrictive (`license_verified=false`, `synthetic=false`) to prevent accidental promotion of unverified records.

## 2. Idempotency & Traceability
Every extraction run must be uniquely traceable and safely repeatable without creating duplicates using the composite key:
- `run_id` — unique execution identifier.
- `prompt_version` — exact version of the extraction prompt.
- `source_snapshot_hash` — cryptographic hash of the exact source text snapshot.

Source documents are treated as **immutable snapshots**: when a source changes, a new row is recorded with a new `source_snapshot_hash` rather than overwriting history.

## 3. Explicit Abstention (`undetermined`)
When a source does not contain sufficient evidence to verify a claim, the system must explicitly output `undetermined` rather than guessing or completing missing information.

## 4. Non-Reconciled Source Conflicts
Conflicting claims from different sources or document versions must **never** be blended into a conciliatory summary. Every conflict must be kept separate and classified as one of:
- `metric` — numeric or KPI discrepancy (e.g., different adoption percentages).
- `interpretive` — differing legal, regulatory, or operational readings (e.g., AI Act / DORA obligations).
- `temporal` — mismatch caused by different reference dates or document versions.

## 5. `publish_gate` & Human Oversight
No claim, conflict summary, or evaluation metric is promoted to the public Notion showcase until it passes:
1. Strict JSON Schema and SQL constraint validation.
2. Verified source license (`license_verified=true`).
3. Human review (`human_review`) confirming citations, conflict classification, or `undetermined` status.
