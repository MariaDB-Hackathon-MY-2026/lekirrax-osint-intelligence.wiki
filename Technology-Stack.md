## Technology Stack

### Frontend
- **Framework:** React 18
- **Build tool:** Vite
- **Styling:** CSS (dark high-contrast theme with neon accents)
- **Result presentation:** Pretty view + Raw JSON view (export-friendly)
- **Mapping/visualization:** Threat map UI (2D map) with interactive markers

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Auth:** JWT (token-based API access)
- **Security:** rate limiting, request validation, and production hardening behaviors
- **Logging:** Winston
- **Testing:** Vitest

### Database
- **MariaDB:** stores scan history, OSINT results, and analyst activity for auditability
- **Migrations:** repository scripts handle schema updates and bootstrap fields used by History

### Realtime
- **WebSockets (`ws`):** real-time threat map feed with HTTP polling fallback

### Optional Integrations (enabled only when configured)
- **AI/Enrichment:** OpenAI, Exa, Firecrawl
- **Recon/OSINT providers:** Whois provider, AssetRadar enrichment via Censys/Shodan/SecurityTrails/IPInfo (availability depends on API keys and plan limitations)
- **Phone enrichment:** optional Python `phonenumbers` for carrier/timezone/description metadata

