Here's a clean, GitHub Wiki-ready version of your documentation. You can copy and paste this directly into your wiki (Markdown format).

---

# 4. Page Explanation

## 4.1 Login / Access Page (LekirraX Access)

<div align="center">
  <img width="800" alt="Login Page" src="https://github.com/user-attachments/assets/3994594b-2d61-481f-bf3d-083246d79ca7" />
</div>
<br />

The **Login / Access Page** is the gateway to the LekirraX Security Center. Its main function is to ensure that only authenticated operators can access critical features such as the dashboard, scans, OSINT results, and scan history.

### What the User Sees
- A minimal login interface featuring:
  - **Operator ID** (username) input field
  - **Access Code** (password) input field
  - **LOGIN button** – changes to "AUTHENTICATING..." during submission
  - An inline error area that displays clear messages if authentication fails

### What Happens When "LOGIN" Is Pressed
- The frontend sends credentials to the backend authentication endpoint: `POST /api/auth/login`
- **If credentials are valid:**
  - Backend returns an authenticated JWT token and operator profile (id/username/role)
  - App unlocks protected pages (dashboard, scan results, OSINT, history)

### Security and Control Features
- **JWT-based authentication** protects all API routes (Bearer token)
- **httpOnly cookie** storage (secure against JavaScript access) with `sameSite=lax` to reduce CSRF risk
- **Concurrency limit** – returns "system capacity reached" if too many users are logged in simultaneously

### Failure Cases
| Scenario | UI Behavior |
|----------|--------------|
| Wrong username/password | Displays "Invalid credentials" message |
| System capacity reached | Displays "Maximum operators allowed" |
| Network/API failure | Displays generic "Failure" message, stays on login page |

> **Note:** In the current demo build, login logic is a simple check (designed for hackathons). The production version will use database-backed authentication with hashed passwords.

---

## 4.2 Dashboard / Cyber Intelligence Center Page

<div align="center">
  <img width="800" alt="Picture2" src="https://github.com/user-attachments/assets/3c8132ad-4c77-4dfd-8066-ada4839dd30e" />
</div>
<br />


The **Dashboard / Cyber Intelligence Center Page** serves as the main operations hub, offering operators a quick "at-a-glance" view of security intelligence features.

### Purpose
- **Landing page after login** – operators land here immediately after authentication
- **Quick navigation** into core workflows:
  1. **Web-Check** – deep technical reconnaissance for domains/infrastructure
  2. **OSINT Toolkit** – identity and digital footprint investigation tools
- Displays live threat feed and visual threat map (SOC experience)

### Key Sections

#### Top Navigation Bar
- Shows "LEKIRRAX | Cyber Intelligence Center"
- Shortcuts: Live Threat Feed, History, Logout

#### Quick Action Cards
| Card | Function |
|------|----------|
| Web-Check | Domain/infrastructure scan (DNS/SSL/headers/WAF/WHOIS/ports) |
| OSINT Toolkit | Alias checking, leak checks, asset discovery, etc. |

#### Threat Filter
Filter options by category:
- ALL – all threats
- DDoS – Distributed Denial-of-Service attacks
- Phishing – phishing attempts
- Malware – malware incidents
- SQL Injection – SQL injection attempts
- Brute Force – brute force attacks

#### Threat Map + Live Feed Panels
- **Threat Map** – visual display of events/nodes geographically
- **Live Feed** – system log panel streaming updates continuously
- **Node Statistics** – threat level, active sensors, encryption state, uptime

### How It Works (High Level)
- Dashboard retrieves threat-map data via standard API requests
- WebSocket stream provides near real-time UI updates (no page refresh needed)
- History connects to stored scans and OSINT activities in the database

### Why This Matters
The dashboard separates:
- **Monitoring** → Live threat feed and threat map
- **Investigation** → Web-Check and OSINT Toolkit
- **Auditability** → History of previous scans and OSINT activities

---

## 4.3 Scanning / Recon In-Progress Page

<div align="center">
  <img width="800" alt="Picture3" src="https://github.com/user-attachments/assets/65de14f5-1f86-4bce-85ea-84fc84aef1f6" />
</div>
<br />


The **Scanning / Recon In-Progress Page** is displayed while LekirraX runs a Web-Check reconnaissance scan on a target domain.

### Purpose
- Communicates that the scan is running (prevents confusion about frozen state)
- Shows current target being analyzed
- Displays live progress message (e.g., "scanning open ports TCP/UDP")
- Provides **Cancel Scan** action

### What the Scan Does at This Stage
- Checks connectivity and infrastructure signals
- Identifies exposed services (ports)
- Collects security indicators (summarized in results page and stored in history)

### How Cancellation Works
- Recon tasks can take significant time
- Scan pipeline checks for cancellation signals during execution
- Uses abort checks like `throwIfAborted(signal)` for clean stops at defined checkpoints

### Why This Improves UX
- Prevents repeated clicks and duplicate scans
- Gives confidence that scan is progressing
- Provides control with ability to cancel and clear visibility into current execution step

> **Importance:** Identifies open ports (common attacker entry points) for securing network infrastructure before vulnerabilities can be exploited.

---

## 4.4 History Page (Web Check + OSINT)

<div align="center">
  <img width="800" alt="Picture4" src="https://github.com/user-attachments/assets/90927f95-f5e3-48e5-a53d-13fefcffed59" />
</div>

<div align="center">
  <img width="800" alt="Picture5" src="https://github.com/user-attachments/assets/a7be406b-cdee-4a37-b3d1-3352a1bd3fce" />
</div>

<br />

The **History Page** serves as the project's audit trail and investigation archive, allowing operators to review past scans, verify findings, and repeat investigations.

### Purpose
- Store and display all completed Web-Check scans and OSINT investigations
- Support analyst workflow: **search → filter → open details → re-run**
- Provide traceability for reporting (target, timestamp, risk level, evidence)

### Main Features

#### Tabs
| Tab | Content |
|-----|---------|
| Web Check | Infrastructure/security scan results (DNS, SSL, ports, headers, WAF, WHOIS) |
| OSINT | OSINT activity logs and results |

#### Search + Filters
- Search by target (domain/IP)
- Filter by date range (From/To)

#### Sorting + Pagination
- Sort results (e.g., by date)
- Navigate pages for large datasets

#### Key Columns (Web-Check)
| Column | Description |
|--------|-------------|
| Date / Target | When and what was scanned |
| Threat | Final severity score (1–10) from AI analysis or fallback |
| WAF | Indicates if firewall/WAF was detected |
| Systems / OSINT | Count of summaries linked to that scan |

#### Actions
- **Details** – Opens full scan record
- **Re-run** – Launches same target again to compare changes over time

### Details Drawer (Right Panel)
When "Details" is clicked, a side panel opens with:
- **Scan Metadata** – target, timestamp, threat score, WAF status
- **AI Summary** – risk assessment (indicates if AI was unavailable)
- **Scan Result (Formatted)** – structured evidence including:
  - Discovered systems/subdomains with risk levels
  - Port exposure highlights
  - OSINT links/results (if available)

### Why This Page Is Important
Turns LekirraX from a "one-time scanner" into a full investigation platform:
- Results stored in long-term archive
- Evidence readable and structured for easy analysis
- Simple re-checking for validation and reporting

---

## 4.5 Scan Input Page (Target Entry)

<div align="center">
  <img width="800" alt="Picture6" src="https://github.com/user-attachments/assets/7ca3f7a4-d216-49a4-a907-64f578bc130f" />
</div>
<br />


The **Scan Input Page** is the starting point for investigations, allowing operators to enter a target and choose the analysis path.

### Purpose
- Capture a domain or IP target for analysis
- Provide quick actions for two main workflows

### Key Elements

#### Target Input Field
- Accepts domain names or IP addresses
- Helper message: "Press Enter to start scan"

#### History Shortcuts
- Quick access to recent scan targets
- "Clear all" option to remove stored local search history

#### Primary Actions
| Action | Function |
|--------|----------|
| Start Scan (green) | Executes recon pipeline, creates new scan record |
| Deep OSINT Investigation (blue) | Opens OSINT tools directly (no full recon scan) |

### Why This Page Matters
- Simplifies analyst workflow: **Enter target → choose scan type → get results**
- Keeps interface focused (minimizes steps – essential for demo evaluations)
- History shortcuts allow faster repeat checks

---

## 4.6 OSINT Intelligence Gathering Page

<div align="center">
  <img width="800" alt="Picture7" src="https://github.com/user-attachments/assets/54b1d312-a9e6-4619-8b2d-31a76b488aca" />
</div>
<br />

The **OSINT Intelligence Gathering Page** is the dedicated console for OSINT investigations, allowing operators to select a specific module, input a target, and run focused intelligence checks.

### Purpose
- Provide modular OSINT workflow (each investigation type runs independently)
- Support quick, targeted analysis focusing on identities and digital footprints

### Key Elements

#### Left Module Panel
List of OSINT tools:
- Phishing Detection
- Email Validation
- Phone Investigation
- Username Checker
- Credential Leak
- Google Dorking

#### Target Input Field
- Enter target for analysis (domain, IP, email, etc.)

#### Analyze Button
- Executes selected OSINT module and returns results

### How It Works
1. Each module sends request to backend OSINT endpoint
2. Backend runs corresponding OSINT routine
3. Gathers data from relevant OSINT sources
4. Returns structured results
5. Results logged to database (accessible from History)

### Why This Page Is Important
- Separates identity-focused OSINT from infrastructure scanning (real SOC practice)
- Improves speed and clarity – one focused investigation at a time

---

### 4.6.1 Phishing Detection (OSINT Toolkit)

<div align="center">
  <img width="800" alt="Picture8" src="https://github.com/user-attachments/assets/e766f39f-43c9-49ea-9da4-df3f4e090fb4" />
</div>
<br />

Phishing Detection is a lightweight OSINT triage feature to quickly assess whether a target domain or URL appears suspicious.

#### How It Works (Pipeline)

1. **Input** – Domain or URL (e.g., `https://example.com`)

2. **Keyword Heuristic** – Scans target string for phishing-related terms:
   - `login`, `verify`, `secure`, `account`, `update`, `banking`, `signin`

3. **SSL/TLS Check** – Attempts TLS connection (port 443), extracts certificate info
   - Missing/invalid SSL = phishing risk signal

4. **Reputation Placeholders (Simulated)** – Fields marked as simulated (offline-friendly)

#### Scoring & Risk Level
- **Phishing score (0–100)** based on heuristics
  - Suspicious if keywords found OR SSL invalid/missing
  - Score increases with more hits/signals
- **Risk levels:** Low, Medium, High, Critical

#### Limitations
- Heuristic-based (may have false positives/negatives)
- No full page crawling, content similarity, or real-time blacklist lookups
- Simulated fields are placeholders for future integrations

---

### 4.6.2 Email Validation (OSINT Toolkit)

<div align="center">
  <img width="800" alt="Picture9" src="https://github.com/user-attachments/assets/1d12bc0a-23ce-4f7a-93cc-083d46841a97" />
</div>
<br />

Helps analysts quickly assess email address validity and domain email configuration.

#### How It Works (Pipeline)

1. **Input** – Email address (e.g., `name@example.com`)

2. **Syntax Validation** – Standard pattern check (must contain @ and valid domain)

3. **Disposable Email Detection** – Compares domain against known temporary providers (Mailinator, 10MinuteMail, etc.)

4. **MX Record Lookup** – DNS query for MX records (indicates email readiness)

#### Risk Scoring
| Risk | Condition |
|------|-----------|
| High | Domain flagged as disposable |
| Medium | Domain has no MX records (cannot receive email) |
| Low | Otherwise |

#### Limitations
- Validates format and DNS config only (no mailbox ownership verification)
- Disposable detection = heuristic list (not comprehensive real-time)
- Breach count is a placeholder

---

### 4.6.3 Phone Investigation (OSINT Toolkit)

<div align="center">
  <img width="800" alt="Picture10" src="https://github.com/user-attachments/assets/e0bdb53a-3d04-4d9b-a0cf-8cecf640f214" />
</div>
<br />

Performs safe OSINT-style analysis on phone numbers.

#### How It Works (Pipeline)

1. **Input & Normalization** – Select country code or provide +number

2. **Validation & Formatting** – Determines:
   - **Possible:** Length/pattern plausible for region
   - **Valid:** Matches known numbering plans
   - **Type:** Mobile, fixed line, or VoIP
   - **Standard Formats:** E.164, international, national

3. **Region Metadata Extraction** – Country ISO code and calling code

4. **Optional Enrichment** – Carrier name, time zones, geographical description (requires Python helper)

#### Limitations & Ethics
Does NOT reveal:
- Identity of owner
- Exact location
- Ownership information

May be unavailable: carrier/timezone data due to metadata gaps, ported numbers, or enrichment disabled

---

### 4.6.4 Username Checker (Alias Finder)

<div align="center">
  <img width="800" alt="Picture11" src="https://github.com/user-attachments/assets/abafe2bb-0359-44b0-ad34-8ea44763359c" />
</div>
<br />

Quickly checks if a username exists across multiple popular platforms.

#### How It Works (Pipeline)

1. **Input** – Username (e.g., `idealpropertygroup`)

2. **Platform Enumeration** – Builds profile URLs for:
   - Twitter/X, Facebook, Instagram, LinkedIn, TikTok, YouTube, Reddit, GitHub, Snapchat, Twitch, Discord, Telegram

3. **HTTP Verification** – Classifies using:
   - HTTP status codes (404 = not found)
   - Redirect/captcha detection
   - Light HTML sniffing for platforms returning 200 OK on non-existent profiles

4. **Performance Controls** – Small concurrency pool, strict timeouts

#### Result Classification
| Status | Description |
|--------|-------------|
| Taken | Profile likely exists |
| Available / Not Found | Profile does not exist |
| Rate-limited | Platform blocked request (429, captcha, challenge pages) |
| Error | Network or unexpected failure |

#### Risk Level (Triage)
- More platform matches = broader footprint = potentially higher exposure
- Prioritization signal – not proof of malicious activity

#### Limitations
- Rate-limiting/captchas may cause "Rate-limited" results
- False positives/negatives due to redirects, localization, UI changes
- Uses only public endpoint signals (no credentialed logins)

---

### 4.6.5 Credential Leak (Leak Check)

<div align="center">
  <img width="800" alt="Picture12" src="https://github.com/user-attachments/assets/09538264-c5e9-4738-bf4d-08adb4d4cced" />
</div>
<br />


Identifies early indicators that an identity may be associated with previously exposed data.

#### How It Works (High Level)

1. **Input** – Target identifier (email address or username)

2. **Return Data** – Summary of breach indicators:
   - Total breaches linked to target
   - Latest breach date
   - Exposed data types (email, password hashes, IP addresses)
   - Paste hits (mentions in leak repositories)
   - Sources (breach collections/providers)

#### Security and Ethical Handling
- **Defensive remediation only**
- **Does NOT retrieve passwords in plaintext** – reports only indicators and categories

#### Current Implementation Note
> Returns static/mock breach indicators (placeholder data). Risk label is fixed. Serves as safe baseline – can be extended with real breach-intelligence integrations.

---

### 4.6.6 Google Dorking (OSINT Toolkit)

<div align="center">
  <img width="800" alt="Picture13" src="https://github.com/user-attachments/assets/49c8fbb0-1916-41da-97c0-346f8f6d4613" />
</div>
<br />

Uncovers publicly exposed information by generating advanced Google search queries ("dorks").

#### How It Works (Pipeline)

1. **Input** – Target domain (or URL)

2. **Target Normalization** – Extracts hostname/domain, scopes with `site:target`

3. **Query Generation** – Produces curated set of dorks with:
   - Name (what the dork looks for)
   - Query string (Google search operators)
   - Short description
   - Clickable Google search URL

#### Operators Used / Supported
| Operator | Purpose |
|----------|---------|
| `site:` | Restricts to target domain |
| `intitle:` | Matches specific page titles |
| `inurl:` | Finds specific paths |
| `ext:` / `filetype:` | Locates specific file types |
| `OR` | Combines multiple extensions |

#### Limitations
- **No Google scraping** – generates queries and provides links for manual review (safer, avoids ToS violations)
- Results depend on what Google indexes (not everything exposed is searchable; some content may be cached/outdated)

---

## 4.7 Scan Results Page (Web Check + OSINT + AI Report)

<div align="center">
  <img width="800" alt="Picture14" src="https://github.com/user-attachments/assets/ba301d7b-7016-4b22-b8c4-d2e9da8e74af" />
</div>

<div align="center">
  <img width="800" alt="Picture15" src="https://github.com/user-attachments/assets/d1f51ae4-f1a3-4212-b228-899847a6eb68" />
</div>

<div align="center">
  <img width="800" alt="Picture16" src="https://github.com/user-attachments/assets/06ae8d9a-42db-4d40-a1b3-89cf9b25e028" />
</div>

<div align="center">
  <img width="800" alt="Picture17" src="https://github.com/user-attachments/assets/0c503058-ec03-48ec-9a6c-1d7dc7111099" />
</div>

<div align="center">
  <img width="800" alt="Picture18" src="https://github.com/user-attachments/assets/2ca4bac4-96e8-48a5-86b7-fb6f2a124f06" />
</div>
<br />

The **Scan Results Page** presents the complete outcome of a security scan, combining three layers of intelligence.

### Purpose
- Show final threat level with clear executive summary
- Present technical findings (infrastructure, headers, SSL, DNS, ports, WAF)
- Display OSINT intelligence from multiple modules

### Main Sections

#### 1. Executive Summary (Top)
- Overall **Threat Level** score (1–10)
- SOC-style summary
- Fallback summary if AI unavailable (quota limits)
- Actions: **Download report**, **Print/Save PDF**

#### 2. Infrastructure & Network
| Item | Description |
|------|-------------|
| Host & Infrastructure | Server location, IP address, ISP, geolocation |
| Firewall/WAF | Indicates if WAF detected |
| Open Ports | Exposed services (e.g., 22/SSH, 80/HTTP, 443/HTTPS) |

#### 3. Domain & DNS
- DNS records, name servers, DNSSEC status
- Subdomains discovered during reconnaissance

#### 4. Web & Security
- **SSL Certificate** – validity details
- **HTTP Security Headers** – CSP, HSTS, X-Frame-Options (highlights missing protections)
- **Cookies Analysis** – security flags/misconfigurations

#### 5. Governance & Discovery
- **WHOIS Registration** – details and status
- **robots.txt / Sitemap** – presence check
- **security.txt** – security contact/policy visibility

#### 6. Metadata & Reputation
- **Social Tags** – OpenGraph and Twitter metadata
- **Blocklist Reputation** – summary

#### 7. OSINT Intelligence Cards
- Each card presents results from different OSINT modules:
  - AssetRadar, AliasFinder, LeakCheck, GeoSpy, CodeHunter
- Highlights risk level and key findings (with details view for deeper inspection)

### Why This Page Is Important
- Transforms raw recon data into an examiner-friendly report
- Supports both high-level decision-making (threat score + summary) and technical validation
- Export options make it practical for documentation and audit reporting

### Additional Information
| Field | Description |
|-------|-------------|
| Scan ID and Revision | Unique ID (e.g., Scan ID: 149) and revision number for tracking changes |
| Service Quota Exceeded | Indicates AI analysis unavailable (affects analysis depth) |
| Scan Heuristics | Indicates deterministic heuristics used instead of AI |

---
