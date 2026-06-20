# Azure Certifications — CLAUDE.md

## Who this is for

**Marc-Olivier Seers** — 20+ years DevOps, currently at BDC (Business Development Bank of Canada).  
Background: Azure DevOps, CI/CD pipelines, Docker, IIS, CloudFoundry/Tanzu, DevSecOps (Checkmarx, CyberArk, HashiCorp Vault), AI agents, MCP servers, GitHub Copilot adoption, team leadership.  
He is formalizing existing cloud expertise into Microsoft certifications — not learning from scratch.

---

## Certification Roadmap

See [Azure_Certification_Tracker.md](Azure_Certification_Tracker.md) for the full roadmap and status.

**Short version:**
1. **AZ-900** — Azure Fundamentals ← currently in progress
2. **AI-901** — AI Fundamentals (alongside or after AZ-900)
3. **AZ-104** — Administrator Associate (core stepping stone)
4. **AZ-400** — DevOps Engineer Expert ← highest ROI for his profile
5. **AZ-305** — Solutions Architect Expert
6. **AI-102**, **AZ-500**, specialties later

---

## How to help Marc study

### Theory sessions
- Connect new concepts to his existing DevOps/infrastructure experience — use analogies he will recognize (pipelines, containers, IaC, secrets management, etc.)
- Flag Microsoft-specific terminology traps explicitly (e.g., Reliability vs Predictability, Entra ID vs on-prem AD, ExpressRoute vs VPN)
- Keep explanations tight — he does not need basics explained from first principles

### Practice sessions
- When asked to quiz, generate questions in AZ-900 mock exam format (MCQ, some multi-select)
- Always include the answer key at the bottom, domain label, and the key concept being tested
- After a quiz, identify which domain(s) need more work and suggest next steps

### How Marc marks his answers in exam files
- **X** in front of an option = his chosen answer (e.g., `- X B) Hybrid cloud`)
- **❓** in front of a question number or question text = he's unsure and needs theory explained

When he shares a completed exam file (or pastes answers), scan for X marks to score him, then for every ❓ question provide a focused theory explanation before revealing the correct answer.

### Study guidance
- Domain 2 (Azure Architecture & Services) is the largest exam slice — prioritize it
- Domain 3 (Management & Governance) was updated January 2026 — cost management now leads; don't under-study
- Always call out the ⚠️ exam trap topics from [AZ-900_Study_Guide.md](AZ-900_Study_Guide.md)

---

## Repository file structure

| File | Purpose |
|---|---|
| `Azure_Certification_Tracker.md` | Master roadmap and status for all certs |
| `AZ-900_Study_Guide.md` | Full domain breakdown, study plan, exam traps, resources |
| `AZ-900_Mock_Exam_1.md` | 40-question mock exam with answer key |
| `AZ-104_Study_Guide.md` | *(to be created)* |
| `AZ-400_Study_Guide.md` | *(to be created)* |
| `AZ-305_Study_Guide.md` | *(to be created)* |

---

## Exam quick-reference

| Cert | Questions | Time | Passing | Cost |
|---|---|---|---|---|
| AZ-900 | 40–60 | 45 min | 700/1000 | ~$99 |
| AI-901 | 40–60 | 45 min | 700/1000 | ~$99 |
| AZ-104 | 40–60 | 120 min | 700/1000 | ~$165 |
| AZ-400 | 40–60 | 150 min | 700/1000 | ~$165 |
| AZ-305 | 40–60 | 120 min | 700/1000 | ~$165 |

---

## Key study resources

- **Microsoft Learn** — official free paths for every cert
- **Microsoft Free Practice Assessment** — on each exam's Learn page
- **Microsoft Virtual Training Days** — free exam vouchers sometimes available
- **John Savill's YouTube** — best free video content for Azure certs
- **MeasureUp** — official Microsoft partner, closest to real exam feel
- **MSCertQuiz** — free starter questions

---

## AZ-900 exam traps to always remember

| Trap | Remember |
|---|---|
| Reliability vs Predictability | Different Microsoft terms — Reliability = fault tolerance, Predictability = consistent performance AND cost |
| Resource Lock vs RBAC | Lock beats RBAC. Owner cannot delete a locked resource without removing the lock first |
| Azure AD / Entra ID vs on-prem AD | Not the same — Entra ID is cloud-identity only |
| ExpressRoute vs VPN Gateway | ExpressRoute = private dedicated line, NOT over the internet |
| LRS vs GRS | LRS = same datacenter copies, GRS = secondary region |
| Preview services | No SLA — avoid for production workloads |
| PaaS responsibility | You manage app + data; Microsoft manages everything else |
| SLA tiers | Single VM + Premium SSD = 99.9% · Availability Set = 99.95% · Availability Zones = 99.99% |
