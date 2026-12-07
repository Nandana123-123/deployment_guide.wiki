Here is your runbook in short form. The full version (with merge conflict removed) is saved at secure-sandbox-deploy/docs/RUNBOOK.md.

**### Runbook — CSPM cloud sandbox**
Daily deploy / update

aws sso login --profile sandbox-asm
$env:AWS_PROFILE = "sandbox-asm"
aws sts get-caller-identity
cd C:\Users\nanda\Downloads\deployment_guide-main\secure-sandbox-deploy
.\deploy.ps1 -Action up
Wait 2–3 minutes, hard refresh the site, confirm SNS subscription on first alarm setup.

Other operations
Outputs (URL, Cognito): .\deploy.ps1 -Action outputs
Snapshots only: .\deploy.ps1 -Action data-only (use up if Lambda or Learn pack changed)
Security proof: .\deploy.ps1 -Action test-all
Teardown: .\deploy.ps1 -Action down then .\deploy.ps1 -Action verify-tags
Always run from secure-sandbox-deploy, not infra\. Use $env:AWS_PROFILE = "sandbox-asm" in each new PowerShell window.

“Is it healthy?”
Quick automated check: .\deploy.ps1 -Action test-all (expect 401 without login, PASS for admin checks if env vars set).

In the browser (as admin): Login → Dashboard shows role admin → switch to enterprise → Inventory asset shows graph + normalized → Learn → Raw → normalized shows JSON.

API spot check: After login, /api/me should return "role": "admin" for the demo user. /api/* should return JSON, not HTML.

### **Where to look when something breaks**

### Logs

Lambda: CloudWatch /aws/lambda/cspm-nand01-api
aws logs tail /aws/lambda/cspm-nand01-api --since 30m
API Gateway: /aws/apigateway/cspm-nand01

### Data

aws s3 ls s3://cspm-nand01-data/api/snapshots/
aws s3 cp s3://cspm-nand01-data/api/active_fixture.json -

### Identity

aws cognito-idp admin-list-groups-for-user for pool + demo@nandana.sandbox

### Config

cd infra; tofu output security_features
Common problems and fixes
Snapshot build fails (Python) — Install networkx, pydantic, sqlalchemy; run up again.

Tofu AccessDenied / no credentials — SSO login + $env:AWS_PROFILE; check terraform.tfvars account and permissions boundary.

“Resource already exists” on apply — Wrong/missing terraform.tfstate; copy state from the folder that last deployed.

401 after login — Sign out/in (token ~1 hour); redeploy UI if Cognito IDs changed.

403 on API — Use CloudFront URL, not raw API Gateway; viewers cannot switch fixtures.

Demo user shows viewer — Deploy latest Lambda (group claim fix), sign out and in; check /api/me.

Graph: “Unexpected token '<'” — Redeploy up (graph routes + snapshots); hard refresh.

Learn stuck on Loading — Full up (needs learn_pack.json in Lambda zip).

Empty inventory — Upload snapshots (data-only or up); pick correct fixture on Dashboard.

Empty graph, no error — Asset is on enterprise snapshot; switch fixture to enterprise as admin.

Viewer can switch fixtures — Put user in viewer group via assign-cognito-group.ps1; new login required.

Stale UI — Hard refresh; wait for CloudFront invalidation after deploy.

Geo/WAF 403 — Check geo_country_codes in tfvars; test from allowed country.

**### Teammate access**
Add users in terraform.tfvars (additional_cognito_users, cognito_viewer_usernames) and run up, or use scripts\assign-cognito-group.ps1. New login required after group changes.

**### Related docs**
HOW-TO-RUN.md — short steps
SECURITY-FEATURES-GUIDE.md — verify each control
explaination_doc.md — mentor walkthrough
For the full incident list and debug log template, open secure-sandbox-deploy/docs/RUNBOOK.md.