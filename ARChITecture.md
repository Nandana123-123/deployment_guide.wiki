# Architecture — CSPM Trust Graph (cloud + local)

This document describes **how the system is structured**, **how requests flow**, and **how components connect**. Product capabilities (dual fixtures, trust graphs, cloud Learn, RBAC) are summarized in **[Features Added](Features-Added)** on this wiki. For mentor/security narrative see the repo’s `explaination_doc.md`; for extended diagrams see `SYSTEM-DESIGNS.md` when present in your checkout.

---

## 1. Scope

| Mode | Where it runs | Purpose |
|------|----------------|---------|
| **Cloud (primary)** | AWS sandbox via `secure-sandbox-deploy` | Secure, serverless demo for mentors/judges |
| **Local (optional)** | Docker on developer machine | Full Postgres, Neo4j, SQL/Cypher labs |

Both modes share the **same React UI source** (`netraom-cspm-graph-demo/ui`). Cloud injects Cognito login and JWT via `secure-sandbox-deploy/ui-overlay`.

---

## 2. Repository structure

```text
deployment_guide/
├── netraom-cspm-graph-demo/    # Application: UI, FastAPI, fixtures, Docker
├── secure-sandbox-deploy/      # AWS: OpenTofu, Lambda, deploy.ps1
├── netraom-cloud-deploy-lab/   # Lab curriculum and templates
├── ARChITecture.md             # This file
├── SYSTEM-DESIGNS.md           # Extended diagrams and API tables
└── PROJECT_DOCUMENTATION.md    # Project report sections
```

---

## 3. Cloud architecture — logical view

```mermaid
flowchart TB
  subgraph internet["Internet"]
    USER[Browser]
  end

  subgraph edge["Amazon CloudFront"]
    TLS[HTTPS TLS 1.2+]
    HDR[Security headers CSP HSTS]
    FN[Function strip /api prefix]
    HDR2[X-Origin-Verify on API origin]
    GEO[Geo whitelist optional]
    WAF[AWS WAF optional]
  end

  subgraph static["Static tier"]
    S3UI[S3 UI bucket private OAC]
    SPA[React SPA LoginGate]
  end

  subgraph identity["Identity"]
    COG[Cognito User Pool]
    ADM[Group admin]
    VIEW[Group viewer]
  end

  subgraph api_tier["API tier"]
    APIGW[API Gateway HTTP API]
    JWT[JWT authorizer Cognito]
    LAM[Lambda handler Python 3.12]
  end

  subgraph persistence["Data tier"]
    S3DATA[S3 data bucket SSE]
    SNAP[api/snapshots aws enterprise]
    META[manifest active_fixture]
    PACK[learn_pack in Lambda zip]
  end

  subgraph observe["Observability and cost"]
    CW[CloudWatch logs]
    SNS[SNS alarms]
    BUD[AWS Budgets]
  end

  USER --> TLS
  TLS --> S3UI
  TLS --> APIGW
  USER --> COG
  COG --> ADM
  COG --> VIEW
  S3UI --> SPA
  FN --> APIGW
  HDR2 --> APIGW
  JWT --> APIGW
  APIGW --> LAM
  LAM --> S3DATA
  S3DATA --> SNAP
  S3DATA --> META
  LAM --> PACK
  edge -.-> GEO
  edge -.-> WAF
  LAM --> CW
  api_tier --> CW
```

**Design principles**

- **Single origin:** users only bookmark the CloudFront URL; API is `/api/*` on the same host (fewer CORS mistakes).
- **Serverless:** no EC2, RDS, or NAT gateways in the cloud path.
- **Snapshot read model:** Lambda does not scan AWS accounts; it serves pre-generated JSON.
- **Thin write path:** only admins may change `active_fixture.json` in S3.

---

## 4. Cloud architecture — request paths

### 4.1 Page load and login

```mermaid
sequenceDiagram
  participant B as Browser
  participant CF as CloudFront
  participant S3 as S3 UI
  participant C as Cognito

  B->>CF: GET /
  CF->>S3: index.html assets
  S3-->>B: SPA shell
  B->>C: USER_PASSWORD_AUTH
  C-->>B: ID token refresh token
  B->>B: sessionStorage tokens
```

### 4.2 Authenticated API read

```mermaid
sequenceDiagram
  participant B as Browser
  participant CF as CloudFront
  participant GW as API Gateway
  participant L as Lambda
  participant S3 as S3 data

  B->>CF: GET /api/assets Authorization Bearer
  Note over CF: Strip /api Add X-Origin-Verify
  CF->>GW: GET /assets
  GW->>GW: Validate JWT claims groups
  GW->>L: Invoke
  L->>L: Verify origin header
  L->>S3: Read active_fixture + snapshot
  S3-->>L: JSON
  L-->>B: 200 application/json no-store
```

### 4.3 Admin switches fixture

```mermaid
sequenceDiagram
  participant B as Admin browser
  participant CF as CloudFront
  participant L as Lambda
  participant S3 as S3 data

  B->>CF: POST /api/admin/active-fixture fixture_id
  CF->>L: JWT + origin
  L->>L: cognito groups includes admin
  L->>S3: PutObject active_fixture.json
  L-->>B: ok counts
```

---

## 5. Data architecture (cloud)

### 5.1 S3 layout

```text
s3://<prefix>-data/
  api/
    snapshots/
      aws.json
      enterprise.json
    manifest.json
    active_fixture.json    {"fixture_id": "aws" | "enterprise"}
```

### 5.2 Snapshot contents (conceptual)

Each `*.json` snapshot is produced at deploy time by `scripts/generate_snapshot.py` and includes:

- `assets`, `assets_facets`
- `findings`, `finding_paths` (toxic-combo paths)
- `graph_nodes`, `graph_edges` (trust graph for neighborhoods)
- `normalized_by_asset` (per-asset trust-graph preview)
- `tenant_id`, `fixture_id`, `synthetic: true`

### 5.3 Active fixture semantics

All read APIs resolve the active snapshot unless query `fixture=` overrides (where supported). Switching fixture updates **one small JSON file** in S3; no redeploy of CloudFront or Cognito required.

### 5.4 Learn pack

`lambda/api/data/learn_pack.json` is baked into the **Lambda deployment zip** at `tofu apply` time. It powers `/learn/inventory/*`, templates, and cloud-safe SQL/Cypher lab subsets without Neo4j at runtime.

---

## 6. Lambda API surface (cloud)

| Area | Routes (examples) | Notes |
|------|-------------------|--------|
| Session | `GET /me`, `GET /fixtures` | Role from Cognito groups |
| Inventory | `GET /assets`, `GET /assets/{id}`, `GET /assets/{id}/json` | Pagination and filters |
| Findings | `GET /findings`, `GET /findings/{fp}/path` | Path enrichment with related assets |
| Graph | `GET /graph/nodes/{id}/neighborhood`, `GET /graph/schema` | BFS on snapshot edges |
| Admin | `POST /admin/active-fixture` | Admin group only |
| Learn | `GET /learn/...`, `POST /learn/sql`, `POST /learn/cypher` | Pack + snapshot |
| Health | `GET /health` | JWT still required |

Implementation: `secure-sandbox-deploy/lambda/api/handler.py`, helpers `graph_lib.py`, `learn_cloud.py`.

---

## 7. Security architecture (summary)

```mermaid
flowchart LR
  E1[Edge CF geo WAF headers]
  E2[Auth Cognito JWT]
  E3[Transport TLS]
  E4[App origin secret RBAC]
  E5[IAM boundary least privilege]
  E6[Data S3 encrypt private]

  E1 --> E2 --> E3 --> E4 --> E5 --> E6
```

- **JWT authorizer** runs at API Gateway before Lambda.
- **Origin verify** ties “normal” API traffic to CloudFront path.
- **Cognito groups** map to admin vs viewer in Lambda (parse `cognito:groups` including `"[admin]"` string form from API GW).
- **Lambda role:** read `api/*` on data bucket; `PutObject` only on `active_fixture.json`; **permissions boundary** attached.

Full control list: [secure-sandbox-deploy/SECURITY-FEATURES-GUIDE.md](secure-sandbox-deploy/SECURITY-FEATURES-GUIDE.md).

---

## 8. Deploy architecture

```mermaid
flowchart TD
  DEV[Developer PowerShell]
  PS[deploy.ps1 Action up]
  BUILD[build-all-snapshots.ps1]
  LEARN[build_learn_pack.py]
  TOFU[OpenTofu apply infra]
  ZIP[Lambda zip handler + data]
  UP[S3 upload snapshots]
  UI[npm vite build overlay]
  SYNC[s3 sync dist]
  INV[CloudFront invalidation]

  DEV --> PS
  PS --> BUILD
  BUILD --> LEARN
  PS --> TOFU
  TOFU --> ZIP
  BUILD --> UP
  PS --> UI
  UI --> SYNC
  SYNC --> INV
  TOFU --> AWS[(AWS account)]
  UP --> AWS
  SYNC --> AWS
```

**State and secrets**

- `infra/terraform.tfvars` — local, gitignored (passwords, account ids).
- `infra/terraform.tfstate` — local state for this PoC (copy with project folder).
- Operators authenticate with **AWS SSO** (`aws_profile` in tfvars, `$env:AWS_PROFILE` in shell).

---

## 9. Local architecture (Docker)

```mermaid
flowchart LR
  UI[Vite React 5173]
  API[FastAPI 8000]
  PG[(Postgres)]
  NEO[(Neo4j)]
  UI --> API
  API --> PG
  API --> NEO
```

- `POST /demo/load` ingests fixtures into Postgres and Neo4j.
- Graph neighborhoods and Cypher labs use **live** graph DB.
- Not deployed to AWS; used for development and deep Learn labs.

---

## 10. Cloud vs local — capability map

```mermaid
flowchart TB
  subgraph cloud["AWS cloud"]
    C1[Dashboard Inventory Findings]
    C2[Snapshot graphs]
    C3[Learn pack subset]
    C4[Cognito SSO to app]
  end

  subgraph local["Docker local"]
    L1[Same UI pages]
    L2[Neo4j graphs writes]
    L3[Full SQL Cypher]
    L4[Adminer Postgres]
  end
```

---

## 11. Physical AWS resources (typical)

Created and managed by OpenTofu under `secure-sandbox-deploy/infra/`:

- Cognito user pool, app client, groups, demo user
- CloudFront distribution, OAC, optional WAF ACL (us-east-1)
- API Gateway HTTP API, stage, JWT authorizer
- Lambda function, IAM role, log group
- S3 buckets: UI, data, optional access logs
- SNS topic, CloudWatch alarms, budget
- Optional GuardDuty detector

Resource naming: prefix `cspm-<name_suffix>-*` (for example `cspm-nand01`).

---

## 12. ASCII reference (slides)

```text
                    ┌──────────────────────────────────────┐
                    │         Amazon CloudFront             │
                    │  TLS, headers, geo/WAF, /api → GW     │
                    └────────────┬─────────────┬────────────┘
                                 │             │
                          static │             │ /api + JWT
                                 ▼             ▼
                          ┌──────────┐   ┌─────────────┐
                          │ S3  UI   │   │ API Gateway │
                          │ React    │   │ + JWT auth  │
                          └──────────┘   └──────┬──────┘
                                                │
                     User ─login──► Cognito      ▼
                     (admin/viewer)      ┌──────────┐
                                         │  Lambda   │
                                         └─────┬────┘
                                               │ read/write
                                               ▼
                                         ┌──────────┐
                                         │ S3 data  │
                                         │ snapshots│
                                         └──────────┘
```

---

## 13. Exporting diagrams

Mermaid blocks in this file render on GitHub/GitLab or at [mermaid.live](https://mermaid.live) for PNG/SVG export.

---

*Document: ARChITecture — CSPM Trust Graph deployment guide repository.*