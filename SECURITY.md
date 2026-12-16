# Security Policy — Agints (`github.com/Agints`)

Agints (**GESHA LLC**, SAM.gov UEI `MNDBBR59FNG5`) engineers public-sector and enterprise software against **OWASP ASVS v4.0.3 Level 2**, **CJIS Security Policy v5.9.4 §5.4** audit-integrity standards, and zero-lock-in cloud portability.

Full technical security controls and product compliance matrices are published at **[https://agints.com/security/](https://agints.com/security/)** and **[https://agints.com/.well-known/security.txt](https://agints.com/.well-known/security.txt)**.

## Portfolio Security Baseline

- **Fail-Closed Agency SSO (`GOV_AUTH_MODE=sso_strict`):** Public evaluation sandboxes run isolated synthetic datasets (`evaluator_demo`); production agency deployments enforce fail-closed Microsoft Entra ID / Okta SAML 2.0 & OIDC authentication, constant-time token verification (`timingSafeEqual` / `hmac.compare_digest`), server-side RBAC, and real-time role revocation.
- **Tamper-Evident Cryptographic Audit Ledgers:** State-changing workflows write to append-only audit tables linked by **SHA-256 hash chains** (`prev_hash` → `entry_hash`) and guarded by database-level `BEFORE UPDATE` and `BEFORE DELETE` `RAISE(ABORT)` immutability triggers.
- **Multi-Tenant & Supply-Chain Isolation:** PostgreSQL `FORCE ROW LEVEL SECURITY` on multi-tenant corpora, zero third-party PyPI runtime dependencies in `Azulendar` core, zero server-side SheetJS (`xlsx`) dependencies (custom ECMA-376 OpenXML writer), and ED25519 SSH-signed commits.
- **Browser, Edge & Payment Boundaries:** Strict `Content-Security-Policy` (`object-src 'none'`), `COOP`/`CORP` (`same-origin`), Fetch-Metadata CSRF (`Sec-Fetch-Site` + `Origin`), formula-neutralized CSV/XLSX exports, PCI-DSS SAQ-A hosted payment isolation, DNS `CAA` + `DNSSEC`, and strict `DMARC (p=reject)` + RFC 8461 `MTA-STS`.

## Coordinated Vulnerability Disclosure

Please **do not** open a public GitHub issue for suspected security vulnerabilities. Email **info@agints.com** privately with:

1. Repository, version/commit SHA, and affected route or component.
2. Minimal reproduction steps against a local install or synthetic sandbox (never test destructively against production data).
3. Potential operational or data-exposure impact.

We acknowledge security reports within **24 hours** and coordinate remediation prior to public disclosure.
