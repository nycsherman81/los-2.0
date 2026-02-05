# Naming Conventions & Standards

This document establishes naming conventions for database objects, API endpoints, code, and files across the LOS 2.0 system.

---

## Database Naming Conventions

### Tables

| Rule | Convention | Example |
|------|------------|---------|
| Case | snake_case | `loan_applications` |
| Pluralization | Plural nouns | `users`, `loans`, `borrowers` |
| Join tables | Both table names, alphabetical | `loan_borrowers`, `user_roles` |
| Prefixes | None (use schemas) | `loans` not `tbl_loans` |

```sql
-- Good
CREATE TABLE loans (...);
CREATE TABLE loan_documents (...);
CREATE TABLE user_role_assignments (...);

-- Bad
CREATE TABLE tblLoans (...);
CREATE TABLE Loan (...);
CREATE TABLE loan_docs (...);
```

### Columns

| Rule | Convention | Example |
|------|------------|---------|
| Case | snake_case | `first_name`, `loan_amount` |
| Primary key | `id` | `id UUID PRIMARY KEY` |
| Foreign key | `{table_singular}_id` | `loan_id`, `user_id` |
| Boolean | `is_` or `has_` prefix | `is_active`, `has_mfa` |
| Timestamps | `_at` suffix | `created_at`, `updated_at` |
| Dates | `_date` suffix | `closing_date`, `application_date` |
| Counts | `_count` suffix | `dependents_count` |
| Amounts | Descriptive | `loan_amount`, `purchase_price` |

```sql
-- Good
id UUID PRIMARY KEY,
tenant_id UUID REFERENCES tenants(id),
is_verified BOOLEAN,
created_at TIMESTAMPTZ,
closing_date DATE,
loan_amount DECIMAL(15,2)

-- Bad
ID UUID,
TenantId UUID,
verified BOOLEAN,  -- Ambiguous
createdDate TIMESTAMPTZ,
amount DECIMAL  -- Ambiguous
```

### Indexes

| Rule | Convention |
|------|------------|
| Format | `idx_{table}_{column(s)}` |
| Unique | `unq_{table}_{column(s)}` |
| Partial | `idx_{table}_{column}_partial` |

```sql
CREATE INDEX idx_loans_tenant_id ON loans(tenant_id);
CREATE INDEX idx_loans_status_milestone ON loans(status, milestone);
CREATE UNIQUE INDEX unq_users_tenant_email ON users(tenant_id, email);
CREATE INDEX idx_loans_active ON loans(status) WHERE status = 'active';
```

### Constraints

| Rule | Convention |
|------|------------|
| Primary key | `{table}_pkey` |
| Foreign key | `fk_{table}_{ref_table}` |
| Unique | `{table}_{column}_unique` |
| Check | `{table}_{column}_check` |

```sql
CONSTRAINT loans_pkey PRIMARY KEY (id),
CONSTRAINT fk_loans_tenant FOREIGN KEY (tenant_id) REFERENCES tenants(id),
CONSTRAINT loans_loan_number_unique UNIQUE (tenant_id, loan_number),
CONSTRAINT loans_amount_check CHECK (loan_amount > 0)
```

### ENUMs

| Rule | Convention | Example |
|------|------------|---------|
| Type name | snake_case singular | `loan_status`, `property_type` |
| Values | snake_case | `'pending'`, `'in_progress'` |

```sql
CREATE TYPE loan_status AS ENUM (
    'application',
    'processing',
    'underwriting',
    'clear_to_close'
);
```

### Functions/Procedures

| Rule | Convention |
|------|------------|
| Format | `verb_noun` |
| Triggers | `trg_{table}_{action}` |

```sql
CREATE FUNCTION calculate_dti(...) RETURNS DECIMAL;
CREATE FUNCTION get_loan_by_id(...) RETURNS loans;
CREATE TRIGGER trg_loans_updated_at BEFORE UPDATE ON loans;
```

---

## API Naming Conventions

### REST Endpoints

| Rule | Convention | Example |
|------|------------|---------|
| Base URL | `/api/v1` | `https://api.los.com/api/v1` |
| Resources | Plural nouns, kebab-case | `/loans`, `/loan-products` |
| Nested resources | Max 2 levels | `/loans/{id}/documents` |
| Actions | Verb suffix | `/loans/{id}/submit` |
| Query params | camelCase | `?pageSize=20&sortBy=createdAt` |

```
# Good
GET    /api/v1/loans
GET    /api/v1/loans/{id}
POST   /api/v1/loans
PUT    /api/v1/loans/{id}
PATCH  /api/v1/loans/{id}
DELETE /api/v1/loans/{id}

GET    /api/v1/loans/{id}/documents
POST   /api/v1/loans/{id}/submit
POST   /api/v1/loans/{id}/lock

# Bad
GET    /api/v1/getLoan/{id}
POST   /api/v1/createLoan
GET    /api/v1/loan/{id}  # Should be plural
```

### HTTP Methods

| Method | Usage | Idempotent |
|--------|-------|------------|
| GET | Read resource(s) | Yes |
| POST | Create resource | No |
| PUT | Replace resource | Yes |
| PATCH | Partial update | Yes |
| DELETE | Remove resource | Yes |

### Request/Response Bodies

| Rule | Convention |
|------|------------|
| Field names | camelCase |
| Date format | ISO 8601 (`2024-01-15T10:30:00Z`) |
| Money | String with decimal (`"125000.00"`) or cents integer |
| IDs | UUID strings |

```json
// Request
{
  "loanAmount": "250000.00",
  "propertyType": "singleFamily",
  "borrower": {
    "firstName": "John",
    "lastName": "Doe",
    "dateOfBirth": "1985-06-15"
  }
}

// Response
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "loanNumber": "LN-2024-00001",
  "status": "application",
  "createdAt": "2024-01-15T10:30:00Z"
}
```

### Error Responses

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Loan amount exceeds maximum limit",
    "details": [
      {
        "field": "loanAmount",
        "message": "Must be less than 5000000"
      }
    ],
    "requestId": "req_abc123"
  }
}
```

### Pagination

```json
// Request
GET /api/v1/loans?page=2&pageSize=20&sortBy=createdAt&sortOrder=desc

// Response
{
  "data": [...],
  "pagination": {
    "page": 2,
    "pageSize": 20,
    "totalItems": 150,
    "totalPages": 8,
    "hasNext": true,
    "hasPrevious": true
  }
}
```

---

## Code Naming Conventions

### Go (Backend API)

| Element | Convention | Example |
|---------|------------|---------|
| Packages | lowercase, single word | `loan`, `user`, `document` |
| Exported types | PascalCase | `LoanService`, `UserRepository` |
| Unexported | camelCase | `validateLoan`, `parseDate` |
| Interfaces | PascalCase, `-er` suffix | `LoanRepository`, `DocumentProcessor` |
| Constants | PascalCase or ALL_CAPS | `MaxLoanAmount`, `DEFAULT_TIMEOUT` |
| Files | snake_case | `loan_service.go`, `user_handler.go` |

```go
package loan

// Exported types
type LoanService struct { ... }
type LoanRepository interface { ... }

// Exported functions
func NewLoanService(repo LoanRepository) *LoanService { ... }
func (s *LoanService) CreateLoan(ctx context.Context, req CreateLoanRequest) (*Loan, error) { ... }

// Unexported
func validateLoanAmount(amount decimal.Decimal) error { ... }
```

### Python (AI Services)

| Element | Convention | Example |
|---------|------------|---------|
| Modules | snake_case | `document_classifier.py` |
| Classes | PascalCase | `DocumentClassifier`, `UnderwritingAssistant` |
| Functions | snake_case | `classify_document`, `extract_data` |
| Variables | snake_case | `loan_amount`, `borrower_name` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_FILE_SIZE`, `DEFAULT_MODEL` |
| Private | Leading underscore | `_internal_method` |

```python
# document_classifier.py

MAX_FILE_SIZE = 10 * 1024 * 1024  # 10MB

class DocumentClassifier:
    def __init__(self, model_path: str):
        self._model = self._load_model(model_path)

    def classify_document(self, file_path: str) -> DocumentType:
        ...

    def _preprocess_image(self, image: np.ndarray) -> np.ndarray:
        ...
```

### TypeScript/React (Frontend)

| Element | Convention | Example |
|---------|------------|---------|
| Components | PascalCase | `LoanApplication.tsx`, `BorrowerForm.tsx` |
| Hooks | camelCase, `use` prefix | `useLoan`, `useDocumentUpload` |
| Utils | camelCase | `formatCurrency.ts`, `validateSSN.ts` |
| Types/Interfaces | PascalCase | `Loan`, `Borrower`, `LoanFormValues` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_UPLOAD_SIZE`, `API_BASE_URL` |
| CSS/Styles | kebab-case or camelCase | `loan-card.module.css` |

```typescript
// components/LoanApplication.tsx
import { useLoan } from '@/hooks/useLoan';
import { Loan, LoanFormValues } from '@/types/loan';
import { formatCurrency } from '@/utils/formatCurrency';

interface LoanApplicationProps {
  initialData?: Partial<Loan>;
  onSubmit: (values: LoanFormValues) => void;
}

export function LoanApplication({ initialData, onSubmit }: LoanApplicationProps) {
  const { loan, updateLoan } = useLoan(initialData?.id);
  // ...
}
```

---

## File & Directory Naming

### Project Structure

```
los-2.0/
├── src/
│   ├── api/                    # Go API service
│   │   ├── cmd/
│   │   │   └── server/
│   │   │       └── main.go
│   │   ├── internal/
│   │   │   ├── loan/           # Domain packages
│   │   │   │   ├── handler.go
│   │   │   │   ├── service.go
│   │   │   │   ├── repository.go
│   │   │   │   └── models.go
│   │   │   └── ...
│   │   └── pkg/                # Shared packages
│   │       └── middleware/
│   │
│   ├── ai-services/            # Python AI services
│   │   ├── document_classifier/
│   │   │   ├── __init__.py
│   │   │   ├── classifier.py
│   │   │   └── models.py
│   │   └── ...
│   │
│   └── web/                    # Next.js frontend
│       ├── app/
│       │   ├── (auth)/
│       │   │   └── login/
│       │   │       └── page.tsx
│       │   ├── loans/
│       │   │   ├── [id]/
│       │   │   │   └── page.tsx
│       │   │   └── page.tsx
│       │   └── layout.tsx
│       ├── components/
│       │   ├── ui/             # shadcn components
│       │   ├── loan/
│       │   │   ├── LoanCard.tsx
│       │   │   └── LoanForm.tsx
│       │   └── ...
│       ├── hooks/
│       │   └── useLoan.ts
│       ├── lib/
│       │   └── api.ts
│       └── types/
│           └── loan.ts
│
├── migrations/
│   ├── 001_create_tenants.sql
│   ├── 002_create_users.sql
│   └── ...
│
├── specifications/
│   └── phase-1-modules/
│       ├── 01-iam/
│       │   ├── data-model.md
│       │   └── api-contract.md
│       └── ...
│
└── infrastructure/
    ├── terraform/
    │   ├── modules/
    │   └── environments/
    └── k8s/
        ├── base/
        └── overlays/
```

### File Naming Rules

| Type | Convention | Example |
|------|------------|---------|
| Migrations | `NNN_description.sql` | `001_create_tenants.sql` |
| Specs | `kebab-case.md` | `data-model.md`, `api-contract.md` |
| Config | lowercase or `.env` | `config.yaml`, `.env.local` |
| Go files | `snake_case.go` | `loan_service.go` |
| Python files | `snake_case.py` | `document_classifier.py` |
| React components | `PascalCase.tsx` | `LoanApplication.tsx` |
| Tests | `*_test.go`, `*.test.ts` | `loan_service_test.go`, `LoanForm.test.tsx` |

---

## Abbreviations & Terms

### Approved Abbreviations

| Abbreviation | Full Term |
|--------------|-----------|
| ID | Identifier |
| UUID | Universally Unique Identifier |
| SSN | Social Security Number |
| DOB | Date of Birth |
| DTI | Debt-to-Income |
| LTV | Loan-to-Value |
| CLTV | Combined Loan-to-Value |
| APR | Annual Percentage Rate |
| VOE | Verification of Employment |
| VOI | Verification of Income |
| VOA | Verification of Assets |
| AUS | Automated Underwriting System |
| DU | Desktop Underwriter |
| LPA | Loan Product Advisor |
| LE | Loan Estimate |
| CD | Closing Disclosure |
| TRID | TILA-RESPA Integrated Disclosure |
| QM | Qualified Mortgage |
| ATR | Ability to Repay |
| HMDA | Home Mortgage Disclosure Act |
| NMLS | Nationwide Multistate Licensing System |
| LO | Loan Officer |
| UW | Underwriter |
| CTC | Clear to Close |

### Avoid These Abbreviations

| Avoid | Use Instead |
|-------|-------------|
| amt | amount |
| num | number |
| qty | quantity |
| desc | description |
| addr | address |
| yr | year |
| mo | month |
| dt | date |

---

## Commit Message Conventions

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

### Types

| Type | Description |
|------|-------------|
| feat | New feature |
| fix | Bug fix |
| docs | Documentation only |
| style | Formatting, no code change |
| refactor | Code change, no new feature or fix |
| perf | Performance improvement |
| test | Adding/fixing tests |
| chore | Maintenance tasks |
| spec | Specification changes |

### Examples

```
feat(loan): add DSCR calculation for investment properties

fix(auth): resolve session timeout on token refresh

docs(api): update OpenAPI spec for loan endpoints

spec(underwriting): add condition management data model
```

---

## Version Numbering

Follow [Semantic Versioning](https://semver.org/):

```
MAJOR.MINOR.PATCH

1.0.0 - Initial release
1.1.0 - New feature (backward compatible)
1.1.1 - Bug fix
2.0.0 - Breaking change
```

### Pre-release

```
1.0.0-alpha.1
1.0.0-beta.1
1.0.0-rc.1
```

---

## Summary Checklist

- [ ] Database: snake_case for all objects
- [ ] API endpoints: kebab-case, plural resources
- [ ] API fields: camelCase
- [ ] Go: PascalCase exports, camelCase internal
- [ ] Python: snake_case, PascalCase classes
- [ ] TypeScript: PascalCase components, camelCase functions
- [ ] Files: Match language convention
- [ ] Commits: Conventional Commits format
