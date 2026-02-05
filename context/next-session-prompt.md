# Next Session Prompt - Phase 2: Data Model Consolidation

Copy and paste this prompt to start the next session:

---

## PROMPT START

I'm continuing work on the LOS 2.0 (Loan Origination System) project.

**GitHub Repo**: https://github.com/nycsherman81/los-2.0
**Local Path**: `/Users/asherman/LOS 2.0`

**Context Files to Read First**:
1. `/Users/asherman/LOS 2.0/MASTER-PLAN.md` - Project vision
2. `/Users/asherman/LOS 2.0/CURRENT-PHASE.md` - Current status
3. `/Users/asherman/LOS 2.0/context/session-001-summary.md` - Last session

**What's Done**:
- Phase 1 COMPLETE: All 15 module specifications (78 files, 3.6MB)
- Foundation docs: core-entities.md, enums-lookups.md, naming-conventions.md
- Tech stack decided: Go + Python, PostgreSQL, AWS, Auth0

**What's Next - Phase 2: Data Model Consolidation**:

Your task is to consolidate all module data models into a unified database schema:

1. **Read all data-model.md files** from:
   - `/Users/asherman/LOS 2.0/specifications/phase-1-modules/*/data-model.md`

2. **Create unified schema** at:
   - `/Users/asherman/LOS 2.0/specifications/phase-2-unified/unified-data-model.sql`

3. **Document cross-module relationships**:
   - `/Users/asherman/LOS 2.0/specifications/phase-2-unified/cross-module-relationships.md`

4. **Generate migration files** at:
   - `/Users/asherman/LOS 2.0/migrations/001_create_extensions.sql`
   - `/Users/asherman/LOS 2.0/migrations/002_create_enums.sql`
   - `/Users/asherman/LOS 2.0/migrations/003_create_tenants.sql`
   - ... (continue for all entities in dependency order)

5. **Create seed data**:
   - `/Users/asherman/LOS 2.0/seeds/001_reference_data.sql`
   - `/Users/asherman/LOS 2.0/seeds/002_development_tenant.sql`

**Key Considerations**:
- Resolve any conflicting table/column names
- Ensure foreign keys reference correct tables
- Order migrations by dependency
- Include Row-Level Security policies
- Include all indexes from individual specs
- Verify enum types are created before use

**Success Criteria**:
- All tables from all 15 modules in unified schema
- Migrations can be run in order without errors
- Seed data creates a working development environment
- Master ERD shows all relationships

Use sub-agents to parallelize the work where possible.

## PROMPT END

---

## Quick Reference

### Module Folders
```
specifications/phase-1-modules/
├── 01-iam/
├── 02-pos/
├── 03-pricing-engine/
├── 04-credit-verification/
├── 05-underwriting/
├── 06-document-management/
├── 07-compliance-engine/
├── 08-disclosure-generation/
├── 09-communication-hub/
├── 10-closing-funding/
├── 11-reporting-analytics/
├── 12-integration-framework/
├── 13-multi-tenant-core/
├── 14-ai-ml-platform/
└── 15-security-audit/
```

### Key Foundation Files
- `specifications/core-entities.md` - Tenant, User, Loan, Borrower, Property
- `specifications/enums-lookups.md` - All enum types
- `specifications/naming-conventions.md` - Naming standards

### Estimated Tables by Module
| Module | Approx Tables |
|--------|---------------|
| 01-IAM | 12 |
| 02-POS | 15 |
| 03-Pricing | 15 |
| 04-Credit | 18 |
| 05-Underwriting | 19 |
| 06-Document Mgmt | 20 |
| 07-Compliance | 14 |
| 08-Disclosure | 15 |
| 09-Communication | 20 |
| 10-Closing | 18 |
| 11-Reporting | 15 |
| 12-Integration | 17 |
| 13-Multi-Tenant | 12 |
| 14-AI/ML | 25 |
| 15-Security | 13 |
| **Total** | **~250 tables** |
