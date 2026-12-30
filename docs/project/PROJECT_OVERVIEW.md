# Project Overview

## Purpose

Build a practical, modular solution to automate business processes using workflows and AI agents where they provide measurable value.

The project is also a hands-on learning journey in software development, Git, GitHub, and AI automation, currently anchored on **MVP-0: AI-Powered Market Intelligence** (AI adoption in Italy + EU AI Act / DORA regulatory tracking).

## Core Principles

- **Simplicity:** prefer the simplest effective solution.
- **Modularity:** build independent, reusable components.
- **Reliability:** ensure predictable execution and controlled failures.
- **Human oversight:** keep critical decisions under human control.
- **Measurability:** evaluate results through clear performance indicators.
- **Vendor neutrality:** minimize unnecessary provider dependencies.

## Constraints

- **Cloud-first & browser-only:** prefer cloud-based tools and infrastructure without local daemon dependencies.
- **Zero-cost target (€0):** use free services and plans; paid components require explicit approval.
- **Minimal local footprint:** avoid unnecessary installations and background processes.
- **MacBook preservation:** prioritize system stability and performance.

## Scope (MVP-0)

- Verifiable RAG workflow with chunking and citations over public Italian AI adoption and AI Act / DORA sources.
- Evaluation of AI output reliability against human review.
- Explicit detection and separation of source conflicts without automatic reconciliation.
- Clear separation between operational logs and the public-facing Notion showcase.

### Out of Scope (MVP-0)
- Training or fine-tuning custom ML models.
- Autonomous publishing without `publish_gate` approval.
- Processing private, proprietary, or unverified-license data.

## Success Criteria (MVP-0)

- 10–15 structured claims traced back to immutable source snapshots.
- At least 3 documented source conflicts (`metric`, `interpretive`, or `temporal`).
- Measured evaluation deltas between AI-generated outputs and human review.

## Source of Truth

GitHub is the single source of truth for schemas, governance rules, documentation, and architectural decisions. Neon stores operational runtime state; Notion displays only approved public snapshots and exports.
