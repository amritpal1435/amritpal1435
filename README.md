<div align="center">

# 👋 Hi, I'm Amritpal Singh

### Azure Cloud & DevOps Engineer | Infrastructure Automation | Cloud Security

**Senior Consultant – Cloud, DevOps & IT Infrastructure | Gurugram, India**

![Experience](https://img.shields.io/badge/IT_Experience-15%2B_Years-0078D4?style=for-the-badge)
![Azure](https://img.shields.io/badge/Microsoft_Azure-Cloud-0078D4?style=for-the-badge)
![Terraform](https://img.shields.io/badge/Terraform-IaC-844FBA?style=for-the-badge&logo=terraform&logoColor=white)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Amritpal_Singh-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/amritpal1435/)

[About](#about-me) • [Portfolio](#portfolio-roadmap) • [Architecture](#architecture-blueprints) • [Skills](#technical-stack) • [Certifications](#certifications) • [GitHub activity](#github-activity--statistics)

</div>

---

## About me

I am an Azure Cloud & DevOps professional with **15+ years of progressive IT experience** across enterprise infrastructure, cloud operations, automation and information security. Currently, I work as a Senior Consultant – Cloud, DevOps & IT Infrastructure at capSpire India LLP.

My focus is building secure, reliable and repeatable cloud infrastructure using Microsoft Azure, Terraform, Azure DevOps, GitHub Actions, PowerShell and Azure CLI. I combine hands-on infrastructure engineering with operational governance, identity security and service reliability.

| Professional impact | Experience |
| :--- | :--- |
| **~40%** reduction in manual operational effort | Azure infrastructure automation with PowerShell and Azure CLI |
| **~30%** reduction in manual effort in a previous role | PowerShell automation for recurring administration tasks |
| **99.9%** service availability | Microsoft 365 administration and enterprise email security |
| **Multi-stage CI/CD** | Build, artifact packaging, release and approval workflows across Dev, QA and Production |

## Portfolio roadmap

The following are proposed public, independently developed reference projects based on my professional areas of expertise. Repository links will be added when the projects are published.

| Planned repository | Scope | Technology |
| :--- | :--- | :--- |
| `azure-landing-zone-terraform` | Hub-and-spoke networking, resource organization, NSGs and governance | Azure, Terraform |
| `azure-terraform-modules` | Reusable VM, VNet, subnet, NSG, storage and load balancer modules | Terraform, HCL |
| `azure-devops-cicd-pipelines` | Multi-stage infrastructure and application delivery, approvals and environment isolation | Azure DevOps, YAML, GitHub Actions |
| `azure-powershell-automation` | Infrastructure inventory, compliance checks, operational reporting and provisioning scripts | PowerShell, Azure CLI |
| `azure-monitoring-backup-dr` | Monitoring, alerts, backup and disaster recovery reference designs and runbooks | Azure Monitor, Log Analytics, Azure Backup, ASR |
| `entra-intune-security-automation` | Identity governance, RBAC, MFA, Conditional Access and endpoint compliance reference examples | Entra ID, Intune, PowerShell |

## Architecture blueprints

These diagrams are illustrative portfolio reference designs, not representations of an employer's production systems.

### 1. Azure hub-and-spoke infrastructure

```mermaid
flowchart TD
    MG[Management groups and governance] --> CON[Connectivity subscription]
    MG --> APP[Application subscriptions]
    CON --> HUB[Hub VNet - firewall and shared connectivity]
    APP --> DEV[Dev spoke VNet]
    APP --> PROD[Production spoke VNet]
    HUB <-->|VNet peering| DEV
    HUB <-->|VNet peering| PROD
    DEV --> D[Dev subnets and NSGs]
    PROD --> P[Production subnets and NSGs]
    P --> VM[Application VMs and load balancer]
    VM -. Diagnostics .-> MON[Azure Monitor and Log Analytics]
    MG -. Governance .-> POL[Azure Policy and RBAC]
```

**Design focus:** network segmentation, controlled connectivity, least-privilege access, subscription isolation and centralized monitoring.

### 2. Terraform and CI/CD delivery

```mermaid
flowchart LR
    G[Git repository] --> PR[Pull request]
    PR --> V[Format and validate]
    V --> PLAN[Terraform plan - Dev]
    PLAN --> A[Review plan]
    A --> DEV[Apply to Dev]
    DEV --> QP[Plan and apply to QA]
    QP --> T[Validation tests]
    T --> PP[Production plan]
    PP --> AP[Production approval]
    AP --> PROD[Apply to Production]
    ST[(Azure Storage - separate state per environment)] -. Remote state .-> PLAN
    ST -. Remote state .-> QP
    ST -. Remote state .-> PP
```

**Design focus:** reusable IaC modules, environment-specific state and configuration, reviewed plans, controlled promotion and deployment consistency. Production applies should use the reviewed production plan and an appropriately scoped identity.

### 3. Identity security and operational resilience

```mermaid
flowchart TD
    U[Users and administrators] --> ID[Microsoft Entra ID]
    ID --> CA[Conditional Access and MFA]
    CA --> RB[Azure RBAC - least privilege]
    RB --> AZ[Azure resources]
    ID --> INT[Intune device compliance]
    INT -. Device compliance signals .-> CA
    AZ --> MON[Azure Monitor and Log Analytics]
    AZ --> BK[Azure Backup]
    AZ --> DR[Azure Site Recovery - supported workloads]
    MON --> AL[Alerts and operational response]
```

**Design focus:** identity-driven access, endpoint compliance, monitoring, recoverability and incident response.

## Technical stack

| Category | Technologies |
| :--- | :--- |
| Cloud infrastructure | ![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square) ![AWS](https://img.shields.io/badge/AWS-Baseline-232F3E?style=flat-square) |
| Infrastructure as Code | ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white) ![Bicep](https://img.shields.io/badge/ARM%20%2F%20Bicep-0078D4?style=flat-square) |
| CI/CD and version control | ![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D4?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |
| Scripting and automation | ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square) ![Azure CLI](https://img.shields.io/badge/Azure_CLI-0078D4?style=flat-square) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) |
| Containers (working familiarity) | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![AKS](https://img.shields.io/badge/AKS-326CE5?style=flat-square&logo=kubernetes&logoColor=white) |
| Identity and security | Microsoft Entra ID, Conditional Access, MFA, SSPR, RBAC, Intune, Key Vault, hybrid AD |
| Networking | VNets, subnets, NSGs, VNet peering, Azure Firewall, Application Gateway, Load Balancer |
| Monitoring and resilience | Azure Monitor, Log Analytics, Application Insights, Azure Backup, Azure Site Recovery |
| Enterprise IT | Microsoft 365, Exchange Online, SharePoint, Teams, Windows Server, Linux, Hyper-V, VMware |
| Governance | ITIL, incident and change management, Agile/Scrum, ISO 27001:2022 ISMS |

## Certifications

| Certification | Credential / exam |
| :--- | :--- |
| Microsoft Certified: Azure Administrator Associate | AZ-104 |
| Microsoft Certified: Azure Solutions Architect Expert | AZ-305 |
| Microsoft Certified: Azure Fundamentals | AZ-900 |
| Microsoft 365 Certified: Fundamentals | MS-900 |
| ISO 27001:2022 ISMS Lead Auditor | Information security management |
| NIELIT (DOEACC) O Level | Computer certification |

## GitHub activity & statistics

<div align="center">

[![GitHub statistics](https://github-readme-stats.vercel.app/api?username=amritpal1435&show_icons=true&theme=github_dark&hide_border=true)](https://github.com/amritpal1435)

[![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=amritpal1435&layout=compact&theme=github_dark&hide_border=true)](https://github.com/amritpal1435?tab=repositories)

[View my GitHub contributions and repositories](https://github.com/amritpal1435)

</div>

*Statistics are generated from public GitHub activity by an external service; language data may be limited until portfolio repositories are published.*

## Professional journey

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

---

<div align="center">

**Automate with purpose. Engineer for reliability. Secure by design.**

[Connect with me on LinkedIn](https://www.linkedin.com/in/amritpal1435/)

</div>
