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

## Currently building — verified v2 milestones

These development branches extend the public demos into more complete local systems. Each is documented, tested and available for source review. The public links above still point to v1.

| Project | Current milestone | Verified checks | Explore |
| --- | --- | --- | --- |
| **Enterprise Manager 2.0 · alpha.8** | Branch-scoped POS, inventory, purchasing, returns, cash reconciliation, authenticated roles, reporting and CSV export. Optional PostgreSQL 16, verified SQLite backup/recovery, transactional migration with row verification, rehearsal and identity preservation; physical stock counts, atomic adjustments, and purchase orders with partial deliveries, cancellation and linked receipt evidence. | 75 SQLite/API + 6 PostgreSQL-specific + 7 Chromium workflows; 59 operations also tested on PostgreSQL. | [Source & architecture](https://github.com/Crowley0901/EnterpriseManager/tree/v2/operations-platform/v2) · [Screenshots](https://github.com/Crowley0901/EnterpriseManager/tree/v2/operations-platform/v2/docs/screenshots) · [CI](https://github.com/Crowley0901/EnterpriseManager/actions/runs/52575957968) |
| **DataFlow 2.0 · alpha.9** | Declarative ETL, typed contracts, quality gates, verified run history, transactional append and business-key merge with publication history, durable schedules, typed visual contract editor and browser schedule administration with immutable contracts, scoped execution and attempt history; schema-checked Enterprise Manager and SmartDesk interoperability, plus a reconciled operational analytics dashboard with verified lineage. | 82 engine + 23 workbench/API + 7 Chromium + 4 producer-backed integration checks. | [Source & architecture](https://github.com/Crowley0901/DataFlow/tree/v2/pipeline-workbench/v2) · [Screenshots](https://github.com/Crowley0901/DataFlow/tree/v2/pipeline-workbench/v2/docs/screenshots) · [CI](https://github.com/Crowley0901/DataFlow/actions/runs/52603609233) |
| **SmartDesk 2.0 · alpha.9** | Bilingual support triage, controlled incident lifecycle, persistent SLA escalation, revocable authenticated sessions, admin/agent/viewer roles, team-scoped authorization, browser-based account administration, audited password recovery, team-scoped incident search, filtering, pagination and metrics, guarded membership changes, versioned team SLA policies, scoped CSV export, and shared support knowledge with append-only article revisions and immutable links to incidents. | 82 API/service/NLP + 10 Chromium workflows. | [Source & architecture](https://github.com/Crowley0901/SmartDesk/tree/v2/service-operations/v2) · [Screenshots](https://github.com/Crowley0901/SmartDesk/tree/v2/service-operations/v2/docs/screenshots) · [CI](https://github.com/Crowley0901/SmartDesk/actions/runs/52602977992) |

**296 distinct passing automated tests and browser workflows** across the three v2 milestones (88 + 116 + 92), plus 59 operation tests repeated on PostgreSQL. Results refer to the linked GitHub Actions runs, not to production deployments. [Cross-project integration](https://github.com/Crowley0901/DataFlow/tree/v2/pipeline-workbench/v2#operational-data-interoperability-alpha-8) verifies that authenticated operational CSV exports can be validated and published into a shared SQLite database. The [operational analytics panel](https://github.com/Crowley0901/DataFlow/tree/v2/pipeline-workbench/v2#verified-operational-analytics-alpha-9) reconciles the exact published records and reports separate financial and SLA scopes. All examples use fictional data. The alpha documentation describes current limitations, including local-only operation, database migration boundaries and the absence of production deployment verification.

## Engineering focus

- **Data:** Python, Pandas, Streamlit, Plotly, Excel, Power Query, Power Pivot
- **Web & APIs:** FastAPI, JavaScript, REST, JSON
- **Storage:** SQL, SQLite, PostgreSQL 16 (portfolio project)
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
