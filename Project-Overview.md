# Project Overview

## Name Origin

The name **LekirraX** was created by combining elements that reflect the core idea of the project in cybersecurity and OSINT.

- **"Lekirra"** – A coined word designed to sound futuristic and slightly complex. It represents the vast and layered nature of the digital world, where information is often hidden, fragmented, and difficult to uncover. It also reflects the idea of deep analysis and structured intelligence gathering.

- **"X"** – Symbolizes the unknown, the hidden, and the extreme. In cybersecurity, "X" often represents unidentified threats, unexplored data, and the challenge of discovering what is not immediately visible.

Together, **LekirraX** represents a platform that focuses on exploring open-source intelligence, analyzing cyber threats, and uncovering hidden risks. The name was chosen because it is unique, memorable, and conveys a strong sense of advanced technology and investigative capability, which aligns with the goal of building an AI-driven cyber threat intelligence platform.

---

## Project Title

**LEKIRRAX: An AI-Driven OSINT-Based Cyber Threat Intelligence and Analytics Sentinel System**

---

## Team Name

LekirraX

---

## Project Description

LekirraX is an advanced, full-stack cybersecurity platform designed to streamline reconnaissance scanning, OSINT enrichment, and the generation of actionable analyst reports.

It allows operators to submit a target domain or URL, which triggers a multi-step recon process involving:
- DNS
- SSL
- Headers
- Ports
- Subdomains
- Firewall signals

Results are then enriched with OSINT modules, optionally generating an AI-powered executive summary, and are stored in MariaDB for easy querying, review, and export.

---

### Problem Solved and Relation to the Hackathon

Cybersecurity teams face challenges in efficiently storing and querying large amounts of recon and OSINT data over time. Typically, teams run repetitive scans on multiple targets, and managing the results can be cumbersome.

LekirraX addresses three main challenges:

| Challenge | Solution |
|-----------|----------|
| Storing results consistently | Ensures data from repeated scans is stored in a structured way |
| Querying historical findings quickly | Facilitates fast retrieval of past results to compare and analyze |
| Converting raw technical output into actionable insights | Transforms detailed recon data into executive summaries for remediation actions |

By leveraging **MariaDB** as the system of record for storing scan snapshots and OSINT activity, LekirraX provides:
- A searchable history
- Pagination for faster queries
- Exportable results for analysis and reporting

---

### Technologies Used

| Category | Technologies |
|----------|--------------|
| **Database** | MariaDB |
| **Backend** | Node.js (ES Modules), Express, WebSockets (ws) |
| **Frontend** | React (Vite), TypeScript |
| **Security Middleware** | Helmet, CORS, Rate Limiting, Joi Validation, JWT |
| **Logging** | Winston, Morgan |
| **Optional Enrichment Providers** | OpenAI, Exa, Firecrawl (disabled if API keys missing) |
| **Testing** | Vitest, Testing Library, JSDOM |