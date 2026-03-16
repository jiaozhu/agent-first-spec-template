---
id: BE-PERF-001
title: Backend Performance Baseline
owner: backend
status: draft
priority: P1
depends_on: [ARCH-NFR-001]
last_updated: 2026-03-16
source_of_truth: true
---

## Service SLO Targets

- Define p50/p95/p99 latency targets by key API.
- Define throughput target and error-rate budget.

## Resource and Connection Policy

- Explicit DB/HTTP connection pool sizing.
- Set per-dependency timeout and retry budget.

## Caching

- Document cache keys/TTL/invalidation strategy.
- Avoid stale-data risk for critical transactions.

## Load and Regression Testing

- Baseline load test before major release.
- Track performance regressions in CI/CD pipeline.
