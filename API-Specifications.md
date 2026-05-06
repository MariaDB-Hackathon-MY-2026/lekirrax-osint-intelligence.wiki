## API Specifications

The canonical API documentation for LekirraX is provided via the OpenAPI specification in the repository:
- `openapi.yaml`

This page is a high-level summary intended for quick reference in the Wiki. For full request/response schemas, refer to the OpenAPI file.

### Conventions
- **Base URL (local):** `http://localhost:3000`
- **Auth:** JWT-protected endpoints require a valid token.
- **OSINT response shape:** modules return `{ module, risk, data }`.

### Authentication
- **POST** `/api/auth/login`
  - Purpose: authenticate an operator and return a JWT.
  - Typical usage: frontend login screen.

### OSINT Toolkit
- **GET** `/api/osint/:module?target=...`
  - Purpose: run an OSINT module by name with a target string.
  - Notes:
    - Execution is time-limited to prevent hanging requests.
    - Results may be cached for responsiveness.
  - Example module keys (as used by the UI): `alias-finder`, `email-validator`, `phishing-detect`, `phone-investigator`, `leak-check`, `google-dorking`, `asset-radar`.

### Scanning / Recon
- Endpoints for scan execution and retrieval are documented in `openapi.yaml`.
  - Purpose: run domain reconnaissance and return structured scan snapshots.
  - Persistence: scan snapshot JSON is stored for History browsing.

### History
- Endpoints for listing and deleting saved scan/OSINT records are documented in `openapi.yaml`.
  - Purpose: support auditability and repeat investigations.
  - Features: filters and safe deletion of stored entries.

### Threat Map
- **WebSocket** `/ws/threat-map`
  - Purpose: push real-time threat events to the UI.
- **HTTP fallback**
  - Purpose: provide polling access when WebSocket connectivity is unavailable.

