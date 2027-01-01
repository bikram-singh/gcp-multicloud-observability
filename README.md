<div align="center">

# 📈 gcp-multicloud-observability

### One Observability View Across Three Clouds

### OpenTelemetry · Cloud Monitoring · Cloud Logging · Cloud Trace · Dashboards and SLOs

[![Terraform](https://img.shields.io/badge/Terraform--IaC-844FBA?logo=terraform&logoColor=white)](https://www.terraform.io)
[![Google Cloud](https://img.shields.io/badge/Google%20Cloud--GCP-4285F4?logo=googlecloud&logoColor=white)](https://cloud.google.com)
[![AWS](https://img.shields.io/badge/AWS--Amazon-FF9900?logo=amazonwebservices&logoColor=white)](https://aws.amazon.com)
[![Azure](https://img.shields.io/badge/Azure--Microsoft-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Status](https://img.shields.io/badge/Status--Planned,%20not%20built%20yet-F59E0B)](#-status)

![One Observability View Across Three Clouds](docs/images/architecture.png)

</div>

---

## 🚧 Status

**Planned, not built yet.** The design and plan are ready. Alert rules and SLO targets are still to be agreed.

---

## 🎯 What this project shows

A collector on a VM in each cloud sends metrics, logs and traces to GCP, so one set of dashboards and alerts covers everything.

- **One collector design** reused in all three clouds.
- **Metrics, logs and traces** in Cloud Monitoring, Logging and Trace.
- **One dashboard** and alert policies for all three VMs.
- **An SLO** on the sample app.
- **Everything as code.**

---

## 🧭 Architecture

The diagram above is the planned design. The flow, step by step:

1. A sample app runs on a VM in AWS, Azure and GCP.
2. An OpenTelemetry Collector on each VM gathers metrics, logs and traces.
3. Each collector sends data over OTLP to GCP using Workload Identity or a service account.
4. Cloud Monitoring, Logging and Trace store the three signal types.
5. A dashboard, alert policies and an SLO show the health of all three VMs.

> The diagram is a first version. It will be updated as each phase is built and tested.

---

## 🗺️ Build plan

| # | Phase | Effort | Done |
|---|---|---|---|
| 0 | Project, Terraform, GitHub Actions with OIDC | 0.5 day | ⬜ |
| 1 | Test VMs and sample app in three clouds | 1 day | ⬜ |
| 2 | Collector setup and GCP intake | 1 day | ⬜ |
| 3 | Dashboards | 0.5 day | ⬜ |
| 4 | Alerts and SLO | 0.5 day | ⬜ |
| 5 | Docs | 0.5 day | ⬜ |

Total: about 3 to 4 days of build plus documentation. Each phase ends with a check and screenshots.

---

## 📁 Repository structure

Planned layout. Folders appear as each phase is built.

```text
gcp-multicloud-observability/
├── README.md
├── HANDOFF.md
├── .github/
│   └── workflows/        Terraform plan and apply, one per cloud
├── terraform/
│   ├── aws/          VPC and EC2
│   ├── azure/        VNet and VM
│   └── gcp/          VM, monitoring dashboards, alert policies, SLO
├── collector/            OpenTelemetry Collector config
├── scripts/              checks and tests
└── docs/
    ├── images/           architecture.svg, architecture.png
    ├── runbooks/         one short runbook per phase
    └── snapshots/
        ├── aws/
        ├── azure/
        └── gcp/
```

---

## 💰 Cost and cleanup

Three small VMs plus Monitoring, Logging and Trace at low volume. Build it in one or two days and destroy it each evening with `terraform destroy`. The Azure trial credit usually ends 30 days after sign-up, so start early. Costs below are estimates to check with the pricing calculators.

---

## 📚 More

- [HANDOFF.md](HANDOFF.md): the agreed plan, constraints and open decisions for this project
- Medium article: to be written after the build
- Screenshots are kept in `docs/snapshots/` in one folder per cloud
