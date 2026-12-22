<div align="center">

<img src="./assets/engineering-banner.svg" alt="Yesh Pal — Azure Cloud &amp; DevOps Engineer. Secure infrastructure, automated delivery, reliable platforms." width="100%">

<h1>Yesh Pal</h1>

<strong>Azure Cloud &amp; DevOps Engineer | Cloud Security | Infrastructure Automation</strong>

Based in India · Open to UAE relocation (Dubai / Abu Dhabi) · Permanent &amp; contract roles

[LinkedIn](https://www.linkedin.com/in/yesh-pal/) · [GitHub Repositories](https://github.com/yeshpal-devops?tab=repositories)

</div>

## Engineering focus

I work on Azure cloud infrastructure, networking, security and production operations, with 4+ years of Cloud and DevOps experience. I focus on repeatable infrastructure, secure application connectivity, practical automation and structured incident troubleshooting.

- **Cloud engineering:** Azure compute, storage, virtual networks, peering, NSGs, VPN, Application Gateway / WAF and private connectivity.
- **Infrastructure delivery:** Terraform modules, environment configuration, Azure DevOps and GitHub Actions.
- **Cloud security:** Microsoft Defender, Entra ID, RBAC, Key Vault, infrastructure hardening and security assessment.
- **Production operations:** Azure Monitor, Log Analytics, infrastructure troubleshooting, change validation and PostgreSQL migration readiness assessments.
- **Automation:** PowerShell, Azure CLI, Bash and Python; applying software engineering practices to operational problems.

## Selected engineering projects

These are public, production-style portfolio projects and labs, not claims of live enterprise deployments. Each entry distinguishes code that exists today from work still planned.

| Repository | What the code demonstrates | Status |
| :--- | :--- | :--- |
| [**Azure Enterprise Infrastructure**](https://github.com/yeshpal-devops/terraform-azure-enterprise-infra) | Reusable Terraform modules for networking, VMs, Bastion, Key Vault, AKS, ACR, Azure SQL, Storage and Log Analytics. [Dev configuration](https://github.com/yeshpal-devops/terraform-azure-enterprise-infra/tree/main/Environment/Dev) · [Modules](https://github.com/yeshpal-devops/terraform-azure-enterprise-infra/tree/main/Modules) | IaC lab; Dev code present, Prod scaffold |
| [**DevOps Health API**](https://github.com/yeshpal-devops/devops-health-api) | Python/Flask REST health endpoints, pytest tests, Gunicorn, non-root Docker runtime, Compose hardening and health checks. [API](https://github.com/yeshpal-devops/devops-health-api/blob/main/app.py) · [Dockerfile](https://github.com/yeshpal-devops/devops-health-api/blob/main/Dockerfile) · [Tests](https://github.com/yeshpal-devops/devops-health-api/blob/main/test_app.py) | Local-first demo; local demo; validation and cloud deployment tracked separately |
| [**Azure Landing Zone — Monolithic App**](https://github.com/yeshpal-devops/azure-landing-zone-monolithic-app) | Dev/QA/UAT/Prod configuration scaffolds, Azure Storage backend declarations, Azure DevOps pipeline definitions and security/AKS engineering notes. [Pipelines](https://github.com/yeshpal-devops/azure-landing-zone-monolithic-app/tree/main/azure-pipelines) · [Design &amp; labs](https://github.com/yeshpal-devops/azure-landing-zone-monolithic-app/tree/main/docs) | Work in progress; module implementation and environment promotion incomplete |

## Portfolio catalogue

![Engineering portfolio map](assets/portfolio-architecture.svg)

These 15 engineering repositories include Terraform, application delivery, cloud security, platform operations and AI reference labs. Architecture documents and automated validation are included where applicable. None implies a live customer deployment or professional credential.

### Cloud & infrastructure

- [terraform-azure-enterprise-infra](https://github.com/yeshpal-devops/terraform-azure-enterprise-infra) — Azure Enterprise IaC.
- [azure-landing-zone-monolithic-app](https://github.com/yeshpal-devops/azure-landing-zone-monolithic-app) — Azure Landing Zone Delivery.
- [enterprise-azure-secure-platform](https://github.com/yeshpal-devops/enterprise-azure-secure-platform) — Secure Azure Hub & Spoke.
- [azure-private-storage-foundation](https://github.com/yeshpal-devops/azure-private-storage-foundation) — Private Azure Storage.
- [aws-terraform-infrastructure](https://github.com/yeshpal-devops/aws-terraform-infrastructure) — AWS Isolated VPC Foundation.

### DevOps & platform

- [Azure-Infra-CI](https://github.com/yeshpal-devops/Azure-Infra-CI) — Azure Network Infrastructure CI.
- [devops-health-api](https://github.com/yeshpal-devops/devops-health-api) — Containerized Health API.
- [aks-gitops-platform](https://github.com/yeshpal-devops/aks-gitops-platform) — AKS GitOps Promotion.
- [kubernetes-gitops-policy-gate](https://github.com/yeshpal-devops/kubernetes-gitops-policy-gate) — Kubernetes Policy Gate.

### Security & operations

- [secure-software-supply-chain](https://github.com/yeshpal-devops/secure-software-supply-chain) — Signed Release Verification.
- [azure-cloud-security-posture](https://github.com/yeshpal-devops/azure-cloud-security-posture) — Azure Security Posture.
- [multi-cloud-finops-automation](https://github.com/yeshpal-devops/multi-cloud-finops-automation) — Multi-Cloud FinOps.
- [sre-observability-platform](https://github.com/yeshpal-devops/sre-observability-platform) — SRE Burn-Rate Monitor.

### Forward-deployed engineering labs

- [cloud-incident-triage-assistant](https://github.com/yeshpal-devops/cloud-incident-triage-assistant) — Incident Triage Assistant.
- [enterprise-rag-knowledge-assistant](https://github.com/yeshpal-devops/enterprise-rag-knowledge-assistant) — Enterprise Knowledge Assistant.

## How I approach delivery

A reference workflow for the platforms I aim to build: reviewable infrastructure, verifiable security controls and operational ownership. This diagram describes a target engineering pattern, not a fully implemented pipeline in the repositories above.

```mermaid
flowchart LR
    A["Source & PR"] --> B["Test & validate"]
    B --> C["Security checks"]
    C --> D["Review & approve"]
    D --> E["Deploy infrastructure / app"]
    E --> F["Observe & operate"]
    F -. "Feedback" .-> A
```

## Technical stack

| Domain | Tools & practices |
| :--- | :--- |
| Azure cloud | Virtual Networks, VMs, AKS, ACR, Application Gateway, Storage, Bastion, Azure SQL |
| Infrastructure as code | Terraform, modular configuration, remote-state design |
| CI/CD and containers | Azure DevOps, GitHub Actions, Docker, Kubernetes |
| Identity and security | Entra ID, Azure RBAC, Key Vault, Microsoft Defender, WAF |
| Automation and software | PowerShell, Azure CLI, Bash, Python, Flask, pytest |
| Networking and reliability | DNS, TLS, VPN, VNet peering, Azure Monitor, Log Analytics, incident analysis |

## What I am building toward

My next step is to extend cloud and DevOps engineering into platform engineering, DevSecOps and Forward Deployed Engineering (FDE): translating requirements into working software, secure deployments and measurable operational outcomes.

- **Secure Azure platform:** complete reusable modules, private connectivity, protected state and credential-free delivery.
- **Software delivery:** extend the Python API with reliable automated tests, container scanning and an Azure deployment.
- **Reliability and DevSecOps:** GitOps, signed artifacts, telemetry, SLOs, recovery drills and policy-driven infrastructure.
- **FDE / AI integration:** production Python APIs, SQL, retrieval-augmented generation (RAG), evaluations and human-approved enterprise workflows.

These are development priorities, not completed projects or claims of professional FDE/AI experience.

## Professional background

My current role is Azure-focused DevOps engineering, covering infrastructure operations, application connectivity, cloud security and automation. See [LinkedIn](https://www.linkedin.com/in/yesh-pal/) for my employment history, education and Microsoft certification details.

**Target opportunities:** Senior Cloud Engineer, Senior DevOps Engineer, DevSecOps Engineer, Platform Engineer and forward-deployed engineering opportunities aligned with my developing software and AI delivery skills.

---

<div align="center">

<strong>Design for security. Automate for consistency. Operate for reliability.</strong>

[Connect on LinkedIn](https://www.linkedin.com/in/yesh-pal/) · [Explore my work](https://github.com/yeshpal-devops?tab=repositories)

</div>
