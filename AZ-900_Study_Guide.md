# AZ-900 — Microsoft Azure Fundamentals
## Study Guide & Progress Tracker

> **Target exam:** AZ-900 · **Passing score:** 700 / 1000 · **Time limit:** 45 min · **Questions:** 40–60
> **Cost:** ~$99 USD · **Validity:** Does not expire (lifetime fundamentals cert)
> **Pro tip:** Register for a Microsoft Virtual Training Day — you can earn a free exam voucher.

---

## Your Starting Advantage

You have 20+ years in DevOps with Azure DevOps, CI/CD pipelines, Docker, IIS, and cloud infrastructure experience at BDC. You already know most of the *practice* — AZ-900 is about learning Microsoft's specific terminology and governance model. Expect 1–2 weeks of focused study, not 2 months.

---

## Exam Domains & Weights

| Domain | Weight | Est. Questions |
|---|---|---|
| 1. Describe Cloud Concepts | 25–30% | ~10–15 |
| 2. Describe Azure Architecture & Services | 35–40% | ~15–20 |
| 3. Describe Azure Management & Governance | 30–35% | ~13–18 |

> **Study priority:** Focus hardest on Domain 2 (largest slice) + Domain 3 (most updated in Jan 2026 with new cost management & compliance content).

---

## Domain 1 — Describe Cloud Concepts (25–30%)

### 1.1 Cloud Computing Basics
- [ ] Define cloud computing: on-demand, pay-as-you-go, elastic, measured
- [ ] Benefits of cloud: high availability, scalability, elasticity, agility, geo-distribution
- [ ] **Reliability vs Predictability** ← exam trap (these are distinct Microsoft terms)
  - *Reliability* = fault tolerance / redundancy
  - *Predictability* = consistent performance AND cost
- [ ] Shared responsibility model
  - Always customer: **data + identity**
  - Always Microsoft: **physical hosts, network, datacenter**
  - Varies by model: OS, apps, runtime

### 1.2 Cloud Models
- [ ] **Public cloud** — shared infrastructure, lowest cost, Azure/AWS/GCP
- [ ] **Private cloud** — single-tenant, highest control, highest cost
- [ ] **Hybrid cloud** — combines both (e.g., Azure Arc)
- [ ] **Multi-cloud** — multiple public providers simultaneously

### 1.3 Consumption Model
- [ ] CapEx vs OpEx distinction
- [ ] Benefits of consumption-based model

### 1.4 Service Types
- [ ] **IaaS** — you manage OS, runtime, apps (e.g., Azure VMs)
- [ ] **PaaS** — you manage apps and data (e.g., Azure App Service)
- [ ] **SaaS** — you manage nothing, just use it (e.g., Microsoft 365)

---

## Domain 2 — Describe Azure Architecture & Services (35–40%)

### 2.1 Core Architecture
- [ ] Azure regions and region pairs
- [ ] Availability Zones (physically separate datacenters in a region)
- [ ] Resource Groups, Subscriptions, Management Groups hierarchy
- [ ] Azure Resource Manager (ARM) — the control plane for all Azure

### 2.2 Compute Services
- [ ] **Azure Virtual Machines** — IaaS VMs
- [ ] **Azure Virtual Machine Scale Sets** — auto-scaling VM groups
- [ ] **Azure App Service** — managed PaaS web hosting
- [ ] **Azure Container Instances (ACI)** — serverless containers
- [ ] **Azure Kubernetes Service (AKS)** — managed Kubernetes
- [ ] **Azure Functions** — serverless event-driven code
- [ ] **Azure Virtual Desktop** — cloud-based Windows desktop

### 2.3 Networking Services
- [ ] **Azure Virtual Network (VNet)** — private network in Azure
- [ ] **VPN Gateway** — encrypted tunnel between on-prem and Azure
- [ ] **ExpressRoute** — private dedicated connection (NOT over internet)
- [ ] **Azure DNS** — domain name hosting
- [ ] **Azure Content Delivery Network (CDN)**
- [ ] **Azure DDoS Protection** — Basic (free) vs Standard (paid)
- [ ] **Azure Firewall** — managed network security

### 2.4 Storage Services
- [ ] **Azure Blob Storage** — unstructured data (objects)
- [ ] **Azure File Storage** — managed file shares (SMB/NFS)
- [ ] **Azure Queue Storage** — message queuing
- [ ] **Azure Table Storage** — NoSQL key-value
- [ ] **Azure Disk Storage** — managed disks for VMs
- [ ] Storage tiers: **Hot / Cool / Archive**
- [ ] **Storage redundancy:** LRS → ZRS → GRS → GZRS

### 2.5 Identity, Access & Security
- [ ] **Microsoft Entra ID** (formerly Azure Active Directory)
  - Authentication vs Authorization
  - Azure AD vs on-prem AD (key distinction)
- [ ] **Multi-Factor Authentication (MFA)**
- [ ] **Conditional Access** — policy-based access control
- [ ] **Azure RBAC** — Role-Based Access Control
  - Owner > Contributor > Reader (know these three)
- [ ] **Zero Trust model** — verify explicitly, least privilege, assume breach
- [ ] **Microsoft Defender for Cloud** — security posture management
- [ ] **Microsoft Sentinel** — cloud-native SIEM/SOAR
- [ ] **Azure Key Vault** — secrets, keys, certificates management
- [ ] ⚠️ **Resource Locks** override RBAC — even an Owner cannot delete a locked resource without removing the lock first

### 2.6 AI & Machine Learning Services (added Jan 2026)
- [ ] **Azure Machine Learning** — build, train, deploy ML models
- [ ] **Azure AI Services** (formerly Cognitive Services)
  - Vision, Speech, Language, Decision APIs
- [ ] **Azure OpenAI Service** — GPT models via API
- [ ] **Microsoft Copilot** — AI assistant integration across M365
- [ ] **Responsible AI principles** — fairness, reliability, privacy, inclusiveness, transparency, accountability

---

## Domain 3 — Describe Azure Management & Governance (30–35%)

> ⚠️ Most updated domain in the January 2026 refresh. Cost management now leads. Don't under-study this section.

### 3.1 Cost Management
- [ ] **Azure Pricing Calculator** — estimate costs before deployment
- [ ] **Total Cost of Ownership (TCO) Calculator** — compare on-prem vs Azure
- [ ] **Azure Cost Management + Billing** — monitor and analyze spend
- [ ] Factors affecting cost: resource type, consumption, region, bandwidth
- [ ] **Reserved Instances** — 1 or 3 year commitment = up to 72% savings
- [ ] **Spot VMs** — unused capacity, cheap but interruptible
- [ ] Tags — used to organize and track costs per department/project

### 3.2 Governance & Compliance
- [ ] **Azure Policy** — enforce organizational rules (e.g., only deploy to certain regions)
- [ ] **Azure Blueprints** — package of policies + RBAC + ARM templates
- [ ] **Microsoft Purview** — unified data governance and compliance
- [ ] **Compliance Manager** — assess and improve compliance posture
- [ ] Trust Center, Service Trust Portal

### 3.3 Managing & Deploying Azure Resources
- [ ] **Azure Portal** — web-based GUI
- [ ] **Azure CLI** — command-line interface
- [ ] **Azure PowerShell** — PowerShell module for Azure
- [ ] **Azure Cloud Shell** — browser-based CLI (no local install)
- [ ] **ARM Templates** — JSON-based infrastructure as code
- [ ] **Azure Bicep** — cleaner DSL for ARM (replaces raw JSON)
- [ ] **Azure Arc** — manage on-prem and multi-cloud resources from Azure

### 3.4 Monitoring & Observability
- [ ] **Azure Monitor** — unified monitoring platform
- [ ] **Azure Alerts** — notify on metric thresholds
- [ ] **Log Analytics** — query logs with KQL
- [ ] **Application Insights** — APM for web applications
- [ ] **Azure Service Health** — status of Azure services in your regions

### 3.5 SLAs & Service Lifecycle
- [ ] How Azure SLAs work (composite SLA = product of individual SLAs)
- [ ] Single VM with Premium SSD = 99.9% SLA
- [ ] VM with Availability Set = 99.95% SLA
- [ ] VM across Availability Zones = 99.99% SLA
- [ ] **Preview services** — no SLA guarantee

---

## Common Exam Traps ⚠️

| Trap | Remember |
|---|---|
| Reliability vs Predictability | Different Microsoft terms — don't confuse them |
| Resource Lock vs RBAC | Lock beats RBAC. Owner can't delete a locked resource |
| Azure AD vs on-prem AD | Not the same thing — Azure AD is cloud-identity |
| ExpressRoute vs VPN Gateway | ExpressRoute = private line, NOT internet |
| LRS vs GRS | LRS = same datacenter, GRS = secondary region |
| Preview services | No SLA. Production workloads should avoid them |
| PaaS responsibility | You manage app + data; Microsoft manages everything else |

---

## Study Plan (2-Week Sprint)

Given your background, you can move fast. This is a condensed plan.

### Week 1 — Learn the vocabulary
| Day | Focus |
|---|---|
| 1 | Domain 1: Cloud Concepts — shared responsibility, service models |
| 2 | Domain 2 part 1: Core architecture (regions, AZs, resource hierarchy) |
| 3 | Domain 2 part 2: Compute & Networking |
| 4 | Domain 2 part 3: Storage & Identity/Security |
| 5 | Domain 2 part 4: AI Services + Responsible AI (new in 2026) |
| 6–7 | Domain 3: Management, Governance, Cost tools |

### Week 2 — Practice & Reinforce
| Day | Focus |
|---|---|
| 8 | Official Microsoft Learn practice assessment (free) |
| 9 | Identify weak domains, re-study those |
| 10 | Full mock exam (MeasureUp, Whizlabs, or MSCertQuiz) |
| 11 | Review all ⚠️ exam traps and edge cases |
| 12 | Second full mock exam |
| 13 | Light review + rest |
| 14 | 🎯 Exam day |

---

## Free Study Resources

| Resource | Type | Link |
|---|---|---|
| Microsoft Learn — AZ-900 Path | Official modules | https://learn.microsoft.com/en-us/training/paths/az-900-describe-cloud-concepts/ |
| Microsoft Free Practice Assessment | Official practice | https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/practice/assessment |
| Microsoft Virtual Training Day | Free + possible voucher | https://events.microsoft.com |
| John Savill's AZ-900 Study Cram (YouTube) | Video (highly rated) | Search "John Savill AZ-900" |
| MSCertQuiz | Practice questions | https://mscertquiz.com |

---

## Progress Tracker

- [ ] Domain 1 — Cloud Concepts complete
- [ ] Domain 2 — Azure Architecture & Services complete
- [ ] Domain 3 — Management & Governance complete
- [ ] First practice exam attempted — Score: ___/1000
- [ ] Second practice exam — Score: ___/1000
- [ ] Exam registered — Date: ___________
- [ ] ✅ AZ-900 PASSED — Date: ___________

---

## Next Step After AZ-900

→ **AZ-104** — Azure Administrator Associate
*(This is your required prerequisite for AZ-400 DevOps Engineer Expert)*
