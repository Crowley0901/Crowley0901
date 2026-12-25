# Anthony Solano Araya

**Software development · Data automation · IT solutions**  
Costa Rica · Open to opportunities

[Professional portfolio](https://crowley0901.github.io/) · [LinkedIn](https://www.linkedin.com/in/anthony-solano-b195a522a/)

I am a technology professional with experience in a regulated medical technology environment, operational reporting, and prior software development. My portfolio focuses on practical business workflows, data quality, and support operations. I'm currently strengthening my software engineering skills through software development, code review, testing, debugging, and deployment.

## Featured projects

| Project | What it solves | Explore |
| --- | --- | --- |
| **DataFlow** | Profiles and cleans CSV/Excel datasets, flags statistical anomalies, and exports an audit trail. | [Source](https://github.com/Crowley0901/DataFlow) · [Live demo](https://dataflow-8vegbzynsmcexdzukkvqr4.streamlit.app) · [Tests](https://github.com/Crowley0901/DataFlow/actions) |
| **Enterprise Manager** | Tracks inventory, sales, and stock movements with transactional consistency and duplicate-sale protection. | [Source](https://github.com/Crowley0901/EnterpriseManager) · [Live demo](https://enterprisemanager.onrender.com) · [Tests](https://github.com/Crowley0901/EnterpriseManager/actions) |
| **SmartDesk** | Classifies support tickets using local NLP, retrieves knowledge-base articles, and records human review decisions. | [Source](https://github.com/Crowley0901/SmartDesk) · [Live demo](https://smartdesk-f25s.onrender.com) · [Tests](https://github.com/Crowley0901/SmartDesk/actions) |

These are portfolio projects with fictional demonstration data. The December 2026 development test results recorded **34 passing automated tests** (10 for DataFlow, 9 API + 2 browser for Enterprise Manager, and 11 API/NLP + 2 browser for SmartDesk). See each project's Actions page for its current test results. The free demos may take a moment to wake up.

## Currently building

**[Enterprise Manager 2.0 — Operations Platform](https://github.com/Crowley0901/EnterpriseManager/pull/1)** · active alpha development

Expanding the original inventory demo into a branch-aware operations system: authenticated users and permissions, multi-line sales and supplier receipts, cash shift reconciliation, and audit history. [Architecture and local setup](https://github.com/Crowley0901/EnterpriseManager/tree/v2/operations-platform/v2). Alpha.2 adds atomic inter-branch transfers, partial returns and cash refunds, retry-safe expenses and versioned migrations. It passed **39 API/integration tests and 3 browser workflows** in [GitHub Actions](https://github.com/Crowley0901/EnterpriseManager/actions/runs/51394764070). [Verified screenshots](https://github.com/Crowley0901/EnterpriseManager/tree/v2/operations-platform/v2/docs/screenshots). Alpha.3 adds daily net-sales reporting, return-only dates and branch-scoped CSV export. **44 API/integration tests and 4 browser workflows** passed in [GitHub Actions](https://github.com/Crowley0901/EnterpriseManager/actions/runs/51722236187). The original live demo remains available.

**[DataFlow 2.0 — Pipeline Workbench](https://github.com/Crowley0901/DataFlow/pull/1)** · active alpha development

A local, declarative ETL engine with CSV/XLSX/read-only SQLite adapters, typed validation contracts, quarantine, quality gates, checksummed artifacts, run history and offline reports. [Architecture and setup](https://github.com/Crowley0901/DataFlow/tree/v2/pipeline-workbench/v2) · Alpha.2 adds a transactional, quality-gated SQLite destination with replay protection. Alpha.3 adds durable named interval schedules, atomic claims, bounded retries and quality drift review. **50 automated tests plus scheduling/publication smoke checks** passed in [GitHub Actions](https://github.com/Crowley0901/DataFlow/actions/runs/51721585446). The original Streamlit demo is unchanged.

**[SmartDesk 2.0 — Service Operations](https://github.com/Crowley0901/SmartDesk/pull/1)** · active alpha development

Bilingual local support triage, incident state machine, agent handoffs, SLA deadlines and read-time escalation, optimistic concurrency and auditable human decisions. [Architecture and local setup](https://github.com/Crowley0901/SmartDesk/tree/v2/service-operations/v2) · Alpha.2 adds a persistent SLA escalation inbox, local transactional delivery, read acknowledgments and paginated history. **34 API/service/NLP tests and 3 browser workflows** passed in [GitHub Actions](https://github.com/Crowley0901/SmartDesk/actions/runs/51721943125). [Verified interface screenshots](https://github.com/Crowley0901/SmartDesk/tree/v2/service-operations/v2/docs/screenshots). This local alpha requires real authentication before public deployment.

The current v2 milestones have **135 passing automated tests and browser workflows** across three verified runs (48 + 50 + 37). They remain development branches; the v1 demos above are still the publicly deployed versions.

## Engineering focus

- **Data:** Python, Pandas, Streamlit, Plotly, Excel, Power Query, Power Pivot
- **Web & APIs:** FastAPI, JavaScript, REST, JSON
- **Storage:** SQL, SQLite
- **Quality & delivery:** automated testing, Playwright, Git, GitHub Actions, Docker
- **Prior software experience:** Java, PHP, Django

I value clear documentation, reproducible workflows, input validation, audit trails, and honest descriptions of demo limitations.

## Professional background

| Organization | Role |
| --- | --- |
| Casa Bella | Restaurant administration and technology workflows — October 2026 |
| Align Technology | CAD Designer — June 2023 |
| Kareya | Software development — December 2020 |
| Immerso | Interactive 360 experience development — September 2020 |

Technical Secondary Diploma in Business Informatics · Cisco CCNA coursework, Modules 1 & 2

**Languages:** Spanish (native) · English (advanced) · Portuguese (basic)
