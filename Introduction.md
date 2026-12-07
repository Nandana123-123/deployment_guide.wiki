# Introduction

For the **Netraom cloud deploy lab**, we took the **CSPM Trust Graph** demo — a tool that shows cloud inventory, security misconfigurations, and toxic combination risks on a trust graph — and deployed it as a **secure, serverless** application on AWS. The goal was not to scan real customer environments, but to prove we can run a realistic security product slice in the sandbox account using **synthetic lab data only**, with proper login, API protection, private storage, and teardown practices.

## Two parts that work together

1. **Application** (`netraom-cspm-graph-demo`) — React UI with Dashboard, Inventory, Findings, and Learn; locally backed by Postgres and Neo4j for full hands-on labs.
2. **Secure cloud deployment** (`secure-sandbox-deploy`) — OpenTofu defines Cognito authentication, CloudFront as the single HTTPS entry, API Gateway with JWT validation, Lambda for a read-oriented API, and private S3 buckets for the UI and snapshot data. **deploy.ps1** builds fixtures, applies infrastructure, uploads data, and publishes the UI.

## What we extended in the cloud (summary)

See **[Features Added](Features-Added)** for the authoritative description. In brief:

### Application and data

- Two synthetic estates in S3: a **small AWS lab** (on the order of eight assets) and a **larger enterprise story** (~500 assets and hundreds of findings), plus a **manifest** and **active fixture** file that records which dataset the UI and API use.
- **Admins** switch between AWS lab and enterprise from the **Dashboard** without redeploying OpenTofu or Lambda; **viewers** (Cognito group) can browse Dashboard, Inventory, and Findings but cannot change the active dataset.
- Snapshots include **trust-graph material**: nodes, edges, and per-asset normalized previews. Inventory asset detail loads a **neighborhood graph** and normalized trust-graph fields. Toxic-combo paths can link to related inventory assets when they exist in the snapshot.
- API: **`GET /api/me`** (username, groups, role) and **`GET /api/fixtures`** so the Dashboard shows identity, admin vs viewer, and the active fixture.

### Security and operations

- Base secure deploy retained: Cognito login, JWT on the API, private S3 UI, hardened data bucket, origin verification, tagging, budgets, optional WAF/GuardDuty/geo.
- **RBAC**: only admins may call the endpoint that changes the active fixture. Lambda parses Cognito **groups** correctly (including awkward API Gateway string forms) so the demo admin shows as **admin** when in the admin group.
- Lambda IAM: least privilege — read snapshot objects, write only the **active-fixture** key, under the sandbox permissions boundary.
- **test-all** security proof includes Learn and graph URL checks, not only anonymous 401 tests. The UI handles mistaken HTML responses (cache or missing routes) with a clearer message instead of a cryptic JSON parse error.
- Lifecycle stays scripted: one command brings the stack up, with options for data-only updates, outputs, teardown, and tag verification.

### Learn (in the cloud)

- Build-time **learn pack**: raw vs normalized inventory examples (AWS, GCP, enterprise, combined), pipeline stages, Postgres schema metadata, SQL/Cypher templates.
- **Learn → Raw → normalized** loads via dedicated API routes. **Learn → Overview** can show stats from the active snapshot (asset/finding counts, graph node/edge totals).
- Cloud **Postgres lab**: safe SELECT-only queries against tables filled from the snapshot. **Graph / Cypher lab**: queries matching published templates; free-form Cypher and a live writable graph remain on the **local** Neo4j stack.

### Deliberately local only

Full Neo4j graph loads, arbitrary Cypher, and unconstrained Postgres labs run via **Docker Compose** in `netraom-cspm-graph-demo`. The cloud path optimizes for a secure, cheap, mentor-ready demo; the local path optimizes for deep labs.

## What success looks like

Mentors can **log in**, see **admin** role and fixture switches, browse **enterprise-scale** inventory, open an asset with **graph + normalized** detail, use **Learn** without hung loaders, and point to **automated security checks** and this wiki’s **architecture**, **deployment**, and **threat model** pages.

In short, this work demonstrates how to **design, secure, deploy, and explain** a CSPM-style trust graph in a low-cost AWS sandbox — aligned with good security habits, clear architecture, and operable runbooks.