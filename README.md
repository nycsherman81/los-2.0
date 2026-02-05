# LOS 2.0 - Enterprise Loan Origination System

An enterprise-grade Loan Origination System for residential mortgages (Conventional + Non-QM), designed for SOC 2 compliance, multi-tenant SaaS architecture, and seamless third-party integrations.

## Quick Links

- [Master Plan](MASTER-PLAN.md) - Project vision and architecture
- [Current Phase](CURRENT-PHASE.md) - Progress tracking
- [Session Summaries](context/) - Session-by-session progress

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 14+, React 18, Tailwind, shadcn/ui |
| Backend API | Go (Golang) - Chi/Fiber, sqlc |
| AI/ML Services | Python, FastAPI, LangChain |
| Primary DB | PostgreSQL 16 (AWS RDS Multi-Region) |
| Vector DB | pgvector + Pinecone |
| Cache | Redis Cluster |
| Search | Elasticsearch/OpenSearch |
| Auth | Auth0 Enterprise (SAML, OIDC, MFA, SSO) |
| Cloud | AWS (EKS, Multi-AZ, Multi-Region) |
| CI/CD | GitHub Actions + ArgoCD |

## Supported Products

### Conventional
- Fannie Mae Conforming
- Freddie Mac Conforming
- Jumbo

### Non-QM
- Bank Statement (12/24 month)
- DSCR (Debt Service Coverage Ratio)
- Asset Depletion
- Asset Qualifier
- Foreign National
- ITIN

### Geographic Coverage
- All 50 US States + DC

## System Modules

| # | Module | Description |
|---|--------|-------------|
| 01 | IAM | Identity, access, roles, multi-tenant users |
| 02 | POS | Point of Sale, 1003 capture, borrower portal |
| 03 | Pricing Engine | Products, rates, locks, eligibility |
| 04 | Credit/Verification | Credit pulls, VOE, VOI, VOA, AUS |
| 05 | Underwriting | Conditions, AI-assist, decisioning |
| 06 | Document Management | DMS, AI classification, versioning |
| 07 | Compliance Engine | TRID, RESPA, QM/ATR, HMDA |
| 08 | Disclosure Generation | LE, CD, state disclosures |
| 09 | Communication Hub | Notifications, messaging, webhooks |
| 10 | Closing/Funding | Settlement, wire, investor delivery |
| 11 | Reporting/Analytics | Dashboards, compliance reports |
| 12 | Integration Framework | API gateway, AI connector builder |
| 13 | Multi-Tenant Core | Tenant provisioning, isolation |
| 14 | AI/ML Platform | Document AI, RAG, fraud detection |
| 15 | Security/Audit | SOC 2, encryption, audit logs |

## Project Phases

| Phase | Description | Status |
|-------|-------------|--------|
| 1 | Specification Deep-Dive | ✅ Complete |
| 2 | Data Model Consolidation | 🔜 Next |
| 3 | API Layer & Integration Framework | ⏳ Pending |
| 4 | Implementation Scaffolding | ⏳ Pending |
| 5 | Validation & Launch Readiness | ⏳ Pending |

## Repository Structure

```
los-2.0/
├── MASTER-PLAN.md              # Project vision
├── CURRENT-PHASE.md            # Phase tracking
├── README.md                   # This file
├── context/                    # Session handoff files
├── specifications/
│   ├── core-entities.md        # Shared data models
│   ├── enums-lookups.md        # Enumeration types
│   ├── naming-conventions.md   # Naming standards
│   └── phase-1-modules/        # Module specifications
│       ├── 01-iam/
│       ├── 02-pos/
│       └── ... (15 modules)
├── migrations/                 # SQL migrations (Phase 2)
├── seeds/                      # Seed data (Phase 2)
├── src/                        # Implementation (Phase 4)
│   ├── api/                    # Go API service
│   ├── ai-services/            # Python AI/ML services
│   └── web/                    # Next.js frontend
├── infrastructure/             # Terraform, K8s (Phase 4)
└── docs/                       # Architecture docs
```

## Compliance

- TRID (TILA-RESPA Integrated Disclosure)
- RESPA Section 8, 9
- ECOA / Fair Lending
- HMDA (Home Mortgage Disclosure Act)
- QM/ATR (Qualified Mortgage / Ability to Repay)
- State High-Cost (all 50 states)
- SOC 2 Type II
- GLBA (Gramm-Leach-Bliley Act)
- CCPA/CPRA

## Getting Started

See [context/next-session-prompt.md](context/next-session-prompt.md) for continuation instructions.

## License

Proprietary - All Rights Reserved
