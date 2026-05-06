## LEKIRRAX: An AI-Driven OSINT-Based Cyber Threat Intelligence and Analytics Sentinel System Wiki

LekirraX is an Advanced OSINT & Cyber Threat Intelligence platform that combines domain reconnaissance, modular OSINT workflows, a live cyber-threat map, and history/audit features in one system.

This Wiki provides deeper documentation than the repository README and is intended for project reporting, maintainers, and future contributors.

## Contents
- [Project Overview](Project-Overview)
- [Page Explanation](Page-Explanation)
- [Architecture](Architecture)
- [Technology Stack](Technology-Stack)
- [MariaDB Database](MariaDB-Database)
- [Development Plan](Development-Plan)
- [Project Management](Project-Management)
- [Key Design Decisions](Key-Design-Decisions)
- [API Specifications](API-Specifications)
- [Resources](Resources)
- [Issue Breakdown](Issue-Breakdown)

## Quick Notes
- The backend is a Node.js + Express API with JWT protection and MariaDB persistence.
- The frontend is a React + Vite application with “Pretty” views for readability and “Raw JSON” for verification.
- Optional providers (AI and OSINT enrichment) are enabled only when API keys are configured. See `.env.example` in the repository root.

