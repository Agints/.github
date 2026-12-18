<p align="center"><img src="assets/banner.png" width="100%" alt="Agints — Custom government software &amp; AI workflow automation"></p>

# Agints

**Custom software engineering for government and institutions, specializing in AI workflow automation.**

Focused on **Winter 2026 enterprise & public-sector deployments**, we engineer mission-critical civic, municipal, defense, and institutional software—built for sovereign agency hosting, full code ownership, and zero vendor lock-in. Alongside our public-sector platforms, we maintain deep production experience in citation-grounded enterprise RAG and 24/7 bilingual AI voice systems.

<p align="center"><img src="assets/cadence-bar.svg" width="100%" alt="Agints Engineering Cadence — 53-Week Public &amp; Sovereign Build Activity"></p>

## Public-Sector & Institutional Builds

- **Public-Safety & Law-Enforcement Scheduling ([Azulendar](https://github.com/Agints/azulendar))** — 24-hour Watch I/II/III scheduling, split half-shifts, overlap & certification guardrails (Motors, FTO, EMD-911), 911 Dispatch Auto-OT vs. Patrol Sergeant review, Shift & Vacation Bidding, peer shift trades, and ERP/SAP `CATS_INSERT02` timecard publishing. Try the [live Azulendar Lite demo](https://azulendar.com/lite/).
- **Civic Operations, Permitting, Utility & 3-1-1 Platforms ([Village Desk](https://github.com/Agints/village-desk))** — Municipal case management, permitting & community development, water/utility CIS self-service, parks & recreation with `$0` software transaction markup, offline field-crew workflows, GIS asset maps, and FOIA/public-records exports. Try the [Water &amp; Utility demo](https://agints.com/village-desk/utility), [Parks &amp; Rec demo](https://agints.com/village-desk/parks/), or [3-1-1 Civic Desk](https://agints.com/village-desk/).
- **Sovereign Adaptive Learning & Academy LMS (Universitas)** — Enterprise & defense LMS built for rapid compliance training, adaptive mastery paths, bilingual/NATO curriculum delivery, and sovereign enclave deployment.
- **Enterprise AI Workflow Automation & Governance** — Deterministic multi-step intake, compliance triage, document validation, and ERP/CIS integration pipelines with append-only audit trails and human-in-the-loop approval gates.
- **Supporting Background — Enterprise RAG & 24/7 AI Voice (Duetto / Gini)** — Citation-grounded retrieval over statutes, ordinances, and SOP manuals paired with always-on multilingual phone and SMS reception over SIP/Telnyx.

## Public Open-Source Repositories

| Repository | Focus | License / Stack |
| --- | --- | --- |
| [**azulendar**](https://github.com/Agints/azulendar) | Open-source law-enforcement, 911 dispatch &amp; public-safety watch scheduling, shift/vacation bidding, peer trades &amp; ERP/SAP CATS timecards ([Live Lite Demo](https://azulendar.com/lite/)) | Apache 2.0 · Python 3.11+ / FastAPI / SQLite |
| [**universitas-lite**](https://github.com/Agints/universitas-lite) | Open-standards sovereign adaptive LMS core: IMS QTI 3.0, ADL xAPI, LTI 1.3 &amp; rootless UBI 9 container ([Live Demo](https://agints.com/universitas/)) | Apache 2.0 · Python / FastAPI / Docker |
| [**agints-fhir-pa-lite**](https://github.com/Agints/agints-fhir-pa-lite) | Deterministic clinical prior authorization rule evaluator &amp; HL7 FHIR R4 `Questionnaire` exporter ([Live Demo](https://agints.com/masshealth/)) | Apache 2.0 · Python / FastAPI / SQLite / FHIR R4 |
| [**agints-rmis-lite**](https://github.com/Agints/agints-rmis-lite) | Public-sector multi-line Risk, Claims, Reserves &amp; Subrogation core ([Live Demo](https://agints.com/cta-rmis/)) | Apache 2.0 · Python / FastAPI / SQLite |
| [**agints-ai-registry-lite**](https://github.com/Agints/agints-ai-registry-lite) | EU AI Act Annex III risk classifier, DPIA registry &amp; live `[NO \| EN]` bilingual UI ([Live Demo](https://agints.com/bronnoy-ai-gov/)) | Apache 2.0 · Python / FastAPI / SQLite |
| [**agints-str-compliance-lite**](https://github.com/Agints/agints-str-compliance-lite) | Municipal Short-Term Rental permit registry, code violations &amp; HOT tax variance tracker ([Live Demo](https://agints.com/arlington-str/)) | Apache 2.0 · Python / FastAPI / SQLite |
| [**village-desk**](https://github.com/Agints/village-desk) | Open-source municipal 3-1-1 case desk, offline crew work orders, and ordinance search ([Live Desk](https://agints.com/village-desk/)) | Apache 2.0 · Node.js / TypeScript / SQLite |
| [**village-desk-water-utility**](https://github.com/Agints/village-desk-water-utility) | Standalone Water &amp; Utility self-service portal: multi-account CIS ops, event-sourced rollback, AMI leak alerts, GIS banners &amp; SAQ-A checkout ([Live Demo](https://agints.com/village-desk/utility)) | Apache 2.0 · Node.js / TypeScript / SQLite / Postgres |
| [**village-desk-parks-recreation**](https://github.com/Agints/village-desk-parks-recreation) | Municipal Parks, Recreation, Aquatics &amp; Facility Management platform with `$0` software transaction markup and BYO municipal payment settlement | Apache 2.0 · Node.js / SQLite / Postgres |
| [**agints-claude-plugins**](https://github.com/Agints/agints-claude-plugins) | Modular AI workflow-agent plugins with explicit permission gates and reproducible execution | Open source · Claude Code / MCP |
| [**edets-cursor-plugin**](https://github.com/Agints/edets-cursor-plugin) | Production Streamable HTTP MCP server integration for Cursor | Open source · MCP / Streamable HTTP |

## Security, Compliance & Delivery Standards

- **Verified Security Posture ([CSA STAR Level 1](https://cloudsecurityalliance.org/star/registry/agints-com) · [agints.com/security](https://agints.com/security/)):** Published CSA STAR Level 1 CAIQ v4.1 entry + OWASP ASVS v4.0.3 Level 2 controls, fail-closed agency OIDC/SAML SSO, CJIS v5.9.4 §5.4 SHA-256 hash-chained append-only audit ledgers, PostgreSQL `FORCE ROW LEVEL SECURITY`, strict `DMARC (p=reject)` + `MTA-STS`, and ED25519 SSH-signed commits.
- **Open Architecture & Sovereign Hosting:** Standard runtimes (Python, Node.js, PostgreSQL/SQLite, Docker) deployable on US GovCloud, sovereign EU/Nordic cloud tenants, or agency infrastructure with zero vendor lock-in.
- **Public-Sector Accessibility & Continuity:** WCAG 2.1 AA / Section 508 compliance, one-click Excel/PDF/CSV/JSON exports, proactive self-healing telemetry, and 24/7/365 multi-region continuity (`RPO = 0`).

---

[agints.com](https://agints.com) · [Live Software Portfolio](https://agints.com/products/) · [Government & Capabilities](https://agints.com/government/) · [Security & CSA STAR](https://agints.com/security/) · [About](https://agints.com/about/) · [info@agints.com](mailto:info@agints.com)

<sub>Public-sector contracting entity: GESHA LLC (Wyoming LLC) · SAM.gov UEI `MNDBBR59FNG5` · CAGE `27SP4` · NAICS `541511`, `541512`, `541519`, `518210`, `513210`</sub>
