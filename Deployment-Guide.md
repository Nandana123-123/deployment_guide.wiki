# Deployment Guide

This guide explains how to deploy, update, verify, and tear down the secure CSPM Trust Graph on AWS. It assumes tools are already installed and `infra/terraform.tfvars` exists (see the [Installation Guide](Installation-Guide)). Application capabilities (dual fixtures, graphs, Learn pack, admin/viewer RBAC) are described in **[Features Added](Features-Added)**.

Always run commands from:

deployment_guide-main\secure-sandbox-deploy

Not from secure-sandbox-deploy\infra.

**### Before you deploy**
Sign in and point the CLI at your sandbox profile:


aws sso login --profile sandbox-asm
$env:AWS_PROFILE = "sandbox-asm"
aws sts get-caller-identity
You should see your sandbox account ID and role (for example SandboxDeveloper). If identity fails, fix SSO before deploying.

Confirm local config:

infra\terraform.tfvars exists and is not committed to git.
infra\terraform.tfstate is present if you are updating an existing stack (do not delete it unless you intend to re-import or recreate resources).
netraom-cspm-graph-demo sits next to secure-sandbox-deploy in the repo (used automatically for UI and snapshots).
Full deployment (up)
From secure-sandbox-deploy:


.\deploy.ps1 -Action up
What this command does (in order):

Build snapshots — Runs build-all-snapshots.ps1, which calls Python to produce aws.json and enterprise.json (assets, findings, graph nodes/edges, normalized previews) under lambda\api\data\snapshots\, plus manifest.json and active_fixture.json.

Build Learn pack — Generates lambda\api\data\learn_pack.json for cloud Learn APIs (raw/normalized teaching bundles, templates).

OpenTofu apply — tofu init -upgrade and tofu apply -auto-approve in infra\, creating or updating Cognito, CloudFront, API Gateway, Lambda, S3 buckets, alarms, budget, optional WAF/GuardDuty, and related IAM.

Upload API data — Copies snapshots, manifest, and active fixture to the data S3 bucket (api/snapshots/, etc.).

Build and publish UI — Copies netraom-cspm-graph-demo\ui, applies the Cognito overlay (login gate, JWT on API calls, Dashboard with fixture switch), runs npm ci and vite build, injects Cognito IDs from OpenTofu outputs.

Sync UI to S3 — aws s3 sync to the UI bucket and CloudFront invalidation on /*.

Print — site_url and demo_username in the terminal.

After deploy: wait 2–3 minutes for CloudFront, open site_url, log in with demo_username and the password from terraform.tfvars. First time with new SNS topics, confirm the subscription email.

Deploy actions reference
deploy.ps1 supports several actions:

up — Full deploy or update (snapshots, infrastructure, data upload, UI). Use after code or infra changes.

down — tofu destroy -auto-approve. Removes billable AWS resources. Site URL stops working.

data-only — Rebuild snapshots and upload to S3 only. Faster when you only changed fixture/generation logic and do not need a UI or Lambda zip change. If you changed Lambda code or learn_pack.json, run up so the Lambda deployment package updates.

snapshot — Build snapshots locally without upload or apply.

outputs — Print OpenTofu outputs (site URL, Cognito IDs, bucket names).

test-auth — Call CloudFront /api/assets without a token; expect 401.

test-api-bypass — Hit API Gateway directly without JWT; expect 401/403.

security — tofu validate, optional tflint/checkov, local secret scan.

test-all — Auth + bypass + security + smoke tests (including Learn/graph when admin env vars are set). Use for lab evidence.

verify-tags — After down, list resources still tagged with your owner from tfvars (should be empty or minimal).

Example:


.\deploy.ps1 -Action outputs
.\deploy.ps1 -Action test-all
Updating an existing deployment
When you change Lambda, OpenTofu, UI overlay, or snapshot scripts:


aws sso login --profile sandbox-asm
$env:AWS_PROFILE = "sandbox-asm"
cd C:\Users\nanda\Downloads\deployment_guide-main\secure-sandbox-deploy
.\deploy.ps1 -Action up
Hard refresh the browser (Ctrl+Shift+R) or sign out and sign in so you load new JS and tokens.

If you moved the project folder (for example to deployment_guide-main), copy infra\terraform.tfvars and infra\terraform.tfstate from the old path. Deploying without state makes OpenTofu try to create duplicate buckets and Cognito resources. Restore state from the machine that last deployed, or import resources (advanced).

If OpenTofu reports “already exists” — You are missing or using the wrong state file; restore terraform.tfstate from your previous deploy folder.

What gets deployed (mental model)
Users hit one HTTPS URL (CloudFront). The SPA loads from private S3. API calls go to /api/... on the same host with a Cognito Bearer token. Lambda reads JSON snapshots from the data bucket; only admins can change which snapshot is active (active_fixture.json). No EC2, no RDS in this cloud design.

Demo login is created in Cognito (demo@<owner>.sandbox) with password from demo_user_password in tfvars. Demo user should be in the admin group so Dashboard fixture buttons work.

Verify deployment
Functional checks in the browser (as admin):

Dashboard shows **role admin**, active fixture, and `/api/me` + `/api/fixtures` behave correctly.
Switch to **enterprise** (~500 assets); counts update without redeploying infra.
Inventory → open an asset → **normalized** trust-graph fields and **neighborhood** graph load.
Findings → toxic-combo path links to related inventory assets when present in snapshot.
Learn → Raw → normalized → JSON appears (not endless “Loading…”); Overview shows snapshot stats; SQL/Cypher labs work within cloud template/SELECT limits.
Automated checks:


.\deploy.ps1 -Action test-all
Optional manual API check (after login, DevTools → Network): requests to https://<your-cloudfront>/api/... with Authorization: Bearer ... return JSON, not HTML.

Infrastructure flags:


cd infra
tofu output security_features
cd ..
Tear down
When the lab is done or you want to stop charges:


aws sso login --profile sandbox-asm
$env:AWS_PROFILE = "sandbox-asm"
cd C:\Users\nanda\Downloads\deployment_guide-main\secure-sandbox-deploy
.\deploy.ps1 -Action down
.\deploy.ps1 -Action verify-tags
Keep terraform.tfvars and terraform.tfstate locally if you will deploy again. To reduce cost without full destroy, you can destroy and recreate later; there is no “pause” mode for this stack.

Environment variable: AWS_PROFILE
Every deploy session in a new PowerShell window:


$env:AWS_PROFILE = "sandbox-asm"
This makes deploy.ps1, tofu, and aws use the SSO profile that matches aws_profile in terraform.tfvars. It does not affect website visitors; only your machine when operating AWS.

Common deployment issues
SSO or credential errors during tofu apply — Run aws sso login again; confirm $env:AWS_PROFILE and account in terraform.tfvars.

UI builds but site shows old behaviour — CloudFront cache: wait for invalidation or hard refresh; confirm deploy.ps1 finished aws s3 sync and invalidation.

Graph/Learn errors or JSON parse errors — Usually an old Lambda or missing routes; run up after pulling latest code, then hard refresh.

Admin shows as viewer — Sign out and in; ensure latest Lambda is deployed (groups claim parsing fix).

Enterprise graph empty on a bastion asset — Switch to enterprise on Dashboard first; that asset is not in the small AWS snapshot.

tofu init stderr in PowerShell — Init may still succeed; if apply fails, run cd infra; tofu init; tofu apply manually and read the error text.

**### Related files**
HOW-TO-RUN.md — Short deploy steps
README.md — Package overview
docs/RUNBOOK.md — Debug matrix
explaination_doc.md — Mentor demo and security narrative
SYSTEM-DESIGNS.md — Architecture diagrams