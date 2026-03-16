---
id: BE-SPRING-001
title: Spring Boot Backend Guidelines
owner: backend
status: draft
priority: P0
depends_on: [PRD-001, API-GUIDE-001]
last_updated: 2026-03-16
source_of_truth: true
---

## Package and Layering

- Recommended layers: `controller -> service -> repository`.
- Keep controller thin; business logic must stay in service layer.
- No DB access from controller.

## API and Error Handling

- Return unified response/error schema.
- Use explicit error code mapping; avoid leaking stack traces.
- Validate all request DTOs (`@Valid`) and return field-level validation errors.

## Transaction and Data Access

- Use `@Transactional` only at service boundary.
- Define transaction propagation/rollback behavior explicitly for critical flows.
- Prevent N+1 query patterns; use paging for list APIs.

## Configuration and Secrets

- All env-specific config through `application-*.yaml` + environment variables.
- Never hardcode secrets in code or config.

## Logging and Observability

- Structured logs with traceId/requestId.
- Log level policy: INFO for business milestones, WARN/ERROR for failures.
- Expose health/readiness/liveness and key metrics (latency, QPS, errors).

## Testing Baseline

- Unit tests for service logic.
- Integration tests for controller + persistence critical paths.
- Contract tests for external API compatibility when applicable.
