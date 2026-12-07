# Deployment Guide — Wiki Home

Welcome to the **CSPM Trust Graph** cloud deployment documentation. This wiki helps you understand, install, deploy, operate, and explain the secure AWS sandbox demo built from **netraom-cspm-graph-demo** and **secure-sandbox-deploy**.

## What this project is

A **synthetic CSPM-style trust graph** demo: inventory, findings, toxic-combination paths, and teaching labs — deployed as a **serverless, Cognito-protected** app on AWS (CloudFront, API Gateway, Lambda, private S3). Data is **lab fixtures only**, not live customer scanning.

Highlights (see [Features Added](Features-Added) for the full narrative):

- **Two datasets** — small AWS lab (~8 assets) and enterprise estate (~500 assets); **admins** switch active fixture from the Dashboard without redeploying infrastructure.
- **Trust graphs** — snapshot-backed neighborhoods and normalized fields on asset detail; finding paths link to related inventory where possible.
- **Learn in the cloud** — raw→normalized teaching content, overview stats from the active snapshot, safe SELECT-only SQL lab, template-based Cypher (full Neo4j/Postgres depth stays **local** via Docker).
- **Security & ops** — Cognito JWT, admin vs **viewer** RBAC, least-privilege Lambda, `deploy.ps1` lifecycle (`up`, `data-only`, `test-all`, `down`), and runbook guidance for common graph/Learn issues.

## Documentation map

| Page | Purpose |
|------|---------|
| [Introduction](Introduction) | Goals, scope, and lab context |
| [Architecture](ARChITecture) | Components, request flows, data layout, cloud vs local |
| [Features Added](Features-Added) | **Canonical** list of what was built and improved |
| [Installation Guide](Installation-Guide) | Tools, AWS SSO, `terraform.tfvars`, first deploy |
| [Deployment Guide](Deployment-Guide) | `deploy.ps1` actions, verify, teardown, troubleshooting |
| [Runbook](Runbook) | Daily ops, health checks, where to look when something breaks |
| [Threat Model](Threat-Model) | Assets, adversaries, controls, verification |
| [Features, Workflow & Website](FUTURE) | How users and operators interact with the site (aligned with Features Added) |

## Quick start (operators)

From your repo’s `secure-sandbox-deploy` folder (not `infra`):

```powershell
aws sso login --profile sandbox-asm
$env:AWS_PROFILE = "sandbox-asm"
.\deploy.ps1 -Action up
```

Open the printed `site_url`, sign in as the demo admin, confirm Dashboard shows **admin** and an active fixture. Optional evidence: `.\deploy.ps1 -Action test-all`.

## Purpose of this wiki

Help **developers, mentors, and judges** understand architecture, configure the sandbox safely, run repeatable deploy/teardown, and demo the full story end-to-end — not only “getting something to load in a browser.”