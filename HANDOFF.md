# HANDOFF: Multi-Cloud Observability (OpenTelemetry into Cloud Monitoring)

Attach or paste this file at the start of a new chat. Nothing in this project has been built yet unless stated. It holds the agreed direction, the constraints and the open decisions, so the new chat can start from the plan instead of from zero.

- Repo: `gcp-multicloud-observability` (GitHub `bikram-singh`, local `D:\DevOps\1_Bikram\GitHub-Repos-Final\gcp-multicloud-observability`)
- Suggested GCP project ID: `multicloud-observability` (IDs are global, 6 to 30 characters; add a suffix if taken)
- Suggested Medium title: One Dashboard for Three Clouds: OpenTelemetry and Cloud Monitoring on GCP, AWS and Azure
- Estimated effort: 2 to 3 days

## Goal

One monitoring view for workloads running on GCP, AWS and Azure. Metrics, logs and traces from all three clouds land in Google Cloud Monitoring, Logging and Trace, with one dashboard, alerts and an SLO.

## Architecture idea

```
 GCP VM / Cloud Run -- Ops Agent / OTel Collector --\
 AWS EC2 ---------- OTel Collector (WIF, no key) ----> Cloud Monitoring, Logging, Trace
 Azure VM --------- OTel Collector (WIF, no key) ---/        |
                                                      Dashboard + alert policy + SLO
```

- A small sample app (two services calling each other) runs in each cloud so there are real traces and metrics.
- Collectors on AWS and Azure authenticate to GCP with Workload Identity Federation (credential configuration file), no service account keys.

## Phases and effort

| Phase | What | Effort |
|---|---|---|
| 0 | Project, billing, Terraform and GitHub Actions with OIDC, repo skeleton | 0.5 day |
| 1 | GCP: sample app, Ops Agent or OTel Collector, first metrics and logs | 0.5 day |
| 2 | AWS: EC2 with collector, WIF to GCP | 0.5 day |
| 3 | Azure: VM with collector, WIF to GCP | 0.5 day |
| 4 | Unified dashboard, alert policy (for example high error rate), SLO | 0.5 day |
| 5 | Cross-cloud trace (service in one cloud calls a service in another) | 0.5 day |
| Docs | Word guide, README, diagram, article | about 1 day, spread across phases |

Optional stretch: Managed Service for Prometheus scraping a small cluster.

## Cost

Very low: tiny VMs (t3.micro and B1s class) on free tier or credit. Cloud Monitoring, Logging and Trace have generous free allotments for a lab. Destroy VMs each evening.

## Verify at the start

- The exact collector distribution and exporter to use on AWS and Azure (Google-built OTel Collector versus the contrib collector with the Google Cloud exporter).
- How WIF credentials are handed to a collector on a non-GCP VM (credential config file plus an AWS role or an Azure managed identity).

## Evidence for the article

Dashboard with all three clouds, a trace spanning two clouds, an alert firing and recovering, the SLO burn view.

## Open decisions

- Which sample app to use (a tiny Node or Python app is enough).
- Whether Prometheus stretch is in.
- Regions (suggest the nearest to India for all three to keep latency and cost low).

## Common context (same in every repo handoff)

### Who

- Bikram, GCP Infrastructure and DevOps Lead at Wipro, Gurgaon. Builds hands-on projects, each with a GitHub repo, a local Word guide and a Medium article. GitHub user `bikram-singh`. Domain `gcpcloudhub.in` (DNS in Cloud DNS).
- Has free-tier AWS and Azure accounts (created around 25 Dec 2026) and a GCP organization.
- Done before (reuse as background): AWS to GCP migration, multi-cloud DNS hub (do not change that finished repo), HA VPN to Azure with BGP, NCC lab.

### Hard constraints

- Never touch the AgentOps projects (`gcp-agentops-platform-1`, `gcp-agentops-sandbox-1`, platform SVC 1). Never delete them or unlink their billing. The AgentOps URLs (`agentops.gcpcloudhub.in`, `admin.agentops.gcpcloudhub.in`) must stay live.
- The GCP billing account allows only a limited number of linked projects and all slots are in use. To get a slot: finish the running project, delete its GCP project and unlink billing (as done for `aws-to-gcp-mig`), or request another quota increase (approved the same day last time). One lab project at a time.
- Do not use the AWS management account. Keep the AWS account itself after the project.
- Destroy everything when done (Terraform destroy), ideally each evening. Keyless auth only (Workload Identity Federation for GitHub Actions). Never commit `tfplan`, `terraform.tfvars`, `backend.tf` or keys.
- Ask before anything expensive or irreversible. Create nothing until the plan is agreed.

### How Bikram wants to be helped

- Step by step, one step at a time, with terms explained (newer to AWS and Azure).
- Console work: numbered steps saying exactly where to click, plus the arrow click path (for example Billing and Cost Management → Data Exports → Create).
- Commands: ONE single combined block, one command per line, labelled with the terminal it is for. Interactive prompts in their own block. No `gcloud auth login` each time.
- If a block needs a file or zip, send the file FIRST and tell him to save it in the repo root; zips never include `.gitignore` or README. PowerShell commands assume the zip is in the repo root.
- Keep a running Word guide (local, git-ignored, never in the repo or zips), updated at every step without being reminded: plain SOP, short why, numbered clicks, a check.
- Screenshots: he sends them in chat; file them under `docs/snapshots/<aws|azure|gcp>`, originals, unedited; drop wrong or irrelevant ones.
- Medium article: both `.md` and `.html`, emoji, architecture diagram, ASCII diagram, real service logos (icon folders `GCP-svg-icons`, `AWS-svg-icons`, `Azure-svg-icons` under `D:\DevOps\1_Bikram\`).
- Finish each project in 3 to 4 days at most. Show a preview and get approval before visual or design changes.

### Pipeline (how we proceed)

| # | Project (repo) | Status | Azure-credit heavy? |
|---|---|---|---|
| 1 | Azure to GCP migration (`azure-to-gcp-migration`) | In progress | Yes |
| 2 | Multi-cloud FinOps dashboard (`gcp-multicloud-finops`) | In progress | No |
| 3 | GCP as a transit hub (`gcp-multicloud-transit-hub`) | Queued | Yes (Azure VPN gateway) |
| 4 | Multi-cloud Kubernetes fleet (`gcp-multicloud-k8s-fleet`) | Queued | Yes (AKS) |
| 5 | Multi-cloud DR and failover (`gcp-multicloud-dr-failover`) | Queued | Yes |
| 6 | Messaging bridge (`gcp-multicloud-messaging-bridge`) | Queued | Yes (Service Bus) |
| 7 | Single identity (`gcp-multicloud-identity-federation`) | Queued | Light |
| 8 | Security log lake (`gcp-multicloud-security-lake`) | Queued | Light |
| 9 | Observability (`gcp-multicloud-observability`) | Queued | Light |
| 10 | Gemini gateway (`gcp-multicloud-gemini-gateway`) | Queued | No |
| 11 | Database CDC to BigQuery (`gcp-multicloud-cdc-bigquery`) | Queued | No (AWS RDS) |
| 12 | Policy-as-code (`multicloud-policy-as-code`) | Queued | No |

Order rule: Azure-credit-heavy projects first (the Azure trial credit usually ends 30 days after sign-up; if the account was created on 25 Dec 2026, that is about 24 Jan 2027). AWS and GCP-only projects come after. Realistically 4 to 6 of these will fit in the time; do them one at a time.

### How to start in the new chat

1. Attach this file and say which project you are starting.
2. Confirm names and the open decisions below.
3. Get a plan (architecture, order of steps, cost safeguards) and approve it.
4. Build step by step; the Word guide, screenshots and README grow with each step.
5. Write the article, then destroy the lab and free the GCP project slot.
