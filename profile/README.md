<p align="center"><img src="assets/banner.png" width="100%" alt="Agints — Custom government software &amp; AI automations"></p>

# Agints

**AI, workflow automations, and custom software engineering** for businesses and public-sector agencies worldwide.

We engineer full-stack web platforms, open-source civic and public-safety software, citation-grounded knowledge engines, and working AI agent teams—built with full code ownership and zero vendor lock-in.

## What we build

- **Public-Safety & Law-Enforcement Watch Scheduling ([Azulendar](https://github.com/Agints/azulendar))** — 24-hour Watch I/II/III scheduling, split half-shifts, overlap & certification guardrails (Motors, FTO, EMD-911), 911 Dispatch Auto-OT vs. Patrol Sergeant review, configurable Shift & Vacation Bidding, peer shift trades, and ERP/SAP `CATS_INSERT02` timecard publishing. Try the [live Azulendar Lite demo](https://azulendar.com/lite/).
- **Custom Web & 3-1-1 Case Management Platforms ([Village Desk](https://github.com/Agints/village-desk))** — Resident intake without mandatory logins, append-only audit logs, offline field-crew mobile workflows, GIS asset maps, permitting, parks & recreation, and FOIA/public-records exports. Try the [live Water &amp; Utility demo](https://agints.com/village-desk/utility) or [3-1-1 Civic Desk](https://agints.com/village-desk/).
- **Enterprise RAG & Institutional Knowledge Systems** — Hybrid lexical + semantic retrieval over ordinances, SOP manuals, and policy corpora with exact section/page citations and strict grounding checks.
- **24/7 AI Voice & Bilingual Intake (Gini)** — Always-on phone and SMS reception over SIP/Telnyx with English/Spanish handling, live transcription, structured intake, and warm escalation.

## Public open-source repositories

| Repository | Focus | License / Stack |
| --- | --- | --- |
| [**azulendar**](https://github.com/Agints/azulendar) | Open-source law-enforcement, 911 dispatch &amp; public-safety watch scheduling, shift/vacation bidding, peer trades &amp; ERP/SAP CATS timecards ([Live Lite Demo](https://azulendar.com/lite/)) | Apache 2.0 · Python 3.11+ Stdlib / SQLite WAL / OpenAPI 3.1 |
| [**village-desk**](https://github.com/Agints/village-desk) | Open-source municipal 3-1-1 case desk, offline crew work orders, and ordinance search ([Live Desk](https://agints.com/village-desk/)) | Apache 2.0 · Node.js / TypeScript / SQLite |
| [**village-desk-water-utility**](https://github.com/Agints/village-desk-water-utility) | Standalone Water &amp; Utility self-service portal: multi-account CIS ops, event-sourced rollback, AMI leak alerts, GIS banners &amp; SAQ-A checkout ([Live Demo](https://agints.com/village-desk/utility)) | Apache 2.0 · Node.js / TypeScript / SQLite / Postgres |
| [**village-desk-parks-recreation**](https://github.com/Agints/village-desk-parks-recreation) | Municipal Parks, Recreation, Aquatics &amp; Facility Management platform with `$0` software transaction markup and BYO municipal payment settlement | Apache 2.0 · Node.js / SQLite / Postgres |
| [**agints-claude-plugins**](https://github.com/Agints/agints-claude-plugins) | Modular AI job-agent plugins with explicit permission gates and reproducible workflows | Open source · Claude Code / MCP |
| [**edets-cursor-plugin**](https://github.com/Agints/edets-cursor-plugin) | Production Streamable HTTP MCP server integration for Cursor | Open source · MCP / Streamable HTTP |

## Engineering standards

- **Open architecture & zero lock-in:** Standard runtimes (Python, Node.js, PostgreSQL/SQLite, Docker) deployable on US GovCloud, sovereign EU cloud tenants, or on-prem agency infrastructure.
- **Public-sector readiness:** WCAG 2.1 AA / Section 508 semantic markup, SAML 2.0 / OIDC SSO (Microsoft Entra ID, Okta), append-only audit trails, `publiccode.yml` metadata, and one-click Excel/PDF/CSV/JSON export.
- **Deterministic verification:** Every automated workflow, scheduling guardrail, and retrieval answer runs against explicit finish lines, citation checks, and human-approval gates.
- **Security & compliance architecture ([agints.com/security](https://agints.com/security/)):** Verified against **OWASP ASVS v4.0.3 Level 2**—featuring dual-mode fail-closed agency OIDC/SAML (`GOV_AUTH_MODE=sso_strict`), **CJIS v5.9.4 §5.4 SHA-256 hash-chained & trigger-locked append-only audit ledgers**, PostgreSQL `FORCE ROW LEVEL SECURITY`, Fetch-Metadata CSRF + `COOP`/`CORP` browser isolation, zero-CVE ECMA-376 exports, strict `DMARC (p=reject)` + RFC 8461 `MTA-STS`, ED25519 SSH-signed commits, and [RFC 9116 disclosure](https://agints.com/.well-known/security.txt).
- **24/7/365 support & multi-cloud continuity:** Proactive self-healing telemetry, 1-click in-app instant fixes and guided walkthroughs, Ring-1 full-manual Gini phone training & troubleshooting, `<60s` live engineering triage (weekends and holidays included), and multi-region / multi-provider zero-data-loss failover (`RPO = 0`).

---

[agints.com](https://agints.com) · [Software Portfolio (Live Sandboxes)](https://agints.com/products/) · [Government & Capabilities](https://agints.com/government/) · [Security Architecture](https://agints.com/security/) · [Azulendar Demo](https://agints.com/azulendar/) · [Village Desk Utility Demo](https://agints.com/village-desk/utility) · [Parks & Rec Demo](https://agints.com/village-desk/parks/) · [About](https://agints.com/about/) · [info@agints.com](mailto:info@agints.com)

<sub>Public-sector contracting entity: GESHA LLC (Wyoming LLC) · SAM.gov UEI `MNDBBR59FNG5` · NAICS `541511`, `541512`, `541519`, `518210`</sub>
