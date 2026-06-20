# AZ-900 Mock Exam — Practice Test 1

> **Instructions:** 40 questions · 45 minutes · Passing score: 700/1000
> Some questions ask you to **select two** or **select three** answers.
> Answers are in a separate section at the bottom of this file.

---

**1.** Which cloud model provides the highest level of customer control over the underlying infrastructure?

- X A) Public cloud
- B) Hybrid cloud
- C) Private cloud
- D) Multi-cloud

---

**2.** A company wants to move away from upfront capital expenditure and only pay for the compute it actually uses. This approach is an example of which model?

- A) Fixed cost model
- B) CapEx model
- C) Reserved capacity model
- X D) Consumption-based model

---

**3.** A Resource Lock has been applied to a resource group. A user with the **Owner** role on the subscription attempts to delete a resource inside that group. What happens?

- A) The deletion succeeds because Owner-level permissions override locks
- X B) The deletion fails; the lock overrides RBAC even for Owners
- C) Only a Global Administrator can override a lock
- D) Locks only apply to Contributor and Reader roles

---

**4.** Which of the following best describes the difference between **Reliability** and **Predictability** in Azure? *(exam trap)*

- A) They are interchangeable terms that both refer to uptime guarantees
- B) Reliability = fault tolerance and redundancy; Predictability = consistent performance AND cost
- X C) Reliability = cost consistency; Predictability = fault tolerance
- D) Reliability applies to SaaS; Predictability applies to IaaS

---

**5.** A developer needs to run small pieces of code in response to events (e.g., a message arriving in a queue) without managing any underlying servers. Which Azure service should they use?

- A) Azure App Service
- B) Azure Virtual Machines
- C) Azure Container Instances
- X D) Azure Functions

---

**6.** Which Azure storage type is most appropriate for storing unstructured binary data such as images, videos, and log files?

- A) Azure Table Storage
- B) Azure File Storage
- X C) Azure Blob Storage
- D) Azure Queue Storage

---

**7.** ❓What is the correct order of Azure storage redundancy options, from **least** redundant to **most** redundant?


- A) GRS → ZRS → LRS → GZRS
- B) LRS → ZRS → GRS → GZRS
- C) ZRS → LRS → GZRS → GRS
- D) LRS → GRS → ZRS → GZRS

---

**8.** A company runs workloads on Azure but keeps its sensitive financial data in its own on-premises datacenter. Which cloud deployment model does this represent?

- A) Public cloud
- B) Private cloud
- C) Multi-cloud
- X D) Hybrid cloud

---

**9.** Which Azure service provides a **private, dedicated connection** from an on-premises datacenter to Azure that does **not** travel over the public internet?

- A) Azure VPN Gateway
- B) Azure Firewall
- C) Azure CDN
- X D) Azure ExpressRoute

---

**10.** ❓A developer wants to estimate costs for a new Azure solution **before** deploying any resources. Which tool should they use?

- A) Azure Cost Management + Billing
- B) Azure Pricing Calculator
- C) TCO Calculator
- D) Azure Advisor

---

**11.** Which of the following is the primary purpose of **Microsoft Entra ID** (formerly Azure Active Directory)?

- A) It is a direct replacement for on-premises Active Directory Domain Services
- X B) It is a cloud-based identity and access management service
- C) It requires a VPN connection to function with Azure resources
- D) It only manages identities for Microsoft 365 users

---

**12.** Which Azure service allows you to store and manage **secrets, keys, and certificates** used by applications and ~~services~~?

- A) Microsoft Defender for Cloud
- B) Azure RBAC
- X C) Azure Key Vault
- D) Microsoft Sentinel

---

**13.** ❓What SLA does a **single Azure VM** using Premium SSD storage receive?

- A) 99.99%
- B) 99.95%
- C) 99.9%
- X D) No SLA is provided for single VMs

---

**14.** ❓What SLA do Azure VMs receive when deployed across multiple **Availability Zones**?

- A) 99.9%
- B) 99.95%
- X C) 99.99%
- D) 100%

---

**15.** ❓Which of the following correctly describes **Azure Availability Zones**?

- A) Separate Azure regions used for disaster recovery
- B) Logical groupings of subscriptions within a tenant
- X C) Physically separate datacenters within a single Azure region
- D) Virtual networks used to isolate workloads

---

**16.** A company needs to ensure that Azure resources can only be deployed to regions within Europe. Which Azure feature should they configure?

- A) Azure RBAC
- B) Resource Locks
- X C) Azure Policy
- D) Management Groups

---

**17.** ❓Which of the following correctly describes **Azure Spot VMs**?

- A) VMs with a 1- or 3-year commitment that provide up to 72% savings
- B) VMs using unused Azure capacity that can be evicted at any time
- C) VMs reserved for dev/test workloads only
- X D) VMs that automatically scale in and out based on demand

---

**18.** ❓Which service is Azure's **cloud-native SIEM and SOAR** solution for security information and event management?

- A) Microsoft Defender for Cloud
- B) Azure Key Vault
- X C) Microsoft Sentinel
- D) Azure Monitor

---

**19.** ❓A company has signed a 3-year commitment to use a specific VM configuration in Azure. This is an example of which pricing option?

- A) Spot VMs
- B) Pay-as-you-go
- C) Azure Hybrid Benefit
- X D) Reserved Instances

---

**20.** ❓Which tool would a company use to **compare the cost of running their existing on-premises infrastructure versus moving to Azure**?

- A) Azure Pricing Calculator
- B) Azure Cost Management + Billing
- X C) TCO Calculator
- D) Azure Advisor

---

**21.** ❓Which Azure service packages **policies, RBAC assignments, and ARM templates** together to enable consistent, repeatable environment deployments?

- A) Azure Policy
- B) Azure Resource Manager
- X C) Azure Blueprints
- D) Azure Arc

---

**22.** ❓A company wants to query Azure resource logs using **KQL (Kusto Query Language)**. Which service should they use?

- A) Azure Monitor Alerts
- B) Application Insights
- C) Azure Service Health
- X D) Log Analytics
 
---

**23.** Which of the following is true about **Azure Preview services**?

- A) They carry the same SLA as generally available (GA) services
- B) They are only available to enterprise agreement customers
- X C) They carry **no SLA guarantee**
- D) They automatically transition to GA within 90 days

---

**24.** Which Azure service is best for hosting a **managed Kubernetes cluster** without managing the control plane?

- A) Azure Container Instances
- B) Azure Kubernetes Service (AKS)
- C) Azure App Service
- D) Azure Virtual Machine Scale Sets

---

**25.** In which service model does the **cloud provider manage the most** responsibility?

- A) IaaS
- B) PaaS
- C) SaaS
- D) On-premises

---

**26.** Which of the following statements about the **shared responsibility model** is always true, regardless of service model?

- A) The customer is always responsible for the physical network
- B) The cloud provider is always responsible for the operating system
- X C) The customer is always responsible for their **data and identity**
- D) The cloud provider is always responsible for application updates

---

**27.** Which Azure service lets you run a **browser-based command-line interface** without installing anything locally?

- A) Azure CLI
- B) Azure PowerShell
- X C) Azure Cloud Shell
- D) Azure Resource Manager

---

**28.** What is **Azure Bicep**?

- A) A monitoring and alerting service for Azure infrastructure
- X B) A domain-specific language (DSL) that compiles to ARM templates
- C) A container scanning and vulnerability tool
- D) A NoSQL database service

---

**29.** Which of the following are **Microsoft Responsible AI principles**? *(Select TWO)*

- A) Scalability
- X B) Fairness
- C) Speed
- X D) Transparency

---

**30.** A company wants to extend Azure management capabilities — including Policy and mo nitoring — to servers running in their own datacenter and in other cloud providers. Which service enables this?

- A) Azure Blueprints
- B) Azure Policy
- C) Azure Arc
- D) Azure Resource Manager

---

**31.** Which component sits at the **top** of the Azure resource organization hierarchy?

- A) Resource Groups
- B) Subscriptions
- C) Azure Active Directory Tenant
- D) Management Groups

---

**32.** A web application is experiencing performance issues in certain geographic regions. Which service can cache static content closer to users globally to improve load times?

- A) Azure VPN Gateway
- B) Azure Traffic Manager
- C) Azure Content Delivery Network (CDN)
- D) Azure ExpressRoute

---

**33.** Which Azure service provides **security posture management** and tracks security recommendations across Azure workloads?

- A) Microsoft Sentinel
- B) Azure Key Vault
- C) Microsoft Defender for Cloud
- D) Azure Policy

---

**34.** Which storage tier should be used for data that must be **retained for compliance** but is almost never accessed and can tolerate several hours of retrieval latency?

- A) Hot
- B) Cool
- C) Archive
- D) Standard

---

**35.** Which of the following correctly describes **Azure Virtual Machine Scale Sets**?

- A) A managed Kubernetes service
- B) A group of VMs that automatically scales in and out based on demand
- C) VMs with guaranteed dedicated physical hardware
- D) Serverless containers that scale on events

---

**36.** A company is adding **department** and **cost center** tags to all Azure resources. What is the primary purpose of this tagging?

- A) Tags automatically enforce security policies on tagged resources
- B) Tags control which users can access resources
- C) Tags are used to organize and track costs per department or project
- D) Tags enable automatic scaling policies

---

**37.** Which Azure service provides **health status of Azure services** in your regions, including planned maintenance and service incidents?

- A) Azure Monitor
- B) Azure Alerts
- C) Log Analytics
- D) Azure Service Health

---

**38.** A company wants to host a **Windows desktop environment in the cloud** that remote workers can access from any device. Which service should they use?

- A) Azure App Service
- B) Azure Virtual Desktop
- C) Azure Container Instances
- D) Azure Kubernetes Service

---

**39.** Which of the following are benefits of cloud computing? *(Select TWO)*

- A) High upfront capital expenditure
- B) Geo-distribution
- C) Fixed resource allocation
- D) Elasticity

---

**40.** Which Azure service is used for **unified data governance and compliance management** across an organization's data assets?

- A) Compliance Manager
- B) Microsoft Sentinel
- C) Azure Policy
- D) Microsoft Purview

---

---

# Answer Key

> ⚠️ Do not scroll here until you've completed the exam.

| # | Answer | Domain | Key Concept |
|---|---|---|---|
| 1 | C | D1 | Private cloud = most customer control |
| 2 | D | D1 | Consumption-based = pay for what you use (OpEx) |
| 3 | B | D2 | **Lock overrides RBAC** — even Owner cannot delete without removing lock first |
| 4 | B | D1 | Reliability ≠ Predictability — distinct Microsoft terms |
| 5 | D | D2 | Azure Functions = serverless, event-driven |
| 6 | C | D2 | Blob Storage = unstructured/object data |
| 7 | B | D2 | LRS → ZRS → GRS → GZRS |
| 8 | D | D1 | On-prem + cloud = Hybrid |
| 9 | D | D2 | ExpressRoute = private, NOT over internet |
| 10 | B | D3 | Pricing Calculator = estimate before deploying |
| 11 | B | D2 | Entra ID = cloud identity, NOT same as on-prem AD |
| 12 | C | D2 | Key Vault = secrets, keys, certificates |
| 13 | C | D3 | Single VM + Premium SSD = **99.9%** |
| 14 | C | D3 | Availability Zones = **99.99%** |
| 15 | C | D2 | AZs = physically separate DCs within one region |
| 16 | C | D3 | Azure Policy = enforce rules (e.g., allowed regions) |
| 17 | B | D3 | Spot VMs = unused capacity, interruptible |
| 18 | C | D2 | Sentinel = SIEM/SOAR |
| 19 | D | D3 | 1 or 3-year = Reserved Instances |
| 20 | C | D3 | TCO Calculator = on-prem vs Azure comparison |
| 21 | C | D3 | Blueprints = bundled policies + RBAC + ARM templates |
| 22 | D | D3 | Log Analytics = KQL query interface |
| 23 | C | D3 | Preview = **no SLA** |
| 24 | B | D2 | AKS = managed Kubernetes |
| 25 | C | D1 | SaaS = provider manages the most |
| 26 | C | D1 | Customer always owns data + identity |
| 27 | C | D3 | Cloud Shell = browser-based CLI |
| 28 | B | D3 | Bicep = DSL that compiles to ARM |
| 29 | B, D | D2 | Fairness + Transparency (Responsible AI) |
| 30 | C | D3 | Azure Arc = extend Azure to on-prem/multi-cloud |
| 31 | D | D2 | Management Groups → Subscriptions → Resource Groups → Resources |
| 32 | C | D2 | CDN = cache content close to users |
| 33 | C | D2 | Defender for Cloud = security posture management |
| 34 | C | D2 | Archive = rarely accessed, compliance retention |
| 35 | B | D2 | Scale Sets = auto-scaling VM groups |
| 36 | C | D3 | Tags = cost tracking and organization |
| 37 | D | D3 | Service Health = Azure status in your regions |
| 38 | B | D2 | Azure Virtual Desktop = cloud Windows desktop |
| 39 | B, D | D1 | Geo-distribution + Elasticity |
| 40 | D | D3 | Microsoft Purview = data governance |

---

## Scoring

| Score | Result |
|---|---|
| 35–40 correct | Excellent — exam-ready |
| 28–34 correct | Good — review missed domains |
| 20–27 correct | Fair — focused study needed |
| Below 20 | Back to the guide for a full pass |

**Your score: ___ / 40**

Domains missed most:
- [ ] D1 — Cloud Concepts (Q1, 2, 4, 8, 25, 26, 39)
- [ ] D2 — Architecture & Services (Q3, 5–7, 9, 11, 12, 15, 18, 24, 29, 31–35, 38)
- [ ] D3 — Management & Governance (Q10, 13, 14, 16, 17, 19–23, 27, 28, 30, 36, 37, 40)
