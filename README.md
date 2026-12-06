![Amritpal Singh — Azure Cloud and DevOps Engineering](assets/engineering-header.svg)

**Senior Consultant · Cloud, DevOps & IT Infrastructure**  
capSpire India LLP · Gurugram, India

[LinkedIn](https://www.linkedin.com/in/amritpal1435/) · [Architecture notebook](docs/architecture.md) · [Repositories](https://github.com/amritpal1435?tab=repositories)

I engineer secure, repeatable Azure infrastructure and automate its delivery and operations. My work brings together cloud networking, infrastructure as code, identity security, observability and enterprise IT governance.

## 01 / Engineering impact

| Operational automation | Service reliability | Deployment engineering |
| :--- | :--- | :--- |
| **~40%** reduction in manual operational effort through PowerShell and Azure CLI | **99.9%** service availability in Microsoft 365 and enterprise email security | **Dev → QA → Prod** multi-stage CI/CD and controlled release workflows |

## 02 / Architecture in practice

### Enterprise Azure platform — high-level design

```mermaid
flowchart TD
    DEV["Engineers / Git Repositories"] --> CICD["Azure DevOps / GitHub Actions"]
    CICD --> IAC["Terraform Modules"]
    IAC --> GOV["Management Groups / Subscriptions"]
    ID["Microsoft Entra ID"] --> GOV
    GOV --> HUB["Connectivity Subscription - Hub VNet"]
    GOV --> SPOKE["Application Subscriptions - Spoke VNets"]
    HUB <-->|VNet peering| SPOKE
    HUB --> FW["Azure Firewall / Bastion"]
    SPOKE --> APP["Workload Subnets / NSGs / VMs"]
    APP --> KV["Key Vault via Managed Identity"]
    APP --> MON["Azure Monitor / Log Analytics"]
    APP --> DR["Backup / Site Recovery"]
    CICD --> STATE["Azure Storage - Terraform State"]
    classDef cloud fill:#173B3F,stroke:#5ED5C8,color:#FFFFFF
    classDef security fill:#503A25,stroke:#E8B36A,color:#FFFFFF
    class DEV,CICD,IAC,GOV,HUB,SPOKE,APP,MON,DR cloud
    class ID,FW,KV,STATE security
```

*Independent reference design. Not a representation of employer production infrastructure.*

**Design notebook:** explore the individual HLDs, design decisions and implementation considerations.

| Design study | Focus |
| :--- | :--- |
| [01 · Landing zone & networking](docs/architecture.md#1-azure-landing-zone--network-architecture) | Hub-and-spoke, workload isolation and governance |
| [02 · Terraform & CI/CD](docs/architecture.md#2-terraform-infrastructure--cicd-automation) | Modular IaC, state isolation, approvals and deployment |
| [03 · Identity & security](docs/architecture.md#3-identity-cloud-security--endpoint-compliance) | Entra ID, Intune, RBAC and Key Vault |
| [04 · Resilience & monitoring](docs/architecture.md#4-monitoring-backup--operational-resilience) | Observability, backup and disaster recovery |

[Read the complete architecture notebook →](docs/architecture.md)

## 03 / Engineering portfolio

A roadmap of independent public projects to demonstrate practical implementation of these reference designs. Each item is planned; repository links will be added as code is published.

| Project | Intended deliverable |
| :--- | :--- |
| `azure-landing-zone-terraform` | Modular hub-and-spoke platform infrastructure |
| `azure-terraform-modules` | Reusable Azure resource modules and examples |
| `azure-devops-cicd-pipelines` | YAML-based multi-environment delivery |
| `azure-powershell-automation` | Operational scripts and resource inventory |
| `azure-monitoring-backup-dr` | Monitoring and recovery reference runbooks |
| `entra-intune-security-automation` | Identity and endpoint security examples |

## 04 / Technical capabilities

![Azure](https://img.shields.io/badge/Azure-173B3F?style=flat-square&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-173B3F?style=flat-square&logo=terraform&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-173B3F?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-173B3F?style=flat-square&logo=githubactions&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-173B3F?style=flat-square)
![Git](https://img.shields.io/badge/Git-173B3F?style=flat-square&logo=git&logoColor=white)

| Discipline | Core capabilities |
| :--- | :--- |
| Cloud platform | Azure VMs, storage, VNets, NSGs, peering, Firewall, Application Gateway, Load Balancer |
| Infrastructure as code | Terraform, ARM/Bicep, remote state, environment isolation |
| Delivery & automation | Azure DevOps, GitHub Actions, Git, PowerShell, Bash, Azure CLI |
| Identity & security | Entra ID, hybrid AD, Conditional Access, MFA, RBAC, Key Vault, Intune |
| Reliability | Azure Monitor, Log Analytics, Application Insights, Azure Backup, Site Recovery |
| Enterprise infrastructure | Microsoft 365, Windows Server, Linux, Hyper-V, VMware |
| Governance | ITIL, incident/change management, ISO 27001:2022 ISMS |
| Additional familiarity | Docker, AKS, AWS fundamentals |

## 05 / Professional credentials

| Credential | Certification |
| :--- | :--- |
| AZ-305 | Microsoft Certified: Azure Solutions Architect Expert |
| AZ-104 | Microsoft Certified: Azure Administrator Associate |
| AZ-900 | Microsoft Certified: Azure Fundamentals |
| MS-900 | Microsoft 365 Certified: Fundamentals |
| ISO 27001:2022 | ISMS Lead Auditor |
| NIELIT | O Level Computer Certification |

<details>
<summary><b>Professional journey & education</b></summary>

| Organization | Role | Period |
| :--- | :--- | :--- |
| capSpire India LLP | Senior Consultant – Cloud, DevOps & IT Infrastructure | Apr 2025 – Present |
| Banyan Nation | IT Infrastructure Operations Manager | Dec 2023 – Apr 2025 |
| Balaji Railroad Systems (BARSYL) | Senior IT Engineer | Nov 2022 – Nov 2023 |
| Larsen & Toubro | IT System Engineer | Oct 2018 – Nov 2022 |
| RapidTech IT Services | Technical Support Associate | Jul 2016 – Oct 2018 |
| Ensure Support Services India | Resident Engineer – IT | Oct 2014 – Jun 2016 |
| HCL Infosystems | Technical Associate | Nov 2010 – Sep 2014 |

**Education:** B.E. – Computer Science & Engineering; Engineering Diploma – Electronics Engineering.

</details>

## 06 / GitHub activity

[![GitHub statistics](https://github-readme-stats.vercel.app/api?username=amritpal1435&show_icons=true&hide_rank=true&hide_border=true&bg_color=152629&title_color=5ED5C8&text_color=E7F0ED&icon_color=E8B36A)](https://github.com/amritpal1435)

[View contributions and public repositories →](https://github.com/amritpal1435?tab=repositories)

*Activity statistics are supplied by an external service and may be limited while the portfolio is being developed.*

---

**Design for security. Automate for consistency. Operate for reliability.**

Learning references, including the [Cloudsucess channel](https://www.youtube.com/@Cloudsucess), are listed in the [architecture notebook](docs/architecture.md). Individual tutorial HLDs have not yet been verified.
