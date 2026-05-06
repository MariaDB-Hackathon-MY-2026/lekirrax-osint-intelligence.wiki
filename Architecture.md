## Architecture

LekirraX follows a standard web application architecture: a React frontend communicates with a Node.js/Express backend API. The backend orchestrates scanning and OSINT modules, persists results in MariaDB, and provides real-time updates for the threat map via WebSockets.

### Architecture Diagram

```mermaid
graph LR
  U[User] --> FE[Frontend React Vite]
  FE --> API[Backend API Node Express]
  FE <--> WS[Threat Map WebSocket]
  API --> DB[(MariaDB)]
  API --> OSINT[OSINT Modules]
  API --> SCAN[Scanner Modules]
  API --> AI[AI Services Optional]
  OSINT --> EXT[External Services Optional]
  SCAN --> NET[Internet Targets]
  AI --> EXT
  API --> LOGS[Winston Logs]
```

## Detailed Explanation

### Backend Flow

The main entry point for the backend is `server.js`, which exposes various API routes, including ones for:
- Launching recon jobs
- Querying OSINT modules
- Tracking scan history
- Generating threat maps

#### Recon Job Execution

| Endpoint | Description |
|----------|-------------|
| `POST /api/recon/start` | Starts a recon job and returns a job ID |
| `GET /api/recon/status/:jobId` | Polls the status of the recon job until completion or failure |

Upon completion, the results are stored in **MariaDB** for historical reference.

---

### MariaDB Persistence

| Component | Description |
|-----------|-------------|
| **Schema Setup** | `scripts/migrate.js` creates and updates tables and indexes, ensuring fast querying |
| **Core Tables** | `scans` stores full scan snapshots as JSON for quick retrieval; `osint_activity` is indexed for fast filtering and exporting based on target, module, date, and actor |
| **History Management** | History endpoints support pagination for efficient retrieval of large datasets. Export options include **JSON** and **CSV** formats |

---

### Recon and OSINT Integration

- The backend calls recon services including:
  - DNS lookup
  - SSL certificate checks
  - Port scanning
- Results are processed through OSINT modules that enrich the data
- Each OSINT activity (e.g., WHOIS data, IP reputation) is logged in MariaDB for **transparency** and **traceability**

---

## Challenges Faced

| Challenge | Description |
|-----------|-------------|
| **Dependency Compatibility** | React 18 required modifications for compatibility with `react-simple-maps`, affecting the overall frontend ecosystem |
| **Input Validation** | Ensuring URL input is secure and preventing SSRF (Server-Side Request Forgery) attacks |
| **Schema Evolution** | As the project grew, schema migration was needed to handle evolving data types, requiring careful planning of indexes and table structure |

---

## Future Enhancements

| Enhancement | Description |
|-------------|-------------|
| **Expanded OpenAPI Coverage** | Currently, only a subset of the API is documented. Expanding coverage to all endpoints will improve integration possibilities |
| **CI/CD Workflow** | Implement continuous integration to run tests, lint, and verify builds on every code push |
| **Frontend Optimization** | Enhance performance by splitting code into smaller chunks to reduce initial load time |
| **User Management** | Introduce real DB-backed user authentication and token/session management |