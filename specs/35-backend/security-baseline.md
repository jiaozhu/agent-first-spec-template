---
id: BE-SEC-001
title: Backend Security Baseline
owner: security
status: draft
priority: P0
depends_on: [ARCH-NFR-001]
last_updated: 2026-03-16
source_of_truth: true
---

## Secrets and Credentials

- Secrets must come from vault/env, never source code.
- Rotate credentials on schedule and after incidents.

## Input and Output Security

- Validate and sanitize all external input.
- Prevent injection (SQL/command/template) by parameterization.

## Auth and Access Control

- Enforce least privilege for service accounts.
- Centralize authz checks for sensitive actions.

## Dependency and Supply Chain

- Run dependency vulnerability scan in CI.
- Pin critical dependencies and verify provenance where possible.

## Audit and Incident Readiness

- Keep audit logs for privileged operations.
- Ensure traceability from requestId to action outcome.
