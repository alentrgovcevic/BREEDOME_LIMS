# BREEDOME — Distributed Genome-Editing LIMS 🧬🗄️

**A laboratory information management system for a four-node, Novo Nordisk Foundation–funded crop genome-editing infrastructure (2026–2031).** Systems design, access control, and lab-workflow modelling across four Danish universities.

![status](https://img.shields.io/badge/status-in%20active%20build-orange)
![platform](https://img.shields.io/badge/platform-Claris%20FileMaker%202025%20Server-informational)
![scope](https://img.shields.io/badge/scope-4%20university%20nodes%20%C2%B7%205%20years-success)

> **Status:** in active build. This repository holds the architecture, ERD, FileMaker script pseudocode, and deployment design for the platform that runs all four BREEDOME nodes.

## What it is
A single, role-aware system covering the full genome-editing facility workflow — constructs & strains, oligos, plants & seeds, equipment/assets, personnel, and reagent ordering & budgets — shared across:
1. Reagent Development & Validation (AU MBG, Aarhus)
2. Tissue Culture Optimisation (KU PLEN, Copenhagen)
3. High-Throughput Editing (AU Agroecology)
4. Genotyping & Editing Validation (AAU, Aalborg)

## Architecture
```mermaid
flowchart TD
  subgraph Access["Access layer"]
    PRO["FileMaker Pro (desktop)"]
    WEB["WebDirect (browser)"]
    GO["FileMaker Go (iPad)"]
    PORTAL["Claris Studio customer portal"]
  end
  PRO --> SRV
  WEB --> SRV
  GO --> SRV
  PORTAL --> SRV
  SRV["FileMaker Server 2025 · single file, privilege-set RBAC"] --> DB[("Modules: constructs · oligos · plants/seeds · assets · personnel · ordering")]
  SRV --> AUTH["External auth (OAuth/OIDC) for staff"]
  SRV --> ROBO["RoboPrint robot client → PDFs"]
  SRV --> MAIL["Scheduled SMTP (expirations, orders)"]
  INSTR["Instruments: Opentrons, TapeStation"] --> SRV
```

## Design highlights
- **Single-file, privilege-set access control** — one source of truth with node- and role-scoped visibility (`Hide Object When` + global state), rather than fragile per-node databases.
- **External OAuth/OIDC** for university staff; internal accounts for external customers migrating via Claris Studio.
- **Operational automation** — server-scheduled expiry checks and order emails; a dedicated RoboPrint client for reliable PDF generation.
- **Instrument integration** specs for Opentrons and TapeStation import.
- **Requirements-driven** — design docs, ERD, wireframes, build guide, and acceptance tests (provision → log in → expire → blocked) before implementation.

## Skills shown
Systems architecture · role-based access control · requirements engineering · LIMS / lab informatics · low-code platform engineering (Claris FileMaker) · multi-stakeholder coordination

---
© 2026 Alen Trgovcevic. Built for Aarhus University (Stig U. Andersen lab). Architecture overview shown here.
