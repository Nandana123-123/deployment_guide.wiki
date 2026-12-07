# Installation Guide

This guide covers installing tools, configuring AWS for the sandbox, deploying the CSPM Trust Graph to the cloud, and optionally running the full local stack with Docker (Neo4j, arbitrary Cypher, full Postgres — see **[Features Added](Features-Added)**). Run cloud steps from `secure-sandbox-deploy` inside your deployment_guide folder (for example `deployment_guide-main`).

**# Part A — Prerequisites**
On your Windows machine, install:

OpenTofu — creates and updates AWS resources (tofu on PATH).
AWS CLI v2 — SSO login, S3 upload, identity checks.
Node.js 20 or newer — builds the React UI during deploy.
Python 3.11 or newer — builds snapshots and the Learn pack.
Git — if you clone the repo instead of using a zip.
AWS access (from your lab / IT):

Permission to use the Netraom sandbox account.
An SSO profile (this project uses sandbox-asm; yours might differ—check %USERPROFILE%\.aws\config).
Permissions boundary ARN and region (for example ap-south-2) for terraform.tfvars.
No long-lived AKIA… access keys in the repo; use SSO only.
Repo layout you need:

secure-sandbox-deploy/ — deploy scripts and OpenTofu.
netraom-cspm-graph-demo/ — UI source (sibling folder under the same repo root).

# **Part B — One-time cloud setup**
1. Open the deploy folder


cd C:\Users\nanda\Downloads\deployment_guide-main\secure-sandbox-deploy
Use your actual path if the folder name differs.

2. Create terraform.tfvars


cd infra
copy terraform.tfvars.example terraform.tfvars
notepad terraform.tfvars
cd ..
Edit at least:

owner — your name (tagging).
name_suffix — unique suffix (for example nand01).
account_id — from aws sts get-caller-identity after SSO login.
aws_profile — sandbox-asm (or your profile name).
region — sandbox region (for example ap-south-2).
permissions_boundary_arn — sandbox boundary from the lab handout.
demo_user_password — initial Cognito password for the demo user (lab only; keep local).
budget_email — email for budget alerts.
Optional cost toggles: enable_waf, enable_guardduty (see HOW-TO-RUN.md).

Never commit terraform.tfvars; it is gitignored.

3. Configure AWS SSO (only if you have not already)

If aws sso login --profile sandbox-asm fails, run aws configure sso once and follow IT’s start URL and account. After that, use the profile name in terraform.tfvars and in the shell steps below.

4. OpenTofu init (first time on this machine)


cd infra
tofu init
cd ..
Part C — Deploy to AWS (every session)
1. Sign in to AWS


aws sso login --profile sandbox-asm
$env:AWS_PROFILE = "sandbox-asm"
aws sts get-caller-identity
Confirm the account ID and SandboxDeveloper (or your lab role).
$env:AWS_PROFILE tells this PowerShell window which credential set OpenTofu and aws use. Set it again in every new terminal.

2. Deploy

From secure-sandbox-deploy (not infra):


.\deploy.ps1 -Action up
This typically:

Builds aws and enterprise snapshots and learn_pack.json.
Runs tofu apply (Cognito, CloudFront, API Gateway, Lambda, S3, alarms, and so on).
Uploads data to S3, builds the UI with Cognito settings, syncs to the UI bucket, invalidates CloudFront.
3. Note the outputs

The script prints site URL and demo username (for example demo@nandana.sandbox). You can also run:


.\deploy.ps1 -Action outputs
4. Wait and open the site

Wait 2–3 minutes after deploy, then open the site_url in the browser. Hard refresh (Ctrl+Shift+R) if you redeployed.

5. Log in

Username: value from outputs (demo_username).
Password: demo_user_password in infra\terraform.tfvars.
On Dashboard you should see role admin for the demo user and buttons to switch AWS lab / enterprise.

6. Confirm SNS (first deploy only)

If alarms are new, check email for AWS SNS subscription and confirm it.

7. Optional security check


.\deploy.ps1 -Action test-all
Keep the output for lab or mentor evidence.

# **Part D — Update after code changes**
Same as deploy:


aws sso login --profile sandbox-asm
$env:AWS_PROFILE = "sandbox-asm"
cd C:\Users\nanda\Downloads\deployment_guide-main\secure-sandbox-deploy
.\deploy.ps1 -Action up
Snapshots only (no UI/infra rebuild logic beyond upload—see script; use when you only changed fixture data):


.\deploy.ps1 -Action data-only
Part E — Teardown (save cost)
When the lab is finished:


aws sso login --profile sandbox-asm
$env:AWS_PROFILE = "sandbox-asm"
cd C:\Users\nanda\Downloads\deployment_guide-main\secure-sandbox-deploy
.\deploy.ps1 -Action down
.\deploy.ps1 -Action verify-tags
The CloudFront URL should stop working. Keep infra\terraform.tfvars and terraform.tfstate if you might deploy again from this machine.

**# Part F — Optional: full local installation (Docker)**
For Neo4j, Postgres, Adminer, and full SQL/Cypher labs (not required for cloud demo):

1. Install Docker Desktop (or Docker Engine + Compose v2).

2. Start the stack


cd C:\Users\nanda\Downloads\deployment_guide-main\netraom-cspm-graph-demo
docker compose up -d --build
3. Load a fixture


curl.exe -X POST http://localhost:8000/demo/load -H "Content-Type: application/json" -d "{\"fixture\":\"enterprise\"}"
4. Open the UI

UI: http://localhost:5173
API docs: http://localhost:8000/docs
Local and cloud are separate: local uses live DBs; cloud uses Cognito and S3 snapshots.

# **Part G — Troubleshooting (common)**
deploy.ps1 not found — run from secure-sandbox-deploy, not infra.
Access denied on apply — run aws sso login and $env:AWS_PROFILE; check boundary and account in terraform.tfvars.
Missing terraform.tfvars — copy from terraform.tfvars.example.
Graph or Learn shows errors or “HTML instead of JSON” — run .\deploy.ps1 -Action up again, hard refresh, sign out and sign in.
Enterprise assets empty or tiny graph — on Dashboard, use enterprise fixture as admin before opening large-estate assets.
Shown as viewer while demo admin — sign out and in after deploy; Lambda must include the Cognito groups parsing fix.
More detail: secure-sandbox-deploy/HOW-TO-RUN.md and secure-sandbox-deploy/docs/RUNBOOK.md.

_**### Quick reference**_

aws sso login --profile sandbox-asm
$env:AWS_PROFILE = "sandbox-asm"
cd <path>\deployment_guide-main\secure-sandbox-deploy
.\deploy.ps1 -Action up
