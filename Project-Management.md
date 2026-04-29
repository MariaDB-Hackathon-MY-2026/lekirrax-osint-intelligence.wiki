## Project Management

This page documents the task breakdown, team responsibilities, and deliverables for LekirraX.

### Expected Outcome
- Clearly defined task breakdown
- Assigned responsibilities for each team member
- Project timeline established
- Wiki updated with project documentation
- Supporting resources documented

### Deliverables
- Multiple GitHub Issues representing project tasks
- Updated project Wiki (this Wiki)
- Organized development plan

### Task Breakdown (GitHub Issues)
Create GitHub Issues using the following titles and scope:

1) **Repository Setup**
- Add/update README, Wiki pages, `.env.example`, and basic scripts
- Ensure frontend and backend can run locally

2) **Authentication + Security Controls**
- JWT auth flow (login, token use, guarded routes)
- Rate limiting and request validation
- Production hardening rules (secure defaults, strong secrets)

3) **Database + Migrations**
- MariaDB schema setup
- Migration scripts and indexes
- Stored history model (scans + OSINT results + activity)

4) **Recon Pipeline**
- DNS, SSL/TLS, headers, ports, asset discovery
- Normalized output structure and snapshot persistence

5) **History Module**
- History list + filters
- Detail views (Pretty + Raw JSON)
- Delete workflow for saved entries

6) **OSINT Toolkit Framework**
- Modular runner dispatcher
- Timeout handling and caching
- Audit logging and sources tracking

7) **OSINT Modules**
- Username Checker (Alias Finder)
- Email Validation
- Phishing Detection
- Phone Investigation (optional Python enrichment)
- Credential Leak indicators (baseline)
- Google Dorking (curated + custom builder)
- Asset Radar (provider-based enrichment with fallbacks)

8) **Threat Map**
- WebSocket feed + HTTP fallback
- UI visualization and interaction

9) **Testing + QA**
- Backend unit tests for critical modules
- Frontend tests for key UI components
- Final verification checklist (run, build, feature tests)

10) **Documentation**
- README updates
- OpenAPI spec alignment
- Wiki pages, diagrams, and references

### Responsibilities (Fill In)
This is a **solo project**, so all responsibilities are owned by the same developer.

| Area | Responsibilities | Owner |
| --- | --- | --- |
| Frontend/UI | OSINT pages, Pretty view, History UI, threat map visualization | Project Owner |
| Backend/API | routes, auth, OSINT/scanner orchestration, timeouts, caching | Project Owner |
| Database | schema, migrations, indexes, persistence validation | Project Owner |
| QA/Testing | test cases, regression tests, verification procedures | Project Owner |
| Documentation | README/Wiki/OpenAPI, diagrams, screenshots | Project Owner |

### Timeline (Example)
Adjust to your timeline (weeks/dates).

| Milestone | Scope | Target |
| --- | --- | --- |
| M1 | Project setup, repository hygiene, environment baseline | Week 1 |
| M2 | Authentication and guarded API flow | Week 2 |
| M3 | Database schema, migrations, and storage model | Week 3 |
| M4 | Recon pipeline implementation (DNS/SSL/headers/ports) | Week 4 |
| M5 | History backend + snapshot persistence | Week 5 |
| M6 | History UI (filters, detail, delete flow) | Week 6 |
| M7 | OSINT framework (runner orchestration, timeout, caching) | Week 7 |
| M8 | OSINT modules batch 1 (Username, Email, Phishing, Phone) | Week 8 |
| M9 | OSINT modules batch 2 (Leak, Dorking, Asset Radar) | Week 9 |
| M10 | Threat map realtime and fallback polling | Week 10 |
| M11 | Testing, bug fixing, and hardening | Week 11 |
| M12 | Final documentation, verification, and submission | Week 12 |
