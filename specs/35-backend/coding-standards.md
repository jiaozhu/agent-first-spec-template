---
id: BE-CODE-STD-001
title: Backend Coding Standards
owner: backend
status: draft
priority: P1
depends_on: []
last_updated: 2026-03-16
source_of_truth: true
---

## Naming and Readability

- Use domain-driven names; avoid ambiguous abbreviations.
- Keep function/method single responsibility.

## Complexity and Maintainability

- Set maximum complexity threshold in lint config.
- Refactor long methods; keep modules cohesive.

## Comments and Docs

- Comment why, not what.
- Public interfaces require concise usage docs.

## Lint and Formatting

- Enforce formatter + linter in CI.
- No merge if lint fails.

## Dependency Hygiene

- Minimize third-party dependencies.
- Track and patch vulnerable libraries promptly.
