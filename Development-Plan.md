## Development Plan

This project was developed iteratively to deliver a working end-to-end platform early, then expand module coverage, improve reliability, and harden security.

### Work Breakdown (Recommended GitHub Issues)
Create one GitHub Issue per task below (or convert them into Epics + sub-issues):
- Project setup and repository hygiene (scripts, lint/test, env templates)
- Authentication hardening (JWT secret rules, login limits, secure cookies)
- Database migrations and schema alignment (history tables + indexes)
- Recon pipeline (DNS/SSL/headers/ports) and result snapshot storage
- History UI (list, filters, detail viewer, delete workflow)
- OSINT module framework (dispatcher, caching, timeouts, audit logging)
- OSINT modules: Alias Finder, Email Validation, Phishing Detection, Phone Investigation, Leak Check, Google Dorking, Asset Radar
- Pretty view renderers + Raw JSON viewer + export (JSON/CSV)
- Threat map WebSocket + HTTP fallback + UI map view
- Security controls (rate limiting, validation, headers)
- Testing (backend + frontend) and regression suite
- Documentation (README, Wiki, OpenAPI)

### Phase 1 — Foundation
- Initialize project structure (frontend + backend).
- Implement authentication (JWT) and core API scaffolding.
- Establish MariaDB connectivity and storage patterns.

### Phase 2 — Recon + History
- Build the domain scanning pipeline (DNS/SSL/headers/ports and related components).
- Store scan snapshots for History browsing and later reporting.
- Implement History listing, filters, and safe deletion of saved entries.

### Phase 3 — OSINT Toolkit
- Implement modular OSINT runners (username correlation, email validation, phishing indicators, phone investigation, credential leak indicators, google dork generation, asset discovery).
- Add “Pretty” view for analyst readability plus “Raw JSON” view for evidence transparency.
- Add export options (JSON/CSV) for reporting workflows.

### Phase 4 — Realtime Intelligence
- Add live cyber-threat map updates via WebSocket.
- Add HTTP fallback polling for environments that block WebSockets.

### Phase 5 — Hardening + Quality
- Add strict timeouts and defensive error handling to avoid request hangs.
- Make provider integrations optional and clearly documented via `.env.example`.
- Add automated tests to prevent regressions (backend + frontend).
- Improve documentation (README + Wiki + OpenAPI spec).

### Responsibilities (Fill With Team Names)
If you are working in a team, assign one owner per area:
- **Frontend/UI:** OSINT pages, Pretty views, History UI, threat map visualization
- **Backend/API:** routes, auth, module orchestration, timeouts, caching
- **Database:** schema/migrations, persistence, indexes, history integrity
- **QA/Testing:** test cases, regression coverage, verification procedures
- **Documentation:** README/Wiki/OpenAPI updates, screenshots, diagrams

### Project Timeline (Example)
Adjust dates/weeks to match your course schedule:
- **Week 1:** Project initialization, repository structure, environment setup
- **Week 2:** Authentication baseline (login flow, protected routes, JWT integration)
- **Week 3:** Database schema setup and migration pipeline
- **Week 4:** Recon pipeline implementation (DNS, SSL/TLS, headers, ports)
- **Week 5:** Scan result persistence and History backend APIs
- **Week 6:** History UI (list, filters, detail view, delete workflow)
- **Week 7:** OSINT module framework (dispatcher, caching, timeout controls)
- **Week 8:** OSINT core modules (Username, Email, Phishing, Phone)
- **Week 9:** Remaining OSINT modules (Leak Check, Google Dorking, Asset Radar)
- **Week 10:** Threat map real-time feed (WebSocket + fallback polling)
- **Week 11:** QA hardening (tests, bug fixing, performance/security checks)
- **Week 12:** Final documentation, submission packaging, final verification
