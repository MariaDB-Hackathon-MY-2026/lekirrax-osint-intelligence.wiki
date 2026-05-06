# Issue Breakdown (LekirraX)

---

## System Architecture Design

| Attribute | Details |
|-----------|---------|
| **Issue** | Document system architecture + data flow |
| **Deliverable** | Architecture overview of React (Vite) frontend → Express API → MariaDB → Recon/OSINT/AI modules |
| **Acceptance** | One diagram + written flow for: Recon scan, OSINT scan, History retrieval, Threat-map (HTTP + WebSocket) |
| **Code Refs** | `server.js`, `reconPipeline.js`, `storage.js` |

---

## Natural Language Processing Module (AI SOC Analysis)

| Attribute | Details |
|-----------|---------|
| **Issue** | AI analysis module reliability + fallback rules |
| **Deliverable** | AI report generation that works when keys exist, and clean fallback when not |
| **Acceptance** | Missing `OPENAI_API_KEY` does not crash; summary clearly indicates AI disabled; threat score still computed |
| **Code Refs** | `llm.js` |

---

## Database Schema Generation (MariaDB)

| Attribute | Details |
|-----------|---------|
| **Issue** | Formalize DB schema + migrations |
| **Deliverable** | All tables created/updated via migrations and documented |
| **Acceptance** | Running migration creates: `scans`, `systems`, `ports`, `firewalls`, `ai_analysis`, `osint_results`, `osint_activity`, `users`, `interactions`, `recommendation_cache` |
| **Code Refs** | `migrate.js`, `storage.js` |

---

## Query Translation Engine (Filters/Search + History Queries)

| Attribute | Details |
|-----------|---------|
| **Issue** | Improve History search/filter/query support |
| **Deliverable** | Better query params for history endpoints and efficient DB indexes |
| **Acceptance** | History endpoints support `q/from/to/module/type/source` and remain fast; indexes exist |
| **Code Refs** | `server.js`, `migrate_history_indexes.js` |

---

## API Development

### Issue 1: Harden and Standardize API Responses

| Attribute | Details |
|-----------|---------|
| **Issue** | Harden and standardize API responses |
| **Deliverable** | Consistent `{status, message, data}` style for errors/success |
| **Acceptance** | All major endpoints (recon, osint, history, dashboard) follow the same pattern; frontend handles errors well |
| **Code Refs** | `server.js`, `api.ts` |

### Issue 2: Expand OpenAPI Spec

| Attribute | Details |
|-----------|---------|
| **Issue** | Expand OpenAPI spec |
| **Deliverable** | `openapi.yaml` includes recon + osint + history + auth, not only partial endpoints |
| **Code Refs** | `openapi.yaml` |

---

## UI / Dashboard

### Issue 1: Dashboard + Scan Results UX Polish

| Attribute | Details |
|-----------|---------|
| **Issue** | Dashboard + Scan Results UX polish |
| **Deliverable** | Clear scan status, stable OSINT cards, readable results at 100% zoom |
| **Acceptance** | No overlap; OSINT cards always finish (success/error/timeout) and show user-friendly messages |
| **Code Refs** | `DashboardPage.tsx`, `ScanResultsPage.tsx`, `OsintCard.tsx` |

### Issue 2: History Page Features

| Attribute | Details |
|-----------|---------|
| **Issue** | History page features |
| **Deliverable** | History scan snapshot + OSINT activity details + export UI |
| **Acceptance** | Admin can filter history, open details, export OSINT logs (JSON/CSV) |
| **Code Refs** | `HistoryPage.tsx` |

---

## Testing and Validation

| Attribute | Details |
|-----------|---------|
| **Issue** | Add integration tests for critical flows |
| **Deliverable** | Tests for login → recon start/status → history; osint run → activity recorded |
| **Acceptance** | Automated tests pass in CI; includes failure cases (401/403/timeout) |
| **Code Refs** | `vitest.config.ts`, existing tests under `services/__tests__`, `frontend/src/**/__tests__` |

---

## Deployment Setup

### Issue 1: Docker / Compose Local Deployment

| Attribute | Details |
|-----------|---------|
| **Issue** | Docker / Compose local deployment |
| **Deliverable** | One-command run for API + frontend + MariaDB with env variables |
| **Acceptance** | `docker compose up` brings everything up; migrations run; UI reachable |

### Issue 2: CI Pipeline

| Attribute | Details |
|-----------|---------|
| **Issue** | CI pipeline |
| **Deliverable** | GitHub Actions for install + test (and lint/typecheck if you add them) |
| **Acceptance** | On push/PR, workflow runs and blocks merges on failing tests |

### Issue 3: Production Hardening Checklist

| Attribute | Details |
|-----------|---------|
| **Issue** | Production hardening checklist |
| **Deliverable** | Deployment doc includes `JWT_SECRET` requirement, CORS/Helmet config, cookies secure, env management |
| **Code Refs** | `auth.js`, `DEPLOYMENT.md` |

---

## Summary Table

| Section | Issue | Key Files |
|---------|-------|------------|
| 1 | System Architecture Design | `server.js`, `reconPipeline.js`, `storage.js` |
| 2 | NLP Module (AI SOC Analysis) | `llm.js` |
| 3 | Database Schema Generation | `migrate.js`, `storage.js` |
| 4 | Query Translation Engine | `server.js`, `migrate_history_indexes.js` |
| 5 | API Development | `server.js`, `api.ts`, `openapi.yaml` |
| 6 | UI / Dashboard | `DashboardPage.tsx`, `ScanResultsPage.tsx`, `HistoryPage.tsx` |
| 7 | Testing and Validation | `vitest.config.ts`, `__tests__` folders |
| 8 | Deployment Setup | `auth.js`, `DEPLOYMENT.md`, Dockerfiles |