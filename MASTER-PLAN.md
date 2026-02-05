# LOS 2.0 - Enterprise Loan Origination System Master Plan

**GitHub Repository**: `https://github.com/nycsherman81/los-2.0`
**Local Path**: `/Users/asherman/LOS 2.0`
**Created**: 2025-02-05
**Phase**: 1 - Specification Deep-Dive

---

## Vision

Build the most comprehensive, AI-native, enterprise-grade Loan Origination System for residential mortgages (Conventional + Non-QM) from Application to Closing - designed for SOC 2 compliance, multi-tenant SaaS architecture, and seamless third-party integrations.

**Scale Target**: Wells Fargo level (100k+ concurrent users, multi-region, enterprise compliance)

---

## Quick Reference

### Tech Stack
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

### Loan Products Supported
- **Conventional**: Fannie Mae, Freddie Mac (Conforming)
- **Non-QM**: Bank Statement (12/24 mo), DSCR, Asset Depletion, Full Doc Alt
- **Geographic**: All 50 US States

---

## System Modules (15 Total)

| # | Module | Status | Description |
|---|--------|--------|-------------|
| 01 | IAM | Pending | Identity, access, roles, multi-tenant users |
| 02 | POS | Pending | Point of Sale, 1003 capture, borrower portal |
| 03 | Pricing Engine | Pending | Products, rates, locks, eligibility |
| 04 | Credit/Verification | Pending | Credit pulls, VOE, VOI, VOA, AUS |
| 05 | Underwriting | Pending | Conditions, AI-assist, decisioning |
| 06 | Document Management | Pending | DMS, AI classification, versioning |
| 07 | Compliance Engine | Pending | TRID, RESPA, QM/ATR, HMDA |
| 08 | Disclosure Generation | Pending | LE, CD, state disclosures |
| 09 | Communication Hub | Pending | Notifications, messaging, webhooks |
| 10 | Closing/Funding | Pending | Settlement, wire, investor delivery |
| 11 | Reporting/Analytics | Pending | Dashboards, compliance reports |
| 12 | Integration Framework | Pending | API gateway, connectors, AI builder |
| 13 | Multi-Tenant Core | Pending | Tenant provisioning, isolation |
| 14 | AI/ML Platform | Pending | Document AI, RAG, fraud detection |
| 15 | Security/Audit | Pending | SOC 2, encryption, audit logs |

---

## Phased Execution

| Phase | Session | Goal | Status |
|-------|---------|------|--------|
| 1 | 1 | Generate all module specifications | In Progress |
| 2 | 2 | Consolidate data models, generate migrations | Pending |
| 3 | 3 | API layer, integration framework | Pending |
| 4 | 4 | Implementation scaffolding | Pending |
| 5 | 5 | Validation & launch readiness | Pending |

---

## Context Persistence (For New Sessions)

### To Resume Work:
1. Read `MASTER-PLAN.md` (this file) for vision
2. Read `CURRENT-PHASE.md` for current state
3. Read latest `context/session-XXX-summary.md` for recent work
4. Read `context/next-session-prompt.md` for ready-to-go prompt

### At Session End:
1. Update `CURRENT-PHASE.md` with progress
2. Create `context/session-XXX-summary.md`
3. Update `context/next-session-prompt.md`
4. Commit and push all changes

---

## Build vs Buy

### Must Integrate (External)
- Credit Bureaus (CoreLogic Credco)
- AUS (DU, LPA)
- eSignature (DocuSign)
- Tax Transcripts (IRS 4506-C vendors)
- Title/Settlement (Qualia)
- NMLS API

### Build In-House
- Pricing Engine
- Document Generation
- Document AI/OCR
- Underwriting Engine
- Compliance Engine
- POS/Application
- Integration Framework
- Reporting/Analytics

---

## Key Decisions Log

| Date | Decision | Choice | Rationale |
|------|----------|--------|-----------|
| 2025-02-05 | Frontend | Next.js | Best ecosystem, SSR/SSG |
| 2025-02-05 | Backend | Go | Max performance, enterprise concurrency |
| 2025-02-05 | AI Services | Python/FastAPI | Best ML ecosystem |
| 2025-02-05 | Database | PostgreSQL | Enterprise proven, pgvector |
| 2025-02-05 | Cloud | AWS Multi-Region | Scale, compliance |
| 2025-02-05 | Auth | Auth0 Enterprise | SOC 2 ready, SSO |
| 2025-02-05 | Non-QM | All types | Full suite Phase 1 |

---

## Repository Structure

```
los-2.0/
├── MASTER-PLAN.md                     # This file
├── CURRENT-PHASE.md                   # Current state tracking
├── context/                           # Session handoff files
├── specifications/
│   ├── phase-1-modules/               # Individual module specs
│   │   ├── 01-iam/
│   │   ├── 02-pos/
│   │   └── ... (15 modules)
│   ├── phase-2-unified/               # Consolidated specs
│   └── phase-3-implementation/        # Implementation specs
├── migrations/                        # SQL migrations
├── seeds/                             # Seed data
├── src/                               # Implementation (Phase 3+)
├── infrastructure/                    # Terraform, K8s
└── docs/                              # Architecture, compliance
```

---

## Success Criteria

**Phase 1 Complete When:**
- [ ] All 15 module specification folders populated
- [ ] Data models with ALL fields, types, constraints
- [ ] API contracts OpenAPI-compatible
- [ ] Business rules with compliance mapping
- [ ] Integration points defined
- [ ] Security requirements per module
- [ ] Ready for Phase 2 consolidation

**Launch Target**: 1 week across all phases
