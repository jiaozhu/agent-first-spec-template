---
id: BE-GO-001
title: Golang Backend Guidelines
owner: backend
status: draft
priority: P0
depends_on: [PRD-001, API-GUIDE-001]
last_updated: 2026-03-16
source_of_truth: true
---

## Project Layout

- Keep clear separation between `cmd/`, `internal/`, and `pkg/`.
- Domain logic should stay in internal services, not handlers.

## Context and Timeout

- Pass `context.Context` through request path.
- Define timeout/deadline for outbound I/O (DB/HTTP/RPC).
- Never ignore cancellation (`ctx.Done()`).

## Error Handling

- Return explicit errors; avoid panic for normal control flow.
- Wrap errors with context (`fmt.Errorf("...: %w", err)`).
- Map internal errors to stable API error codes.

## Concurrency

- Use goroutines only when measurable benefit exists.
- Guard shared state with channels or mutexes.
- Ensure goroutine lifecycle ends on request cancel/shutdown.

## API and Validation

- Validate input early (required fields/ranges/formats).
- Ensure idempotency for retryable write APIs.
- Standardize pagination and sorting semantics.

## Logging and Metrics

- Structured logging (json) with traceId/requestId.
- Emit RED/USE style service metrics at minimum.

## Testing Baseline

- Table-driven unit tests for core logic.
- Integration tests for DB and external dependency boundaries.
- Race detector in CI for concurrent code (`-race`).
