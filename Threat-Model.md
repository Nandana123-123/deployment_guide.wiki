**### Threat model — CSPM cloud sandbox**
Below is a readable summary. The full write-up is in secure-sandbox-deploy/docs/THREAT-MODEL.md.

**### What we protect**
We are not protecting real customer CSPM data. This PoC uses synthetic fixtures only. What still matters:

Integrity and confidentiality of those snapshots and the UI (no public tampering or trivial download).
Cognito credentials and JWTs (demo logins).
The sandbox AWS account (IAM abuse, cost, policy violations).
Operator access (SSO, terraform.tfvars, state files).
The origin verify secret (keeps “API Gateway only” from being a convenient bypass).
Who matters
Benign: demo admin (switch fixtures + read), viewer (read only), and you as operator via SSO.

Adversaries we care about in the lab: anonymous scanners, someone with a stolen demo password or JWT, and a logged-in user trying admin actions (fixture switch) without permission.

**### Entry points**
CloudFront — public HTTPS; login page is public; app data needs Cognito + JWT on /api/*.
API Gateway URL — internet-visible; should fail meaningful access without JWT and without the CloudFront origin secret at Lambda.
S3 — not a public website; Lambda and CloudFront OAC only.
Cognito — password auth (+ optional MFA).
Your PC — OpenTofu deploy path; compromise ≈ ability to change infra.
Local Docker is a separate, mostly localhost surface.

**### STRIDE (in plain language)**
Spoofing — Forged API calls are blocked by JWT validation. Using the raw API URL without the edge secret should not behave like the normal app (test-api-bypass).

Tampering — TLS end-to-end; S3 not publicly writable; Lambda may only write active_fixture.json, not arbitrary keys.

Repudiation — Lambda logs (Cognito sub, route) and API GW / CloudTrail for AWS actions. No in-app audit UI.

Information disclosure — No JWT → 401 on data routes; buckets hardened; secrets not in git; synthetic data only.

Denial of service / cost — API throttling; optional WAF/geo; budget alerts; down when done.

Elevation — Admin vs viewer in Cognito and Lambda; permissions boundary on Lambda; viewers cannot switch fixtures. Users with no group still count as admin in code — assign admin or viewer for every real user.

### **Top risks and what we did**

Shared or stolen demo password — strong local password, optional MFA, short JWT, teardown when idle.
Anyone with a valid token can read the whole synthetic dataset — viewers for teammates, throttling, accept low impact for fake data.
Runaway bill or forgotten stack — budget email, tags, deploy.ps1 -Action down, optional WAF/GuardDuty consciously on.
SSO / operator compromise — sandbox boundary, SSO not access keys, secret scan in deploy.
Tampered deploy artifacts — deploy from trusted repo; manual PoC (no open CI).
How we verify
.\deploy.ps1 -Action test-all plus mentor checks: login gate, admin role on /api/me, viewer blocked from fixture switch, no anonymous inventory.