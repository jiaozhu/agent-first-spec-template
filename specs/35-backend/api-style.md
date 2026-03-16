---
id: BE-API-STYLE-001
title: Backend API Style Guide
owner: backend
status: draft
priority: P0
depends_on: [API-GUIDE-001]
last_updated: 2026-03-16
source_of_truth: true
---

## Contract Rules

- OpenAPI is the source of truth for REST contract.
- Backward compatibility required for public APIs.

## DTO and Field Naming

- Keep request/response DTO explicit; avoid leaking persistence models.
- Use consistent naming and nullability semantics.

## Error Model

- Every error must include: code, message, requestId.
- Stable error codes; message can be localized/human-readable.

## Idempotency and Retry

- Define idempotency keys for critical write APIs.
- Document retry policy and non-retryable errors.

## Pagination and Filtering

- Use explicit page/size or cursor mode; do not mix without versioning.
- Define deterministic ordering for paginated results.

## AuthN/AuthZ

- Define auth mechanism per endpoint.
- Explicit permission checks for sensitive operations.
