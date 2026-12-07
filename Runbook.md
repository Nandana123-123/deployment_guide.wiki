# Runbook — CSPM cloud sandbox

Short wiki runbook aligned with **[Features Added](Features-Added)** (dual fixtures, graph neighborhoods, cloud Learn, admin/viewer RBAC). The full incident matrix may live in the repo at `secure-sandbox-deploy/docs/RUNBOOK.md`.

## Daily deploy / update

```powershell
aws sso login --profile sandbox-asm
$env:AWS_PROFILE = "sandbox-asm"
aws sts get-caller-identity
cd C:\Users\nanda\Downloads\deployment_guide-main\secure-sandbox-deploy
.\deploy.ps1 -Action up
```

Wait 2–3 minutes, hard refresh the site, confirm SNS subscription on first alarm setup.

## Other operations

| Action | Command |
|--------|---------|
| Outputs (URL, Cognito) | `.\deploy.ps1 -Action outputs` |
| Snapshots only | `.\deploy.ps1 -Action data-only` (use `up` if Lambda or learn pack changed) |
| Security proof | `.\deploy.ps1 -Action test-all` |
| Teardown | `.\deploy.ps1 -Action down` then `.\deploy.ps1 -Action verify-tags` |

Always run from **secure-sandbox-deploy**, not `infra\`. Set `$env:AWS_PROFILE = "sandbox-asm"` in each new PowerShell window.

## Is it healthy?

**Automated:** `.\deploy.ps1 -Action test-all` (401 without login; PASS for admin checks including **Learn and graph** when test env vars are set).

**Browser (admin):** Login → Dashboard shows **role admin** and active fixture → switch to **enterprise** (~500 assets) → Inventory → asset detail shows **neighborhood graph + normalized** fields → Findings path links inventory where the snapshot allows → Learn → Raw → normalized shows JSON → Learn → Overview shows stats (assets, findings, graph nodes/edges).

**API spot check:** After login, `/api/me` should return `"role": "admin"` for the demo user; `/api/fixtures` shows active `aws` or `enterprise`. `/api/*` should return JSON, not HTML.

## Where to look when something breaks

### Logs

- Lambda: CloudWatch `/aws/lambda/cspm-<name_suffix>-api`
- `aws logs tail /aws/lambda/cspm-nand01-api --since 30m`
- API Gateway: `/aws/apigateway/cspm-nand01`

### Data

```text
aws s3 ls s3://cspm-nand01-data/api/snapshots/
aws s3 cp s3://cspm-nand01-data/api/active_fixture.json -
```

Expect `aws.json`, `enterprise.json`, manifest, and active fixture pointing at the dataset you selected on the Dashboard.

### Identity

`aws cognito-idp admin-list-groups-for-user` for the pool + `demo@<owner>.sandbox` — demo user should be in **admin** for fixture switches.

### Config

```powershell
cd infra
tofu output security_features
```

## Common problems and fixes

| Symptom | Fix |
|---------|-----|
| Snapshot build fails (Python) | Install networkx, pydantic, sqlalchemy; run `up` again. |
| Tofu AccessDenied / no credentials | SSO login + `$env:AWS_PROFILE`; check account and permissions boundary in `terraform.tfvars`. |
| “Resource already exists” on apply | Wrong/missing `terraform.tfstate`; copy from folder that last deployed. |
| 401 after login | Sign out/in (token ~1 hour); redeploy UI if Cognito IDs changed. |
| 403 on API | Use CloudFront URL, not raw API Gateway; **viewers cannot switch fixtures**. |
| Demo user shows **viewer** | Deploy latest Lambda (Cognito **groups** parsing fix), sign out/in; check `/api/me`. |
| Graph/API: `Unexpected token '<'` | Cache, missing route, or stale Lambda; run `up`, hard refresh; UI shows clearer message on HTML responses. |
| Learn stuck on Loading | Full `up` (needs `learn_pack.json` in Lambda zip). |
| Empty inventory | `data-only` or `up` to upload snapshots; pick correct fixture on Dashboard. |
| Empty graph, no error | Asset only in **enterprise** snapshot; switch fixture as admin. |
| Viewer can switch fixtures | Assign **viewer** group (`assign-cognito-group.ps1`); new login required. |
| Stale UI | Hard refresh; wait for CloudFront invalidation after deploy. |
| Geo/WAF 403 | Check `geo_country_codes` in tfvars; test from allowed country. |

## Teammate access

Add users in `terraform.tfvars` (`additional_cognito_users`, `cognito_viewer_usernames`) and run `up`, or use `scripts\assign-cognito-group.ps1`. New login required after group changes.

## Related docs

- Wiki: [Deployment Guide](Deployment-Guide) · [Threat Model](Threat-Model) · [Architecture](ARChITecture)
- Repo: `HOW-TO-RUN.md`, `SECURITY-FEATURES-GUIDE.md`, `explaination_doc.md`
- Full runbook: `secure-sandbox-deploy/docs/RUNBOOK.md`