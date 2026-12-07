Application and data
We extended the cloud app beyond a single static snapshot. The deployment now supports two synthetic estates: a small AWS lab (on the order of eight assets) and a larger enterprise story (around five hundred assets and hundreds of findings). Both live in S3 as separate snapshot files, with a manifest that describes them and an active fixture file that records which dataset the UI and API are using.

Admins can switch between the AWS lab and enterprise from the Dashboard without redeploying OpenTofu or Lambda. That switch updates the active fixture in S3 and refreshes what Inventory, Findings, and the graphs show. Viewers (a separate Cognito group) can still browse Dashboard, Inventory, and Findings but cannot change the active dataset.

Each snapshot now carries full trust-graph material: nodes, edges, and per-asset normalized previews. On Inventory → asset detail, the app loads a neighborhood graph (nodes and edges within a few hops) and shows normalized trust-graph fields beside the usual portal-style metadata. Toxic-combo finding paths can link back to related inventory assets when those assets exist in the snapshot. The API exposes /api/me (username, groups, role) and /api/fixtures so the Dashboard can show who you are, whether you are admin or viewer, and which fixture is active.

Security and operations
The base secure deploy (Cognito login, JWT on the API, private S3 UI, hardened data bucket, origin verification, tagging, budgets, and optional WAF, GuardDuty, and geo rules) was kept and tightened for the new behaviour.

Role-based access uses Cognito admin and viewer groups. Only admins may call the endpoint that changes the active fixture. We fixed a bug where the demo admin appeared as viewer because API Gateway passed the admin group in an awkward string form; Lambda now parses groups correctly so demo@nandana.sandbox shows as admin when that user is in the admin group.

Lambda IAM stays least privilege: read snapshot objects and write only the active-fixture key, under the sandbox permissions boundary. The deploy script can run a full security proof (test-all), including checks on Learn and graph URLs, not only anonymous 401 tests. The cloud UI also handles mistaken HTML responses (for example from cache or missing routes) with a clearer message instead of a cryptic JSON parse error.

Lifecycle remains scripted: one command brings the stack up (build snapshots, apply infra, upload data, build UI, invalidate CloudFront), with options for data-only updates, outputs, teardown, and tag verification.

Learn (in the cloud)
Teaching flows that used to depend only on local Docker are partially available on the deployed site. At build time we bundle a learn pack with raw versus normalized inventory examples (AWS, GCP, enterprise, and a combined view), pipeline stage descriptions, Postgres schema metadata, and SQL/Cypher templates.

In the browser, Learn → Raw → normalized loads that content through dedicated API routes instead of hanging on missing backends. Learn → Overview can show stats derived from the active snapshot (asset and finding counts plus graph node and edge totals). The Postgres lab on cloud supports safe SELECT-only queries against tables filled from the snapshot. The Graph / Cypher lab supports running queries that match the published templates (for example beginner analytics templates); free-form Cypher and a live writable graph remain on the local Neo4j stack.

Deploy and developer experience
Deployment automation builds both snapshots and the learn pack, uploads them with the UI, and packages graph helpers inside Lambda so neighborhoods work without Neo4j in AWS. The Cognito UI overlay patches the API client for same-origin /api calls with JWTs and replaces the Dashboard with fixture switches and role display.

Documentation was expanded for mentors and submission: project documentation, an explanation walkthrough, updated system design diagrams, and runbook notes for common graph and Learn errors.

What we deliberately kept local
Full Neo4j graph loads, arbitrary Cypher, and unconstrained Postgres labs still run via Docker Compose in netraom-cspm-graph-demo. The cloud path optimizes for a secure, cheap, mentor-ready demo; the local path optimizes for deep hands-on labs.

