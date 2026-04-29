## Architecture

LekirraX follows a standard web application architecture: a React frontend communicates with a Node.js/Express backend API. The backend orchestrates scanning and OSINT modules, persists results in MariaDB, and provides real-time updates for the threat map via WebSockets.

### High-Level Diagram

```mermaid
flowchart LR
  U[User / Analyst] -->|Browser| FE[Frontend: React + Vite]
  FE -->|HTTP (JWT)| API[Backend API: Node.js + Express]
  FE <-->|WebSocket| WS[/Threat Map WS: /ws/threat-map/]

  API --> DB[(MariaDB)]
  API --> OSINT[OSINT Modules\n(Alias Finder, Email Validator,\nPhishing Detect, Phone Investigator,\nLeak Check, Google Dorking, Asset Radar...)]
  API --> SCAN[Recon/Scanner Modules\n(DNS/SSL/Headers/Ports/etc.)]
  API --> AI[AI Services (Optional)\nOpenAI / Exa / Firecrawl]

  OSINT --> EXT[External Services (Optional)\nWhois / Censys / Shodan /\nSecurityTrails / IPInfo]
  SCAN --> NET[Internet Targets]
  AI --> EXT

  API --> LOGS[Winston Logs]
```

### Data Flow Summary
- **Frontend → Backend:** The UI calls the API using JWT-authenticated requests for scans, OSINT modules, and history.
- **Backend Processing:** Recon/OSINT modules run with timeouts and defensive error handling to avoid hanging requests.
- **Persistence:** Scan snapshots and OSINT outputs are stored in MariaDB to support History browsing, reporting, and audit trails.
- **Realtime Updates:** Threat map updates are delivered via WebSocket, with HTTP polling fallback if needed.

### Storage Model (High Level)
- Web-check scan snapshot is stored as JSON in the `scans` table.
- OSINT results and OSINT activity logs support traceability and later review.

