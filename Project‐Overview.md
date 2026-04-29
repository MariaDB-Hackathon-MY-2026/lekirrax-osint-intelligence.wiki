## Project Overview

LekirraX is an Advanced OSINT & Cyber Threat Intelligence platform built to support cybersecurity investigations with fast triage, clear reporting, and historical traceability. It provides a unified interface to run reconnaissance scans on domains, execute modular OSINT investigations (usernames, emails, phone numbers, phishing indicators, dorking queries, and more), and visualize threat activity through a live threat map.

### Goals
- Reduce investigation time by consolidating multiple workflows in one application.
- Present results in a human-friendly format while keeping raw evidence accessible.
- Support repeatable analysis via stored history (scans + OSINT runs) and auditability.
- Allow optional enrichment via external providers without making them mandatory.

### Core Capabilities
- **Deep Web Scanning (Recon):** DNS, SSL/TLS, headers, ports, and related asset discovery.
- **OSINT Toolkit:** Modular runners such as Username Checker (Alias Finder), Email Validation, Phishing Detection, Phone Investigation, Credential Leak indicators, and Google Dorking query generation.
- **Live Cyber-Threat Map:** WebSocket-based real-time feed with HTTP fallback.
- **History & Audit:** Saved results, filters, and delete support for data hygiene.

### “Pretty” vs “Raw JSON” Results
To balance usability and transparency, the UI provides:
- **Pretty view:** Structured cards, indicators, and readable summaries for analysts.
- **Raw JSON view:** Full structured payload for verification, exporting, and debugging.

