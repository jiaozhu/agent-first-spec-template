# Agent-First Spec Template

Spec-first template repository for Agent-first development.

## Quick Start

1. Fill `specs/10-requirements/PRD-001.md`
2. Define API contract in `specs/30-api/openapi.yaml`
3. Confirm architecture decision in `specs/20-architecture/adr-0001-architecture-baseline.md`
4. Define acceptance criteria in `specs/60-test/acceptance-criteria.md`
5. Create first task in `tasks/TASK-001.md`
6. Select backend language guideline in `specs/35-backend/`

Then let your agent implement only approved specs.

## Create a New Project from This Template

```bash
./bootstrap.sh <new-project-name> [target-dir]
# example
./bootstrap.sh my-observability-app /Volumes/Workspace/products
```
