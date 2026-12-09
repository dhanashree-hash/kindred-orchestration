# kindred-orchestration

Release orchestration layer for the Kindred platform. Coordinates deployment of three services across staging and production regions.

## Services

| Service | Repo | Purpose |
|---|---|---|
| `kindred-auth-service` | dhanashree-hash/kindred-auth-service | JWT authentication + user management |
| `kindred-backend` | dhanashree-hash/kindred-backend | REST API — workshops, pairs, bookings |
| `kindred-frontend` | dhanashree-hash/kindred-frontend | FastAPI + HTMX UI, proxies to backend |

## Environments

| Environment | Type | Approval required |
|---|---|---|
| `staging` | Pre-production | No — automatic |
| `production-us` | Production | Yes — release manager |
| `production-eu` | Production | Yes — release manager |

## Workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| `release-orchestration` | Manual (`workflow_dispatch`) | Full release across all environments |
| `staging-deploy` | Push to `main` | Auto-deploy all services to staging |
| `rollback` | Manual (`workflow_dispatch`) | Roll back a specific region |

## Release Flow

```
Push to main
    │
    ▼
staging-deploy  ──► auth + backend + frontend → staging (automatic)
    │
    ▼
release-orchestration (manual trigger)
    │
    ├──► Stage 1: Staging validation
    │
    ├──► Stage 2: Production US  ← approval required
    │
    └──► Stage 3: Production EU  ← approval required
```
