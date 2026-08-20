# Data Contracts Lab

A practical reference for versioned JSON data contracts used across crawlers, AI extraction services, and analytics pipelines. The repository documents compatibility rules, nullable-field semantics, validation examples, and a small contract review checklist.

## Why this exists

Data systems fail at boundaries. A crawler can produce a field as a string while an evaluator expects a number, or an AI extractor can omit a field without making the omission explicit. Data Contracts Lab makes those boundaries reviewable before records reach downstream systems.

## Contents

- `contracts/` — example JSON Schema contracts for pages, records, and crawl runs.
- `examples/` — valid and invalid payloads for compatibility review.
- `CONTRIBUTING.md` — how to propose a contract change without silently breaking consumers.

## Design principles

Contracts are versioned, changes are classified as additive or breaking, and every example explains the consumer impact. The project is intentionally tool-agnostic so it can support TypeScript, Python, or Rust pipelines.
