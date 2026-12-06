# Architecture design notebook

[← Back to profile](../README.md)

This notebook contains independent, illustrative high-level designs (HLDs) for Azure cloud infrastructure and automation. It does not represent employer production architecture or certify that the designs have been deployed.

## Integrated enterprise Azure HLD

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

## 1. Azure landing zone & network architecture

An illustrative hub-and-spoke design separates shared connectivity from application workloads. Network segmentation, routing and governance help establish consistent security boundaries across environments.

```mermaid
flowchart TD
    MG["Management Groups"] --> CS["Connectivity Subscription"]
    MG --> AS["Application Subscriptions"]
    CS --> HUB["Hub VNet"]
    HUB --> FW["Azure Firewall"]
    HUB --> BAS["Azure Bastion"]
    AS --> DEV["Dev Spoke VNet"]
    AS --> PROD["Prod Spoke VNet"]
    HUB <-->|Peering| DEV
    HUB <-->|Peering| PROD
    DEV --> DS["Dev Subnets + NSGs"]
    PROD --> PS["Prod Subnets + NSGs"]
    PS --> VM["Application VMs"]
    MG -.-> GOV["Azure Policy + RBAC"]
    VM -.-> MON["Azure Monitor"]
    classDef cloud fill:#173B3F,stroke:#5ED5C8,color:#FFFFFF
    classDef security fill:#503A25,stroke:#E8B36A,color:#FFFFFF
    class MG,CS,AS,HUB,DEV,PROD,DS,PS,VM cloud
    class FW,BAS,GOV,MON security
```

| Component | Design purpose |
| :--- | :--- |
| Management groups and subscriptions | Governance, environment separation and access boundaries |
| Hub VNet | Shared firewall, Bastion and connectivity services |
| Spoke VNets | Isolated application workloads with subnet-level NSGs |
| Azure Firewall and route tables | Centralized traffic inspection when routes are configured accordingly |
| Azure Monitor | Diagnostic collection, alerts and operational visibility |

---

## 2. Terraform infrastructure & CI/CD automation

A reference delivery workflow combines Git pull requests, Terraform validation, environment-specific state, reviewed plans and production approval gates.

```mermaid
flowchart LR
    G["Git Repo"] --> V["PR + Validate"]
    V --> DP["Dev Plan"]
    DP --> DA["Dev Apply"]
    DA --> QA["QA Plan + Apply"]
    QA --> T["Tests"]
    T --> PP["Prod Plan"]
    PP --> AP["Approval"]
    AP --> PA["Prod Apply"]
    S[("Azure Storage - isolated state")] -.-> DP
    S -.-> QA
    S -.-> PP
    classDef pipeline fill:#173B3F,stroke:#5ED5C8,color:#FFFFFF
    classDef gate fill:#503A25,stroke:#E8B36A,color:#FFFFFF
    class G,V,DP,DA,QA,T,PP,PA pipeline
    class AP,S gate
```

| Stage | Controls |
| :--- | :--- |
| Pull request | Formatting, validation, code review |
| Dev / QA | Environment-specific plans, applies and testing |
| Production | Review and approval of the production plan before apply |
| State and credentials | Separate state, restricted storage access, scoped deployment identity |

---

## 3. Identity, cloud security & endpoint compliance

Identity-based access combines Microsoft Entra ID, Conditional Access, MFA, Azure RBAC and Intune compliance signals. Workload identities can use Key Vault without embedding secrets in code.

```mermaid
flowchart TD
    U["Users / Admins"] --> E["Microsoft Entra ID"]
    E --> CA["Conditional Access + MFA"]
    I["Intune Device Compliance"] -.-> CA
    CA --> RB["Least-Privilege RBAC"]
    RB --> AZ["Azure Resources"]
    W["Workload Managed Identity"] --> KV["Azure Key Vault"]
    classDef cloud fill:#173B3F,stroke:#5ED5C8,color:#FFFFFF
    classDef security fill:#503A25,stroke:#E8B36A,color:#FFFFFF
    class U,E,AZ,W cloud
    class CA,I,RB,KV security
```

- Identity governance: hybrid AD, MFA, SSPR and Conditional Access.
- Endpoint security: Intune compliance, configuration and patch management.
- Cloud security: least-privilege RBAC and centralized secrets management.

---

## 4. Monitoring, backup & operational resilience

```mermaid
flowchart LR
    AZ["Azure Workloads"] --> M["Azure Monitor"]
    M --> LA["Log Analytics"]
    M --> A["Alerts"]
    A --> O["Incident Response"]
    AZ --> B["Azure Backup"]
    AZ --> DR["Azure Site Recovery"]
    B --> R["Restore Testing"]
    DR --> F["Failover Testing"]
    classDef cloud fill:#173B3F,stroke:#5ED5C8,color:#FFFFFF
    classDef security fill:#503A25,stroke:#E8B36A,color:#FFFFFF
    class AZ,M,LA,A,O cloud
    class B,DR,R,F security
```

| Operational focus | Approach |
| :--- | :--- |
| Observability | Azure Monitor, Log Analytics and Application Insights |
| Recovery | Backup policies, restore validation and site recovery for supported workloads |
| Automation | PowerShell and Azure CLI for inventory, provisioning and reporting |
| Governance | ITIL incident/change management and ISO 27001:2022 ISMS |

*All architecture diagrams are illustrative reference designs, not employer production architecture.*

## Learning and design references

- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [HashiCorp validated patterns — Azure landing zone](https://developer.hashicorp.com/validated-patterns/terraform/build-azure-lz-with-terraform)
- [Cloudsucess — YouTube channel](https://www.youtube.com/@Cloudsucess) (suggested learning resource; individual tutorial HLDs have not been verified or reproduced).
