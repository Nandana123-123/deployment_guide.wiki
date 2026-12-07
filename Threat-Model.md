# Threat model — CSPM cloud sandbox

Readable summary for the wiki. A longer write-up may live in the repo at `secure-sandbox-deploy/docs/THREAT-MODEL.md`.

## What we protect

We are **not** protecting real customer CSPM data. This PoC uses **synthetic fixtures only**. What still matters:

- **Integrity and confidentiality** of snapshots, manifest, active fixture, and the UI (no public tampering or trivial download).
- **Cognito credentials and JWTs** (demo and teammate logins).
- The **sandbox AWS account** (IAM abuse, cost overrun, policy violations).
- **Operator access** (SSO, `terraform.tfvars`, local OpenTofu state).
- The **origin verify secret** (so “API Gateway only” is not a convenient bypass for normal app traffic).

## Who matters

| Actor | Role |
|-------|------|
| Demo **admin** | Read all snapshot APIs; **switch** active fixture (`aws` / `enterprise`). |
| **Viewer** | Read Dashboard, Inventory, Findings, Learn subset; **cannot** change active fixture. |
| **Operator** | SSO + deploy scripts; can change infra, upload snapshots, tear down stack. |

**Adversaries in the lab:** anonymous scanners, someone with a stolen demo password or JWT, and a logged-in **viewer** (or user without admin) attempting **fixture switch** or other admin-only actions.

## Entry points

| Surface | Notes |
|---------|--------|
| **CloudFront** | Public HTTPS; login page public; `/api/*` needs Cognito JWT. |
| **API Gateway URL** | Internet-visible; should fail meaningful access without JWT; Lambda also checks **origin verify** for edge-aligned traffic. |
| **S3 (UI + data)** | Not a public website; CloudFront OAC and Lambda IAM only. |
| **Cognito** | Password auth; optional MFA at pool level. |
| **Operator PC** | OpenTofu deploy path; compromise ≈ ability to change infra and data uploads. |
| **Local Docker** | Separate, mostly localhost; not in AWS blast radius for cloud threat model. |

## Application-specific risks (from current features)

| Risk | Mitigation |
|------|------------|
| Viewer or anonymous user **changes active dataset** | `POST /admin/active-fixture` restricted to **admin** Cognito group in Lambda; viewers get 403. |
| **Stale or wrong dataset** shown after switch | Single small `active_fixture.json` write in S3; UI refetches; operators verify via Dashboard and `/api/fixtures`. |
| **Graph/Learn** expose unexpected data | Cloud serves **pre-built** snapshots and **learn pack** only; Cypher/SQL on cloud are **template-bounded** / SELECT-only; no live Neo4j in AWS. |
| **Tampering with snapshot JSON in S3** | Bucket not public; write to data bucket limited to Lambda role (active fixture key only for app writes; snapshots uploaded by operator deploy). |

## STRIDE (plain language)

- **Spoofing** — Forged API calls blocked by JWT validation at API Gateway. Raw API URL without edge secret should not behave like the normal app (`test-api-bypass`).
- **Tampering** — TLS; S3 not publicly writable by browsers; Lambda may only **PutObject** on `active_fixture.json`, not arbitrary keys.
- **Repudiation** — Lambda and API Gateway logs; CloudTrail for AWS API actions. No in-app audit UI required for this PoC.
- **Information disclosure** — No JWT → 401 on data routes; buckets hardened; secrets not in git; synthetic data only. Valid token can read the **whole active snapshot** (acceptable for fake data; use **viewer** for read-only teammates).
- **Denial of service / cost** — Throttling; optional WAF/geo; budget alerts; **`deploy.ps1 -Action down`** when done.
- **Elevation** — Admin vs viewer in Cognito and Lambda; permissions **boundary** on Lambda role. Ensure real users are in **admin** or **viewer**; ungrouped users may default to elevated behavior in code — assign groups explicitly.

## Top risks and responses

1. **Shared or stolen demo password** — Strong password in local `tfvars` only; optional MFA; short JWT lifetime; teardown when idle.
2. **Anyone with a valid token reads full synthetic dataset** — Accept low impact for lab data; use viewers for teammates; rate limits as configured.
3. **Runaway bill or forgotten stack** — Budget email, resource tags, tear down, optional WAF/GuardDuty consciously enabled.
4. **SSO / operator compromise** — Sandbox boundary, SSO not long-lived AKIA keys, secret scan in deploy security step.
5. **Tampered deploy artifacts** — Deploy from trusted repo; manual PoC workflow.

## How we verify

- **`.\deploy.ps1 -Action test-all`** — Auth bypass, security checks, smoke tests including **Learn and graph** routes when admin test env is set.
- **Mentor checks** — Login gate; **`/api/me`** shows `role: admin` for demo admin; viewer cannot switch fixture; no anonymous inventory.
- **Infrastructure** — `tofu output security_features` (from `infra/`) for enabled controls.

## Related wiki pages

- [Features Added](Features-Added) — RBAC, snapshots, Learn scope
- [Architecture](ARChITecture) — Data layout and request paths
- [Deployment Guide](Deployment-Guide) — `test-all`, teardown
- [Runbook](Runbook) — Admin-shows-viewer, graph/Learn failures