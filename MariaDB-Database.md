# Database (MariaDB)

LekirraX uses **MariaDB** as its primary persistence layer to ensure every investigation is stored, repeatable, and auditable. Instead of showing scan results only once, the system saves both high-level summaries and detailed evidence so operators can review findings later from the History page.

---

## Why MariaDB is Used

| Feature | Description |
|---------|-------------|
| **History & Audit Trail** | Keeps a permanent record of scans and OSINT investigations (target, timestamp, and results) |
| **Fast Investigation Workflow** | Supports searching, filtering, and pagination to handle large datasets efficiently |
| **Structured + Flexible Storage** | Stores structured tables (systems, ports, firewalls) and saves full scan snapshots as JSON for complete reconstruction |

---

## Database Connection Design

- Backend connects using a **connection pool** (up to 20 connections) for optimizing multiple requests
- DB connection settings are sourced from **environment variables**:
  - `DB_HOST`
  - `DB_PORT`
  - `DB_USER`
  - `DB_PASSWORD`
  - `DB_NAME`
- Ensures consistent deployment across different environments

---

## Schema Overview (What is Stored)

| Table | Purpose |
|-------|---------|
| `scans` | Main Web-Check scan record (target + timestamp + stored scan snapshot JSON) |
| `ai_analysis` | Threat score (1–10) + executive summary + structured vulnerabilities/remediation |
| `firewalls` | WAF/firewall detection results linked to a scan |
| `systems` | Discovered systems/subdomains/IP enrichment + risk scoring |
| `ports` | Open ports linked to each discovered system |
| `osint_results` | OSINT module results linked to a scan (module, risk, result JSON) |
| `osint_activity` | OSINT audit log (who ran what, on which target, when) with optional encrypted payload |
| `users` | Operator identity (admin/analyst) metadata |
| `user_interactions` | Tracks interactions for recommendation engine (view/click/resolve/etc.) |
| `recommendation_cache` | Cached recommendations per user for fast dashboard rendering |

*Table 1: Schema Overview*

<div align="center">
  <img width="800" alt="MariaDB LekirraX Schema" src="https://github.com/user-attachments/assets/becf160e-7529-4f30-9cb8-f411cff604f3" />
</div>


---

## Data Categories

### Scan Records (`scans`)
- Stores the scan target and timestamp
- Saves a snapshot JSON (`page_content`) to display a full scan summary, even if underlying modules change over time

### Infrastructure Findings

| Table | Description |
|-------|-------------|
| `systems` | Discovered hosts, subdomains, IPs, along with geolocation and risk scoring |
| `ports` | Lists open ports associated with each discovered system |
| `firewalls` | Indicates whether a firewall or WAF was detected, along with related indicators |

### AI Security Report (`ai_analysis`)
- Stores threat score (1–10), executive summary, vulnerabilities list, and remediation list
- Links back to the scan (`scan_id`), ensuring it appears in both Scan Results and History

### OSINT Intelligence

| Table | Description |
|-------|-------------|
| `osint_results` | Stores module outputs linked to scans (e.g., AliasFinder, LeakCheck results) |
| `osint_activity` | Logs audit trail of OSINT module usage (who ran which module, on which target, when, sources, risk level, and optional encrypted payload) |

### User & Recommendation Features

| Table | Description |
|-------|-------------|
| `users` | Metadata for user accounts (authentication/demo, with future expansion potential) |
| `user_interactions` + `recommendation_cache` | Tracks analyst behavior and stores cached recommendations to enhance future workflows |

---

## How Scans are Saved (Data Integrity)

LekirraX ensures scan integrity by saving completed scans using a **single database transaction**:

1. Insert scan record
2. Insert firewall
3. Insert AI analysis
4. Insert systems
5. Insert ports
6. Commit

> This approach ensures the database does not contain "half-written" scans in the event of a failure during the process.

---

## Performance and Usability (History Queries)

### Indexes
- Implemented to support fast history browsing

### History Endpoints Support
- Search by target keyword
- Date range filtering
- Sorting and pagination to navigate large datasets

### API Features
- Returns derived counts (e.g., `systems_count`, `osint_count`)
- UI can display quick scan summaries without heavy client-side processing

---

## Security Considerations

| Consideration | Description |
|---------------|-------------|
| **Encrypted Payloads** | Sensitive OSINT payloads can be stored in encrypted form if an encryption key is configured, minimizing risk if the database is exposed |
| **Environment Variables** | Secrets (DB password, encryption keys, API keys) are stored in an `.env` file and not hardcoded in source code |

---

*This ensures enhanced security and flexibility across deployments.*