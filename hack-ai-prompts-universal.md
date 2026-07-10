# AI Hackathon — Universal Prompt Playbook

## Works for ANY Domain: Telecom, Retail, Banking, Healthcare, Aerospace, Manufacturing, Logistics, etc.

---

## How to Use

1. **Read the use case** (5 min)
2. **Fill the Placeholder Table below** (5 min)
3. **Execute prompts in order** — each prompt tells you what to feed it from previous outputs
4. **Follow the dependency arrows** — prompts are chained; outputs feed into inputs

---

## Placeholder Reference Table

Fill this FIRST. Everything else flows from here.

| Placeholder | What to Write | Examples |
|-------------|---------------|----------|
| `{{APP_NAME}}` | Application name | "Claim Tracker", "Network Fault Manager", "Patient Intake System" |
| `{{DOMAIN}}` | Industry/domain | Telecom, Healthcare, Retail, Banking, Aerospace, Logistics |
| `{{PROBLEM_STATEMENT}}` | 2-3 sentence problem from the challenge doc | "Help field engineers log, triage, and resolve network faults..." |
| `{{CASE_STUDY}}` | The specific scenario/example given | "Customer X reports intermittent signal loss in Zone 5..." |
| `{{PERSONAS}}` | 4-5 user roles from the use case | "Field Engineer, Supervisor, NOC Analyst, Customer, Admin" |
| `{{PRIMARY_ENTITY}}` | The main "thing" being tracked | "applications", "tickets", "claims", "orders", "faults", "patients" |
| `{{CHILD_ENTITY}}` | Items/docs/steps attached to the primary entity | "documents", "tasks", "line_items", "test_results", "notes" |
| `{{KEY_ENTITIES}}` | All main data objects (4-6) | "Faults, Engineers, Zones, Tasks, Equipment, Reports" |
| `{{KEY_WORKFLOWS}}` | Main process flows (3-5 steps) | "Report → Triage → Assign → Resolve → Close" |
| `{{STATUSES}}` | Status values for the primary entity | "new, triaged, assigned, in_progress, resolved, closed" |
| `{{AI_FEATURE_1}}` | First AI feature (analysis/classification type) | "Fault Classification", "Risk Assessment", "Priority Scoring" |
| `{{AI_FEATURE_2}}` | Second AI feature (content generation type) | "Resolution Suggestion", "Customer Communication", "Report Generation" |
| `{{AI_FEATURE_3}}` | Third AI feature (assessment/summary type) | "Readiness Summary", "Compliance Check", "Quality Score" |

---

## Prompt Dependency Map

```
┌─────────────────────────────────────────────────────────────────────┐
│                        PROMPT FLOW DIAGRAM                          │
│                                                                      │
│  ┌──────────┐     ┌──────────┐     ┌──────────┐                    │
│  │ P1.1     │────▶│ P1.2     │────▶│ P5.1     │                    │
│  │ Reqts    │     │ SSD      │     │ Specs    │                    │
│  └────┬─────┘     └──────────┘     └─────┬────┘                    │
│       │                                    │                         │
│       ▼                                    ▼                         │
│  ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐  │
│  │ P2.1     │────▶│ P6.1     │────▶│ P6.2     │────▶│ P6.3     │  │
│  │ Database │     │ Backend  │     │ Frontend │     │ AI Svc   │  │
│  └──────────┘     └─────┬────┘     └──────────┘     └──────────┘  │
│                          │                                           │
│  ┌──────────┐            │          ┌──────────┐     ┌──────────┐  │
│  │ P3.1     │            └─────────▶│ P7.1     │────▶│ P8.1     │  │
│  │ Arch     │                       │ Tests    │     │ Trace    │  │
│  └──────────┘                       └──────────┘     └──────────┘  │
│                                                                      │
│  ┌──────────┐     ┌──────────┐     ┌──────────┐                    │
│  │ P4.1     │     │ P9.1     │     │ P10.1    │                    │
│  │ Wireframe│     │ Review   │     │ README   │                    │
│  └──────────┘     │ Agent    │     └──────────┘                    │
│                   └──────────┘                                       │
│                                                                      │
│  LEGEND:  ────▶ = "Output feeds into"                               │
│           Independent prompts can run in parallel                    │
└─────────────────────────────────────────────────────────────────────┘
```

### Dependencies Explained

| Prompt | Depends On | What It Needs From Previous |
|--------|-----------|----------------------------|
| P1.1 (Requirements) | Nothing | Start here — uses only placeholders |
| P1.2 (SSD) | P1.1 | Paste the full requirements output |
| P2.1 (Database) | P1.1 | Uses entities/rules identified in requirements |
| P3.1 (Architecture) | Nothing | Uses only placeholders (run in parallel with P1) |
| P4.1 (Wireframes) | P1.1 | Uses screen list from requirements |
| P5.1 (Specs/DSL) | P1.2 + P2.1 | Uses SSD modules + database table names |
| P6.1 (Backend) | P2.1 | **Paste the DDL** from database output |
| P6.2 (Frontend) | P6.1 | Needs to know the API endpoints created |
| P6.3 (AI Service) | P6.1 | Part of backend; uses entity structure |
| P7.1 (Tests) | **Your actual code** | Paste your real endpoint paths + table names + status values |
| P8.1 (Traceability) | **Your actual code** | Paste your real file list + endpoints + tables + test IDs |
| P9.1 (Review Agent) | P6.1 | Reviews the code produced by P6.1 |
| P10.1 (README) | All | Summarizes everything built |

### ⚡ Key Insight: P7.1 and P8.1 Don't Need Forward-Threaded IDs

The old approach required carrying IDs forward from P1.1 → P2.1 → P6.1 → P7.1 → P8.1 across multiple AI tools. This is fragile and slow.

**The new approach:** P7.1 and P8.1 are "reverse-engineered" — they take your **actual built artifacts** (real file paths, real endpoints, real table names) and generate tests/matrix from those. This means:
- ✅ Works even if you used 5 different AI tools
- ✅ No ID drift between docs and code
- ✅ Tests always reference real endpoints
- ✅ Matrix always maps to real files
- ✅ Takes 3 minutes to gather inputs (just copy from your code)

### Parallel Execution Strategy (Strategy A — Docs First)

```
Time 0:00 ──────────────────────────────────────────────── Time 3:30

WINDOW 1 (Docs):   [P1.1]──[P1.2]──[P2.1]──[P3.1]──[P5.1]──[P7.1]──[P8.1]──[P10.1]
WINDOW 2 (Code):        [P6.1 (start early)]──[P6.2]──[P6.3]──[fix/test]──[P9.1]
WINDOW 3 (UI):                          [P4.1 in v0.dev]
```

---

## 🔥 STRATEGY B: Code-First, Then Reverse-Engineer ALL Docs

**This is the fastest approach when time is tight.** Build the working software first, then upload your entire codebase to an AI with large context (Google AI Studio / Gemini) and generate ALL documentation artifacts in one shot.

### Why Strategy B?

| Factor | Strategy A (Docs First) | Strategy B (Code First) |
|--------|------------------------|------------------------|
| Time on docs | ~1.5 hours upfront | ~30 min at the end |
| Time on code | ~1.5 hours | ~2 hours (more time to build well) |
| Docs match code? | May drift | ✅ Always perfect (derived from code) |
| Traceability | Requires ID threading | ✅ Inherently consistent |
| Works across multiple AI tools? | Fragile | ✅ One upload at the end |
| Best for | Detailed, polished docs | Maximum working software quality |

### Strategy B Timeline

```
0:00–0:05   Read use case. Fill placeholder table.
0:05–0:20   Generate DDL (P2.1) — needed for backend.
0:20–1:50   BUILD: Backend (P6.1) + Frontend (P6.2) + AI Service (P6.3)
1:50–2:05   Get app working E2E. Seed data. Verify demo flow.
2:05–2:10   Prep code for upload:
            PowerShell: Get-ChildItem backend -Recurse -Filter *.py | ForEach-Object { "# FILE: $($_.Name)`n$(Get-Content $_ -Raw)`n" } | Set-Clipboard
            OR: just upload .py files directly to Google AI Studio
2:10–2:40   Run MEGA-PROMPT (below) → generates D1, D2, D3, D4, D6, D8, D9, README
2:40–2:50   Screenshots of working app = wireframes (D5)
2:50–3:15   Build Code Review Agent (P9.1) + run it on your code (D10)
3:15–3:25   Compile prompt history
3:25–3:30   Final check — all 10 deliverables exist ✓
```

### Strategy B — The Mega-Prompt (upload ALL code files, then paste this)

```
I built this application for an AI-assisted SDLC hackathon. The domain is {{DOMAIN}}.
The app is called "{{APP_NAME}}" — {{PROBLEM_STATEMENT}}.
Case study: {{CASE_STUDY}}

I'm uploading my COMPLETE codebase. Read ALL files carefully, then generate the following 8 deliverables. Each must be production-quality, professional Markdown (or CSV where noted).

---

## DELIVERABLE 1: Functional Requirements Document (output as Markdown)

From my code, infer:
- **5 Personas**: Read roles from seed_data/auth → create personas with names, goals, pain points
- **15+ User Stories**: One per endpoint → "As a [role from RBAC], I want [what the endpoint does], So that [business value]"
  - Include Acceptance Criteria (Given/When/Then) inferred from validation logic
  - Include Priority (Must/Should/Could) based on core vs supplementary features
- **10+ Business Rules**: Extract from CHECK constraints, status transitions, validation logic, role checks
- **Non-Functional Requirements**: Infer from middleware (security), error handling (reliability), CORS (usability)
- **3 User Journeys**: Trace through status transitions for happy path, exception, and escalation flows
- **Screen Requirements**: Infer from frontend HTML/JS — what each view does, fields, actions
- **Assumptions & Constraints**: 5+ each, inferred from tech choices and scope

---

## DELIVERABLE 2: Architecture Diagrams (Mermaid syntax)

From my code structure and imports, generate:
1. **Logical Architecture** (Mermaid) — layers inferred from folder structure (routers/services/middleware/database)
2. **Technical Architecture** (Mermaid) — actual tech at each layer (read from imports: FastAPI, sqlite3, Gemini, etc.)
3. **Data Flow Diagram** (Mermaid) — trace a request through: route → service → database → response
4. **Integration Diagram** (Mermaid) — show LLM API calls, file uploads, auth flow
5. **Security Diagram** (Mermaid) — auth middleware chain, role checks, token flow

---

## DELIVERABLE 3: Database Design Document (Markdown)

From my DDL/database.py:
- Reproduce the schema as a formal design document
- Generate **Mermaid ER diagram** from foreign keys
- Create **Data Dictionary**: Table | Column | Type | Nullable | Default | Description
- Document **State Machine**: all status fields with valid transitions
- Include the sample data descriptions from seed_data.py

---

## DELIVERABLE 4: Story-to-Spec Decomposition (Markdown)

From my code structure:
- **Module breakdown**: one module per router file (MOD-01 through MOD-XX)
- **Epic-to-Story mapping table**: group endpoints into epics by module
- **Workflow definitions**: infer from status transition logic
- **Validation rules registry**: extract from Pydantic models + endpoint checks
- **Spec units table**: ID | Story | Component | Description | Complexity

---

## DELIVERABLE 6: SPECS/DSL in YAML (Markdown with YAML blocks)

From my endpoints + Pydantic models, generate YAML spec for EACH endpoint:
- spec_id, title, module, method, path, auth_required, allowed_roles
- request: fields with types + validations (read from Pydantic models)
- response: success schema + error cases (read from endpoint return statements)
- business_rules referenced
Also include project file tree and screen behavior specs from frontend.

---

## DELIVERABLE 8: Functional Test Cases (CSV format)

Generate 40+ test cases as CSV:
Header: TestID,Module,TestType,Priority,Title,Preconditions,Steps,TestData,ExpectedResult,ActualResult,Status

- Read my ACTUAL endpoint paths, field names, status values, roles
- Positive (10+), Negative (10+), Boundary (5+), Workflow (5+), Security (5+), AI (5+)
- Steps must reference MY EXACT endpoint paths
- Leave ActualResult and Status empty

---

## DELIVERABLE 9: Traceability Matrix (CSV format)

Generate as CSV:
Header: RequirementID,RequirementTitle,UserStory,Module,SpecID,DatabaseTables,CodeModules,APIEndpoints,TestCaseIDs,AIPromptUsed,AIOutputType,DemoEvidence

- Infer 15 requirements from what the code does
- Map to MY ACTUAL table names, file paths, endpoints
- Cross-reference test case IDs from Deliverable 8
- No orphan requirements (every REQ has tests)
- Use consistent IDs across all columns

---

## DELIVERABLE: README.md

Generate:
- Title + overview (infer from what the app does)
- Features list (one per endpoint group)
- Tech stack table (read from imports/requirements)
- Setup instructions (infer from code structure)
- Demo credentials (read from seed_data)
- API reference table (all endpoints)
- AI features section (read from ai_service.py)

---

OUTPUT each deliverable as a clearly-separated section with a header. Use proper Markdown formatting. For CSVs, output as code blocks.
```

### Strategy B — Supplementary Prompts

If the mega-prompt output is too large or gets cut off, split into two prompts:

**Prompt B.1 — Docs (D1, D2, D3, D4, D6)**
```
[Upload code files]
Read my code. Generate these 5 deliverables: Requirements Doc (D1), Architecture Diagrams in Mermaid (D2), Database Design (D3), Story Decomposition (D4), YAML Specs (D6). Professional Markdown quality. Infer everything from the code.
```

**Prompt B.2 — CSVs + README (D8, D9, README)**
```
[Same uploaded code files]
Read my code. Generate: 40+ Test Cases CSV (D8), Traceability Matrix CSV (D9), and README.md. Use my EXACT file names, endpoints, tables. Internally consistent IDs.
```

### Strategy B — For Wireframes (D5)

Screenshots of your working app serve as wireframes. Alternatively, at minute 2:40:
1. Open your running app in browser
2. Screenshot each screen (Dashboard, List, Form, Detail, AI Actions)
3. Save as `deliverables/05-wireframes/screen-01-dashboard.png` etc.

OR paste your `index.html` into v0.dev and ask it to render/improve it — screenshot the result.

### When to Choose Strategy A vs B

| Choose Strategy A if... | Choose Strategy B if... |
|------------------------|------------------------|
| You want polished, detailed docs | You want maximum code quality |
| You have experience with the domain | The use case is complex — need more build time |
| Multiple team members (split docs/code) | Working solo — need efficiency |
| You want docs to guide your code | You want code to be the source of truth |
| Your AI tool has limited context | You have Google AI Studio (1M context) |

### Combining A and B (Best of Both)

You can also hybrid: do P2.1 (DDL) upfront (15 min) so your backend has a solid schema, then build code, then reverse-engineer the rest. This is what the revised timeline above shows.

---


## PHASE 1: Requirements & Decomposition (20 min)

### Prompt 1.1 — Functional Requirements Document

**Deliverable:** D1 (10 marks) | **Depends on:** Nothing (start here) | **Feeds into:** P1.2, P2.1, P4.1, P8.1

```
You are a Senior Business Analyst specializing in {{DOMAIN}}. Generate a comprehensive Functional Requirements Document for "{{APP_NAME}}."

## Context
{{PROBLEM_STATEMENT}}

## Case Study
{{CASE_STUDY}}

## Generate ALL of the following sections:

### 1. Personas (minimum 5)
Roles: {{PERSONAS}}
For each: Name, Role title, Department, Goals (3+), Pain points (2+), Key tasks

### 2. User Stories (minimum 15)
Format:
- ID: US-XXX
- Title
- As a [persona], I want [action], So that [benefit]
- Acceptance Criteria (Given/When/Then — at least 2 per story)
- Priority: Must Have / Should Have / Could Have
- Business Rules: [reference rule IDs]

Cover stories for: creation, viewing, updating, assignment, status changes, AI-assisted actions, reporting, admin functions.

### 3. Business Rules (minimum 10)
Format: BR-XXX | Rule Name | Description | Condition | Action
Cover:
- Data validation rules
- Workflow/state transition rules (which status can go to which)
- Time-based rules (SLA, escalation, expiry)
- Business logic specific to {{DOMAIN}}
- Access control rules (who can do what)
- Calculation/derivation rules

### 4. Non-Functional Requirements
- Performance: response times, throughput, concurrent users
- Security: authentication, authorization, encryption, audit logging
- Availability: uptime target, recovery
- Usability: responsive design, accessibility, learnability
- Scalability: growth projections
- Compliance: any industry-specific regulations for {{DOMAIN}}

### 5. User Journeys (3 complete flows)
For each: Trigger → Steps (5-8) → Decision points → End state → Exception handling
- Journey 1: Happy path (complete end-to-end success)
- Journey 2: Exception path (something goes wrong → recovery)
- Journey 3: Escalation path (time breach or priority change → resolution)

### 6. Screen-Level Requirements (6-8 screens)
For each: Screen name, Purpose, Key fields/components, User actions, Validations, Navigation (where user came from, where they go next)

### 7. Assumptions & Constraints
- 5+ assumptions (what you're taking as given)
- 5+ constraints (technology, time, scope, budget, regulatory)

Format as professional Markdown with headings, numbered lists, and tables.
```

---

### Prompt 1.2 — Story-to-Spec Decomposition (SSD)

**Deliverable:** D4 (8 marks) | **Depends on:** P1.1 output | **Feeds into:** P5.1, P8.1

```
You are a Technical Product Owner. Decompose the following requirements into implementation-ready specification units for "{{APP_NAME}}."

## INPUT — Paste requirements from previous step:
[PASTE FULL OUTPUT OF PROMPT 1.1 HERE]

## Generate:

### 1. Module Breakdown (5-7 modules)
Format: MOD-XX: [Module Name] — [One-line description, 2-3 key capabilities]

### 2. Epic-to-Story Mapping
| Epic ID | Epic Name | Module | User Stories (IDs) | Priority |
|---------|-----------|--------|-------------------|----------|

### 3. Workflow Definitions (one per module)
For each:
- Name
- Trigger: What starts this workflow
- Steps: Numbered 1-N
- Decision points: if/else branches
- End state: What marks completion
- Error handling: What happens on failure

### 4. Business Rules Registry
| Rule ID | Rule Name | Module | Condition | Action | Priority | Validated By |
|---------|-----------|--------|-----------|--------|----------|-------------|

### 5. Validation Rules Registry
| Val ID | Entity.Field | Rule Type | Rule | Error Message | Severity |
|--------|-------------|-----------|------|---------------|----------|
(Rule types: required, format, range, dependency, uniqueness, business)

### 6. Implementation-Ready Spec Units
| Spec Unit | Story | Component | Description | Inputs | Outputs | Dependencies | Size |
|-----------|-------|-----------|-------------|--------|---------|-------------|------|
(Component: Frontend / Backend-API / Backend-Service / Database / AI-Integration)
(Size: S=<2hrs, M=2-4hrs, L=4-8hrs)

Format as Markdown with tables.
```

---

## PHASE 2: Database Design (20 min)

### Prompt 2.1 — Complete Database Design

**Deliverable:** D3 (10 marks) | **Depends on:** P1.1 (entities & rules) | **Feeds into:** P5.1, P6.1, P8.1

```
You are a Database Architect. Design a complete relational database for "{{APP_NAME}}" in the {{DOMAIN}} domain.

## INPUT — Key information from requirements:
- Primary entity: {{PRIMARY_ENTITY}}
- Child/related entity: {{CHILD_ENTITY}}
- All entities: {{KEY_ENTITIES}}
- Workflows: {{KEY_WORKFLOWS}}
- Status values: {{STATUSES}}
- Case study: {{CASE_STUDY}}

## Deliver ALL of the following:

### 1. Logical Data Model
List every entity with:
- Attributes (name + meaning)
- Relationships (one-to-many, many-to-many)
- Cardinality

Minimum 8-10 tables covering:
- Core business entities (from {{KEY_ENTITIES}})
- Users and roles
- Workflow/status tracking
- AI-generated content storage (summaries, recommendations, generated text)
- Audit trail / activity log
- Configuration / reference data

### 2. Physical Schema — SQLite-compatible DDL
For each table, generate CREATE TABLE with:
- INTEGER PRIMARY KEY AUTOINCREMENT
- Foreign keys (REFERENCES + ON DELETE CASCADE/SET NULL)
- NOT NULL on required fields
- DEFAULT for status fields, timestamps, booleans
- CHECK constraints for enum/status values (e.g., CHECK(status IN ('new','open','closed')))
- Indexes on: foreign keys, status fields, date fields, frequently filtered columns
- created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
- updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP

### 3. ER Diagram — Mermaid syntax
Complete erDiagram with all entities, attributes, and relationship lines.

### 4. Sample Data — INSERT statements
- 5 users (different roles matching {{PERSONAS}})
- Reference/lookup data (types, categories, configurations)
- 5+ primary entity records in different statuses (MUST include the case study scenario)
- 10+ child entity records in various states
- Sample audit log entries
- Sample AI-generated content records

### 5. Data Dictionary
| Table | Column | SQLite Type | Nullable | Default | FK Reference | Description |
|-------|--------|-------------|----------|---------|-------------|-------------|

### 6. State Machine
For each status field, show:
- All valid values
- Allowed transitions: FROM → TO (with trigger/condition)
- Invalid transitions (explicitly noted)

Format as Markdown. Use code blocks for SQL.
```


---

## PHASE 3: Architecture Diagrams (15 min)

### Prompt 3.1 — Architecture Diagrams

**Deliverable:** D2 (10 marks) | **Depends on:** Nothing (uses placeholders only) | **Feeds into:** P10.1

```
You are a Solutions Architect. Generate 5 architecture diagrams for "{{APP_NAME}}" — a {{DOMAIN}} application.

## Tech Stack (default — adjust if needed):
- Frontend: HTML5 + Tailwind CSS + Alpine.js (single-page app, no build step)
- Backend: Python FastAPI (REST API)
- Database: SQLite (relational, file-based)
- AI/LLM: Google Gemini API (gemini-1.5-flash)
- Authentication: JWT tokens with role-based access
- Deployment: Local development (single machine)

## Generate 5 diagrams in BOTH PlantUML and Mermaid.js syntax:

### Diagram 1: Logical Architecture
- Layers: User Interface → API Layer → Business Logic → Data Access → Database
- Cross-cutting concerns: Authentication, Authorization, Audit Logging, AI/LLM Services, Error Handling

### Diagram 2: Technical Architecture
- Show specific technologies at each layer
- Show data flow direction (arrows)
- Show external services (LLM API, file storage)
- Show internal components (routers, services, middleware)

### Diagram 3: Data Flow Diagram
Show end-to-end data flow for these operations:
- {{PRIMARY_ENTITY}} creation (user input → API → DB → response)
- {{CHILD_ENTITY}} processing (upload → validate → store → update status)
- AI feature invocation (trigger → gather context → LLM call → store result → display)
- Workflow transition (user action → validation → state change → audit log → notification)

### Diagram 4: Integration Architecture
- Internal API structure (route groups, middleware chain)
- External LLM integration (prompt construction → API call → response parsing → fallback)
- File/document handling (upload → storage → retrieval)
- Notification/communication service (even if mocked)

### Diagram 5: Security Architecture
- Authentication flow: Login → JWT issued → Token in header → Middleware validates → Route executes
- Authorization matrix: Role × Resource × Action grid
- Data protection: PII handling, encryption considerations
- Audit: What gets logged, where it's stored

For each diagram provide:
1. PlantUML code (@startuml ... @enduml)
2. Mermaid.js code (for Markdown rendering)
3. Brief 2-3 sentence description of what the diagram shows
```

---

## PHASE 4: Wireframes / UI Design (10 min)

### Prompt 4.1 — UI Wireframes

**Deliverable:** D5 (7 marks) | **Depends on:** P1.1 (screen list) | **Feeds into:** P6.2

💡 **Use in:** v0.dev, Lovable.dev, Bolt.new, or any AI UI generator

```
Build a professional internal tool UI for "{{APP_NAME}}" in the {{DOMAIN}} domain. Use React + Tailwind CSS. Modern, clean design suitable for enterprise use (blue/slate color palette, good typography, proper spacing).

## Context
{{PROBLEM_STATEMENT}}
Users: {{PERSONAS}}

## Generate these 7 screens:

### Screen 1: Dashboard
- 4-5 KPI cards at top (counts/metrics relevant to {{PRIMARY_ENTITY}} tracking)
- Status distribution (mini bar chart or colored pills showing count per status)
- Recent activity table (last 10 items: ID, key field, status badge, date, assignee)
- Quick action buttons (Create New, View All)

### Screen 2: {{PRIMARY_ENTITY}} List View
- Data table with columns: ID, 2-3 key fields, Status (colored badge), Assigned To, Created Date, Actions
- Filter bar: Status dropdown, Assignee dropdown, Date range, Search text
- Sortable column headers
- Pagination
- Row click navigates to detail

### Screen 3: Create {{PRIMARY_ENTITY}} Form
- Logical field groups with section headings
- Input types: text, select/dropdown, number (with currency/unit), date picker, textarea, file upload (drag-drop zone)
- Inline validation messages (red text below field)
- Cancel and Submit buttons

### Screen 4: {{PRIMARY_ENTITY}} Detail / 360-View
- Header: Key identifier + status badge + assigned user + age (days since created)
- Tabbed content area:
  - Tab 1: {{CHILD_ENTITY}} list (table with status, actions per row)
  - Tab 2: AI Actions (3 action cards/buttons for {{AI_FEATURE_1}}, {{AI_FEATURE_2}}, {{AI_FEATURE_3}})
  - Tab 3: Activity Timeline (chronological audit entries)
- Right sidebar or action bar: Change Status dropdown, Assign To dropdown, Priority selector
- Progress indicator (e.g., "3 of 5 items complete" with bar)

### Screen 5: Workflow / Kanban Board
- Columns matching {{STATUSES}}
- Cards in each column showing: title/ID, key info line, assigned avatar, days in status, priority dot
- Drag handle or "Move to" button on cards
- Filter strip at top (assignee, priority, date)

### Screen 6: AI Action Results
- Trigger button with icon and label
- Loading skeleton while AI processes
- Result card with:
  - Score/rating (circular gauge or number badge) if applicable
  - Structured content (bullet points, key-value pairs)
  - Narrative paragraph
  - Actionable recommendations
- "Copy" and "Apply/Send" buttons
- "Regenerate" option

### Screen 7: Navigation Shell
- Left sidebar: App logo, nav links with icons (Dashboard, {{PRIMARY_ENTITY}} List, Create New, Reports), collapsed state for mobile
- Top bar: Page title, user avatar+name+role badge, notification bell, logout
- Breadcrumbs below top bar

Generate complete React + Tailwind components. Production quality. Responsive.
```


---

## PHASE 5: SPECS / DSL (folded with Phase 2)

### Prompt 5.1 — Structured YAML Specifications

**Deliverable:** D6 (12 marks) | **Depends on:** P1.2 (modules) + P2.1 (tables) | **Feeds into:** P6.1, P8.1

```
You are a Specification Engineer. Generate structured YAML specifications for "{{APP_NAME}}" in {{DOMAIN}}.

## INPUT — Use these from previous outputs:
- Modules from SSD: [PASTE MODULE LIST FROM P1.2]
- Database tables: [PASTE TABLE NAMES FROM P2.1]
- Statuses: {{STATUSES}}

## Spec Format — Use for EVERY endpoint:

```yaml
spec_id: SPEC-XXX
title: "[Action] [Entity]"
module: "MOD-XX: [Module Name]"
type: api | screen | workflow | validation
version: "1.0"

endpoint:
  method: GET | POST | PUT | DELETE
  path: "/api/{{PRIMARY_ENTITY}}/..."
  auth_required: true
  allowed_roles: [role1, role2]

request:
  headers:
    Authorization: "Bearer {token}"
  params:  # query params for GET
    field: {type: string, required: false, description: "..."}
  body:    # for POST/PUT
    field_name:
      type: string | integer | float | boolean | enum | date | file | text
      required: true | false
      validation:
        - {rule: "max_length", value: 100}
        - {rule: "pattern", value: "^[A-Z]{3}\\d+$"}
        - {rule: "enum", values: ["val1", "val2"]}
      description: "What this field means"

response:
  success:
    status: 200 | 201
    body:
      field: {type: "...", description: "..."}
  errors:
    - {status: 400, code: "VALIDATION_ERROR", message: "..."}
    - {status: 404, code: "NOT_FOUND", message: "..."}
    - {status: 403, code: "FORBIDDEN", message: "..."}

business_rules: ["BR-001", "BR-003"]
test_cases: ["TC-001", "TC-002"]
```

## Generate specs for ALL of these (12-15 specs):

### Auth (2)
- SPEC-001: POST /api/auth/login
- SPEC-002: GET /api/auth/me

### {{PRIMARY_ENTITY}} CRUD (5)
- SPEC-003: POST /api/{{PRIMARY_ENTITY}} — Create
- SPEC-004: GET /api/{{PRIMARY_ENTITY}} — List with filters
- SPEC-005: GET /api/{{PRIMARY_ENTITY}}/{id} — Get detail with {{CHILD_ENTITY}}
- SPEC-006: PUT /api/{{PRIMARY_ENTITY}}/{id}/assign — Assign owner
- SPEC-007: PUT /api/{{PRIMARY_ENTITY}}/{id}/status — Change status

### {{CHILD_ENTITY}} Management (3)
- SPEC-008: POST /api/{{PRIMARY_ENTITY}}/{id}/{{CHILD_ENTITY}} — Add/upload
- SPEC-009: PUT /api/{{CHILD_ENTITY}}/{cid}/validate — Approve
- SPEC-010: PUT /api/{{CHILD_ENTITY}}/{cid}/reject — Reject with reason

### AI Features (3)
- SPEC-011: POST /api/{{PRIMARY_ENTITY}}/{id}/ai/analyze — {{AI_FEATURE_1}}
- SPEC-012: POST /api/{{PRIMARY_ENTITY}}/{id}/ai/generate — {{AI_FEATURE_2}}
- SPEC-013: POST /api/{{PRIMARY_ENTITY}}/{id}/ai/assess — {{AI_FEATURE_3}}

### Dashboard (1)
- SPEC-014: GET /api/dashboard/stats

## Also generate:

### Screen Specs (6 screens)
For each screen from the UI design: route, layout type, fields with validations, actions with triggers, access roles.

### Project File Tree
```
{{APP_NAME}}/
├── backend/
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── models.py
│   ├── routers/
│   │   ├── auth.py
│   │   ├── {{PRIMARY_ENTITY}}.py
│   │   ├── {{CHILD_ENTITY}}.py
│   │   ├── ai_services.py
│   │   └── dashboard.py
│   ├── services/
│   │   ├── ai_service.py
│   │   └── {{PRIMARY_ENTITY}}_service.py
│   ├── middleware/
│   │   └── auth.py
│   ├── seed_data.py
│   └── requirements.txt
├── frontend/
│   ├── index.html
│   └── js/
│       └── api.js
├── database/
│   ├── schema.sql
│   └── seed.sql
├── deliverables/
│   ├── 01-requirements.md
│   ├── 02-architecture/
│   ├── 03-database-design.md
│   ├── 04-story-decomposition.md
│   ├── 05-wireframes/
│   ├── 06-specs.yaml
│   ├── 08-test-cases.csv
│   └── 09-traceability-matrix.csv
├── review-agent/
│   └── review_agent.py
├── README.md
└── .env.example
```

Format as YAML within Markdown.
```

---

## PHASE 6: Working Software (100 min) ⭐ HIGHEST MARKS

### Prompt 6.1 — Backend: FastAPI Application

**Deliverable:** D7 (18 marks) | **Depends on:** P2.1 (DDL) | **Feeds into:** P6.2, P6.3, P7.1, P8.1, P9.1

⚠️ **START THIS EARLY** — Run in parallel with documentation prompts.

```
Build a complete Python FastAPI backend for "{{APP_NAME}}" — a {{DOMAIN}} application.

## Context
{{PROBLEM_STATEMENT}}

## Case Study
{{CASE_STUDY}}

## Tech Stack:
- Python 3.11+ with FastAPI
- SQLite database via sqlite3 module (NO ORM — direct SQL for simplicity)
- Pydantic v2 for request/response validation
- JWT auth via python-jose + passlib[bcrypt]
- Google Gemini AI via google-generativeai package
- CORS: allow all origins (development mode)
- File uploads: save to ./uploads/ directory

## Database Schema — USE THIS EXACT DDL:
[PASTE THE COMPLETE DDL OUTPUT FROM PROMPT 2.1 HERE]

## API Endpoints to Implement:

### Group 1: Authentication
| Method | Path | Description |
|--------|------|-------------|
| POST | /api/auth/login | Accept {username, password} → return {token, user} |
| GET | /api/auth/me | Decode JWT → return current user info |

### Group 2: {{PRIMARY_ENTITY}} CRUD
| Method | Path | Description |
|--------|------|-------------|
| POST | /api/{{PRIMARY_ENTITY}} | Create new record |
| GET | /api/{{PRIMARY_ENTITY}} | List all (query params: status, assigned_to, type/category, search) |
| GET | /api/{{PRIMARY_ENTITY}}/{id} | Get one with all related {{CHILD_ENTITY}} records |
| PUT | /api/{{PRIMARY_ENTITY}}/{id} | Update fields |
| PUT | /api/{{PRIMARY_ENTITY}}/{id}/assign | Set assigned_to user |
| PUT | /api/{{PRIMARY_ENTITY}}/{id}/status | Change status (validate allowed transitions from state machine) |

### Group 3: {{CHILD_ENTITY}} Management
| Method | Path | Description |
|--------|------|-------------|
| POST | /api/{{PRIMARY_ENTITY}}/{id}/{{CHILD_ENTITY}} | Add new (supports file upload if applicable) |
| GET | /api/{{PRIMARY_ENTITY}}/{id}/{{CHILD_ENTITY}} | List all for a parent |
| PUT | /api/{{CHILD_ENTITY}}/{cid}/validate | Mark as validated/approved |
| PUT | /api/{{CHILD_ENTITY}}/{cid}/reject | Mark as rejected with reason |

### Group 4: AI-Powered Features
| Method | Path | Description |
|--------|------|-------------|
| POST | /api/{{PRIMARY_ENTITY}}/{id}/ai/analyze | {{AI_FEATURE_1}} — analysis/classification |
| POST | /api/{{PRIMARY_ENTITY}}/{id}/ai/generate | {{AI_FEATURE_2}} — content generation |
| POST | /api/{{PRIMARY_ENTITY}}/{id}/ai/assess | {{AI_FEATURE_3}} — assessment/scoring |

### Group 5: Dashboard
| Method | Path | Description |
|--------|------|-------------|
| GET | /api/dashboard/stats | Counts by status, overdue items, recent activity |

## Implementation Requirements:

1. **Error handling**: All endpoints return {detail: "message"} with appropriate HTTP codes (400, 401, 403, 404, 500)
2. **JWT middleware**: Dependency function get_current_user() — validates token, returns user dict. Applied to all routes except POST /api/auth/login
3. **Role-based access**: Define roles matching {{PERSONAS}}. Check role in endpoints where needed.
4. **Audit logging**: INSERT into audit_log table for every create/update/delete/status-change operation
5. **State machine enforcement**: Status changes validated against allowed transitions (return 400 if invalid)
6. **AI service**: 
   - Call Google Gemini API with well-crafted domain-specific prompts
   - If GEMINI_API_KEY env var is empty/missing, return realistic MOCK responses
   - Mock responses must reference case study data for demo purposes
7. **Seed data script** (seed_data.py):
   - 5 users with different roles (password: "password123" for all, hashed with bcrypt)
   - Reference/lookup data (types, categories)
   - 5+ {{PRIMARY_ENTITY}} records in different statuses (INCLUDE the case study scenario)
   - 10+ {{CHILD_ENTITY}} records attached to parents in various states
   - Sample audit log entries
8. **requirements.txt** with pinned versions:
   - fastapi, uvicorn, python-jose[cryptography], passlib[bcrypt], python-dotenv, google-generativeai, python-multipart
9. **.env.example**:
   - SECRET_KEY=your-secret-key-change-in-production
   - GEMINI_API_KEY=your-gemini-api-key-here
   - DATABASE_PATH=./app.db
10. **Startup event**: Auto-create database tables if not exist, create uploads/ directory

## File Structure:
```
backend/
├── main.py          (FastAPI app, CORS, startup, router includes)
├── config.py        (load settings from .env via python-dotenv)
├── database.py      (get_db_connection(), init_db() from DDL)
├── models.py        (ALL Pydantic request/response models)
├── routers/
│   ├── auth.py
│   ├── primary_entity.py   (name appropriately)
│   ├── child_entity.py     (name appropriately)
│   ├── ai_services.py
│   └── dashboard.py
├── services/
│   └── ai_service.py      (Gemini calls + mock fallback)
├── middleware/
│   └── auth.py            (get_current_user dependency)
├── seed_data.py           (run standalone to populate DB)
└── requirements.txt
```

Generate COMPLETE, WORKING code for EVERY file. No "..." placeholders. No TODO comments. No abbreviated implementations. Full production code that runs with `uvicorn main:app --reload`.
```


---

### Prompt 6.2 — Frontend: Single-Page Application

**Deliverable:** D7 (part of 18 marks) | **Depends on:** P6.1 (API endpoints) | **Feeds into:** P9.1

```
Build a complete single-page frontend for "{{APP_NAME}}" using HTML5 + Tailwind CSS (CDN) + Alpine.js (CDN). No build step required.

## Context
{{PROBLEM_STATEMENT}}
User roles: {{PERSONAS}}

## Backend API: http://localhost:8000/api/
(Endpoints from the backend implementation — reference these exact paths)

## Requirements:
- Single index.html file — all views managed via Alpine.js state/routing
- Professional enterprise UI (blue/slate palette, clean spacing, readable fonts)
- Responsive (desktop primary, tablet secondary)
- No framework build step — pure HTML file openable in browser

## Views to Implement:

### View 1: Login
- Centered card with username + password inputs
- On success: store JWT in localStorage, redirect to dashboard
- On failure: show error message below form
- No access to other views without token

### View 2: Dashboard
- Metric cards (4-5): counts of {{PRIMARY_ENTITY}} by key statuses, overdue count, total
- Recent items table: last 10 {{PRIMARY_ENTITY}} records (ID, key field, status badge, date)
- "Create New" primary action button

### View 3: {{PRIMARY_ENTITY}} List
- Table: ID | Key Fields (2-3) | Status (badge) | Assigned To | Created | Actions
- Colored status badges (map each of {{STATUSES}} to a color)
- Filter row: status dropdown, assignee dropdown, search input
- Click row → navigate to detail view

### View 4: Create {{PRIMARY_ENTITY}} Form
- Field groups with section headings
- Appropriate inputs for each field (text, dropdown, number, date, textarea, file)
- Client-side required-field validation (red border + message)
- On submit: POST to API → on success redirect to detail view

### View 5: {{PRIMARY_ENTITY}} Detail View (most complex)
- **Header**: Primary identifier + status badge + assigned to + days since created
- **Tabs**:
  - Tab A — {{CHILD_ENTITY}} List:
    - Table: Type/Name | Status badge | Key field | Date | Actions (Validate / Reject)
    - Add/Upload button
    - Progress bar (X of Y complete)
    - Reject shows modal for reason input
  - Tab B — AI Actions:
    - 3 cards/buttons: "{{AI_FEATURE_1}}", "{{AI_FEATURE_2}}", "{{AI_FEATURE_3}}"
    - Click → loading spinner → display result in formatted card
    - Results show: score (if applicable), structured data, text content
    - "Copy to clipboard" button on generated content
  - Tab C — Activity Log:
    - Timeline of audit entries (icon + action + user + timestamp)
- **Side Panel / Action Bar**:
  - Assign To: dropdown of users + "Assign" button
  - Change Status: dropdown of valid next statuses + "Update" button

### View 6: Navigation
- Left sidebar: logo placeholder, nav items with icons (Dashboard, List, Create New), role-based visibility
- Top bar: app name, current user (name + role badge), logout button
- Active item highlighted in sidebar

## Technical Implementation:
- Alpine.js `x-data` on `<body>` for global state: {currentView, token, currentUser, data objects}
- Navigation via state change (no actual URL routing needed — just show/hide views)
- All API calls via fetch() with headers: {'Authorization': 'Bearer ' + token, 'Content-Type': 'application/json'}
- Loading states: show spinner SVG during API calls
- Toast notifications: fixed position, auto-dismiss after 3 seconds, color-coded (green=success, red=error)
- On 401 response: clear localStorage, show login view
- Format numbers with locale (commas for thousands)
- Format dates as readable (DD MMM YYYY or relative "2 days ago")
- Tailwind via CDN: <script src="https://cdn.tailwindcss.com"></script>
- Alpine.js via CDN: <script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js"></script>

Generate the COMPLETE index.html file. Fully functional. No placeholders. No "TODO" comments.
Also generate a separate api.js file with reusable fetch helper functions (apiGet, apiPost, apiPut, apiUpload).
```

---

### Prompt 6.3 — AI Service Implementation

**Deliverable:** D7 (part of 18 marks) | **Depends on:** P6.1 (entity structure) | **Feeds into:** nothing (self-contained)

```
Generate the complete services/ai_service.py for "{{APP_NAME}}" in the {{DOMAIN}} domain.

## Setup:
- Package: google-generativeai
- Model: gemini-1.5-flash (fast, free tier)
- Config: reads GEMINI_API_KEY from environment
- Fallback: if key is empty/None, return realistic mock responses

## Implement 3 async functions:

### Function 1: analyze_{{PRIMARY_ENTITY}}(data: dict) → dict
Purpose: {{AI_FEATURE_1}} (analysis/classification/identification)
Input: relevant fields from {{PRIMARY_ENTITY}} + {{CHILD_ENTITY}} records
LLM Prompt: "You are a {{DOMAIN}} specialist. Given the following information about a {{PRIMARY_ENTITY}}: [formatted data]. Perform [specific analysis task]. Return a JSON object with: {findings: [{item, description, priority: high|medium|low}], summary: string, confidence: 0-100}"
Mock response: 3-4 realistic findings based on {{CASE_STUDY}}

### Function 2: generate_content(data: dict) → dict
Purpose: {{AI_FEATURE_2}} (content/communication/recommendation generation)
Input: context about the {{PRIMARY_ENTITY}}, recipient info, situation
LLM Prompt: "You are a professional {{DOMAIN}} expert. Given this context: [formatted data]. Generate [type of content — communication/recommendation/report]. Ensure it is professional, specific, and actionable. Return JSON: {title: string, content: string, key_points: [strings], suggested_actions: [strings]}"
Mock response: Realistic generated content referencing {{CASE_STUDY}}

### Function 3: assess_{{PRIMARY_ENTITY}}(data: dict) → dict
Purpose: {{AI_FEATURE_3}} (assessment/scoring/readiness check)
Input: full {{PRIMARY_ENTITY}} details + status of all {{CHILD_ENTITY}} items
LLM Prompt: "You are a senior {{DOMAIN}} reviewer. Assess the following: [formatted data including completion metrics]. Evaluate readiness/quality/compliance. Return JSON: {score: 0-100, grade: A|B|C|D|F, recommendation: READY|NOT_READY|NEEDS_ATTENTION, summary: string, strengths: [strings], gaps: [strings], next_steps: [strings]}"
Mock response: Score of 68, grade C, "NEEDS_ATTENTION", with realistic gaps from {{CASE_STUDY}}

## Implementation Details:
- Each function: try Gemini → parse JSON → return dict. On error: log error, retry once, then return mock.
- JSON parsing: use json.loads() with fallback regex extraction if LLM returns markdown-wrapped JSON
- Logging: print/log every prompt sent and response received (for audit trail)
- All functions return Python dicts (not strings)
- Temperature: 0.3 (for consistent, factual outputs)
- Include module-level constant MOCK_MODE that is True when API key is missing

Generate complete, working Python code. Include mock responses inline.
```


---

## PHASE 7: Functional Test Scripts (10 min)

### Prompt 7.1 — Test Cases CSV (Reverse-Engineered from Actual Code)

**Deliverable:** D8 (8 marks) | **Depends on:** P6.1 (actual built endpoints) | **Feeds into:** P8.1

💡 **WHY THIS APPROACH:** Generate tests FROM your actual code, not from requirements docs. This guarantees tests reference real endpoint paths, real field names, and real status values — perfect traceability even if you used different AI tools for docs vs code.

**Step 1:** Copy your actual endpoint list (2 min):
- Open your main.py or routers/ files
- Copy all the `@router.get`, `@router.post`, `@router.put` lines
- OR run: `findstr /s "@router" *.py` (Windows) to extract them

**Step 2:** Use this prompt:

```
Generate 40+ functional test cases as CSV for "{{APP_NAME}}" ({{DOMAIN}}).

## MY ACTUAL API ENDPOINTS (copy-pasted from my code):
[PASTE YOUR ACTUAL @router DECORATOR LINES OR ENDPOINT PATHS HERE]
Example:
POST /api/auth/login
GET /api/auth/me
POST /api/applications
GET /api/applications
GET /api/applications/{id}
PUT /api/applications/{id}/assign
PUT /api/applications/{id}/status
...etc

## MY ACTUAL DATABASE TABLES:
[PASTE YOUR TABLE NAMES - just the names from schema.sql or database.py]

## MY ACTUAL STATUS VALUES:
[PASTE the CHECK constraint values from your DDL or the status enum from your code]

## MY ACTUAL USER ROLES:
[PASTE from seed_data.py - the role values]

## CSV Format (header as first row):
TestID,Module,TestType,Priority,Title,Preconditions,Steps,TestData,ExpectedResult,ActualResult,Status

## Generate 40+ test cases covering:
- Positive (10+): Test each endpoint with valid data, happy-path workflow
- Negative (10+): Invalid inputs, auth failures, wrong roles, invalid transitions
- Boundary (5+): Min/max values, length limits, file sizes
- Workflow E2E (5+): Complete flows from creation to closure
- Security (5+): Injection, XSS, token expiry, horizontal access
- AI Validation (5+): Response structure, content quality, edge cases, timeout

## CRITICAL RULES:
- Use MY EXACT endpoint paths (as pasted above) in the Steps column
- Use MY EXACT table/field names in TestData
- Use MY EXACT status values in test scenarios
- This ensures 100% traceability between tests and code
- Leave ActualResult and Status columns empty
- Double-quote fields containing commas

Output as valid CSV.
```

---

## PHASE 8: Traceability Matrix (10 min)

### Prompt 8.1 — Traceability Matrix (Reverse-Engineered from Actual Artifacts)

**Deliverable:** D9 (9 marks) | **Depends on:** Your actual built artifacts | **Feeds into:** P10.1

💡 **WHY THIS APPROACH:** Instead of manually threading IDs between different AI tools, generate the matrix LAST by feeding it your real artifacts. The AI builds consistent cross-references from one unified view. This works perfectly even if docs came from Claude, code from Kiro, and tests from ChatGPT.

**Step 1:** Gather these from your actual project (3 min):
- File list: `dir /s /b *.py` (or just list your backend files)
- Endpoints: grep your @router lines
- Tables: first line of each CREATE TABLE
- Test IDs: TC-001 to TC-0XX from your CSV

**Step 2:** Use this prompt:

```
Generate a traceability matrix CSV for "{{APP_NAME}}" ({{DOMAIN}}).

I'm providing my ACTUAL built artifacts. Build the matrix by reverse-engineering requirements from what exists, then map everything together consistently.

## MY ACTUAL PROJECT FILES:
[PASTE your file list - e.g.:]
backend/main.py
backend/config.py
backend/database.py
backend/models.py
backend/routers/auth.py
backend/routers/applications.py
backend/routers/documents.py
backend/routers/ai_services.py
backend/routers/dashboard.py
backend/services/ai_service.py
backend/middleware/auth.py
backend/seed_data.py
frontend/index.html
frontend/js/api.js

## MY ACTUAL API ENDPOINTS:
[PASTE your endpoint list - e.g.:]
POST /api/auth/login
GET /api/auth/me
POST /api/applications
GET /api/applications
GET /api/applications/{id}
PUT /api/applications/{id}/assign
PUT /api/applications/{id}/status
POST /api/applications/{id}/documents
PUT /api/documents/{id}/validate
PUT /api/documents/{id}/reject
POST /api/applications/{id}/ai/analyze
POST /api/applications/{id}/ai/generate
POST /api/applications/{id}/ai/assess
GET /api/dashboard/stats

## MY ACTUAL DATABASE TABLES:
[PASTE table names - e.g.:]
users, customers, applications, documents, document_types, assignments, reminders, ai_summaries, audit_log

## MY ACTUAL TEST CASE IDs:
[PASTE range from your test CSV - e.g.: TC-001 through TC-042]

## MY AI FEATURES:
1. {{AI_FEATURE_1}} — endpoint: /ai/analyze
2. {{AI_FEATURE_2}} — endpoint: /ai/generate
3. {{AI_FEATURE_3}} — endpoint: /ai/assess

## INSTRUCTIONS:
1. Infer 15 logical requirements (REQ-001 to REQ-015) from what my system does
2. Infer user stories (US-001 to US-015) from the endpoints
3. Infer modules (MOD-01 to MOD-07) from the file/router groupings
4. Infer spec IDs (SPEC-001 to SPEC-014) from the endpoints
5. Map ACTUAL table names, ACTUAL file paths, ACTUAL endpoint paths, ACTUAL test IDs
6. For AI features: mark AIPromptUsed=Yes and describe AIOutputType

## CSV Columns:
RequirementID,RequirementTitle,UserStory,Module,SpecID,DatabaseTables,CodeModules,APIEndpoints,TestCaseIDs,AIPromptUsed,AIOutputType,DemoEvidence

## RULES:
- Use ONLY the file names, table names, and endpoints I provided above — don't invent different ones
- Every requirement must map to at least 1 test case (no orphans)
- Generate internally consistent IDs (REQ/US/MOD/SPEC) that logically align
- DemoEvidence: use format "demo-XX-description.png" (I'll add screenshots later)

Output as valid CSV. Double-quote fields with commas.
```

### Why This Is Better Than Forward-Threading IDs

| Old Approach | New "Reverse-Engineer" Approach |
|-------------|-------------------------------|
| Must carry IDs between 10 prompts across tools | Just paste real artifacts at the end |
| IDs drift if tools use different naming | IDs are built FROM the actual code |
| Breaks if you skip/modify a step | Works regardless of how you built things |
| Requires same AI session for context | Works with any AI tool at the end |
| 10+ minutes of manual copy-paste | 3 min gathering + 5 min generation |

---

## PHASE 9: Code Quality Review Agent (15 min)

### Prompt 9.1 — Code Review Agent

**Deliverable:** D10 (8 marks) | **Depends on:** P6.1 (code to review) | **Feeds into:** nothing (final demo piece)

```
Build a standalone Code Quality Review Agent as a SINGLE Python file (review_agent.py) using FastAPI. This agent reviews the application code built for "{{APP_NAME}}" and produces a SonarQube-style quality assessment.

## What it does:
1. Walks a given project directory, reads all .py files
2. Sends concatenated code to Google Gemini with a quality checklist prompt
3. Parses structured JSON response
4. Displays results in an embedded web UI
5. Stores review history in SQLite

## Endpoints:
- GET / — Serve embedded HTML+Tailwind+Alpine.js UI
- POST /api/review — Accept {"project_path": "/path/to/backend"}, run full review, return results
- GET /api/review/history — List previous review runs

## Quality Checklist (12 criteria, each scored 1-10):
1. **Maintainability** — Can the code be easily modified?
2. **Readability** — Self-documenting? Clear naming? Comments where needed?
3. **Modularity** — Properly separated into files/functions/classes?
4. **Coding Standards** — PEP8, consistent formatting, proper imports?
5. **Naming Conventions** — Descriptive variables, functions, classes?
6. **Code Duplication** — DRY principle? No copy-paste patterns?
7. **Exception Handling** — Errors caught, logged, handled gracefully?
8. **Security** — No hardcoded secrets? Input validated? SQL parameterized?
9. **Configuration** — Settings externalized? No magic numbers?
10. **Database Access** — Connections managed? Queries parameterized? Indexes used?
11. **Test Readiness** — Code structured for testability? Concerns separated?
12. **Spec Traceability** — Can code modules be mapped to requirements/specs?

## LLM Prompt (send with code):
"You are a senior software quality reviewer performing a SonarQube-style code assessment. Review the following Python source code files and evaluate against the 12-point quality checklist provided. Be specific in your findings — reference actual function names, line patterns, and code smells. Return ONLY valid JSON (no markdown): {overall_quality_score: number 0-100, grade: 'A'|'B'|'C'|'D'|'F', checklist_results: [{criterion: string, score: number 1-10, findings: string, severity: 'critical'|'major'|'minor'|'info'}], critical_issues: [string], major_issues: [string], minor_issues: [string], improvement_recommendations: [string], strengths: [string], summary: string}"

## Embedded Frontend UI:
- Input: Project path (text input, default value "../backend")
- Button: "🔍 Run Quality Review" (disabled + spinner while processing)
- Results panel:
  - Score: Large number (72) with color background (green>80, yellow>60, orange>40, red<=40)
  - Grade: Badge (A/B/C/D/F) next to score
  - Checklist: Table with columns: # | Criterion | Score (colored bar 1-10) | Finding | Severity (badge)
  - Issues: Collapsible sections — Critical (red), Major (orange), Minor (yellow)
  - Recommendations: Numbered list with icons
  - Strengths: Green-checked bullet list
  - Summary: Highlighted paragraph box
- History: Table of past reviews (date, path, score, grade) — clickable to show details

## Mock Mode (when no GEMINI_API_KEY):
Return realistic mock scoring ~72/100, Grade B with:
- 1 critical: "Database connections not properly closed in error paths"
- 3 major: "No input validation on [endpoint]", "Hardcoded default values in config", "Inconsistent error response format"
- 5 minor: "Missing docstrings on public functions", "Unused imports in [file]", etc.
- Strengths: "Good modular structure", "Consistent API design pattern", etc.

## Run command:
pip install fastapi uvicorn google-generativeai python-dotenv
uvicorn review_agent:app --port 8001 --reload

Generate the COMPLETE single-file implementation. Full HTML embedded as Python string. Production quality. No placeholders.
```


---

## PHASE 10: Final Polish (10 min)

### Prompt 10.1 — Project README

**Deliverable:** Documentation | **Depends on:** All previous | **Feeds into:** Final submission

```
Generate a professional README.md for "{{APP_NAME}}" — built during an AI-assisted SDLC hackathon.

## Include these sections:

1. **Title** with tech badges (Python, FastAPI, SQLite, AI-powered)
2. **Overview** (3 paragraphs): Problem statement, Solution approach, AI integration highlights
3. **Features** (10+ bullets): List every capability
4. **Tech Stack** table: Layer | Technology | Why
5. **Architecture** (brief 3-sentence summary + "see deliverables/02-architecture/ for diagrams")
6. **Project Structure** (file tree matching actual implementation)
7. **Quick Start**:
   - Prerequisites: Python 3.11+
   - git clone + cd
   - pip install -r backend/requirements.txt
   - cp .env.example .env → add GEMINI_API_KEY (optional — works without it in mock mode)
   - python backend/seed_data.py
   - uvicorn backend.main:app --reload
   - Open frontend/index.html in browser
   - Code review agent: uvicorn review-agent.review_agent:app --port 8001
8. **Demo Credentials** table: Username | Password | Role (5 users)
9. **API Reference** table: Method | Endpoint | Description | Auth
10. **AI Features**: What each does, which model, mock fallback explained
11. **Hackathon Deliverables** table: # | Deliverable | Marks | File/Folder
12. **AI Tools Used**: List every tool used (Kiro, Claude, Gemini, v0.dev, etc.)
13. **Prompt History**: Reference to deliverables/prompt-history.md

Format as polished GitHub-style Markdown.
```

---

### Prompt 10.2 — Prompt History Log (for Jury)

**Deliverable:** Required for evaluation | **Depends on:** All prompts used | **Feeds into:** Jury review

```
Format my hackathon prompt history into a professional document.

[PASTE EVERY PROMPT YOU USED DURING THE HACKATHON — ALL OF THEM]

## Structure the output as:

# Prompt History — {{APP_NAME}}
## AI-Assisted SDLC Hackathon | [Date]

### Summary
| Metric | Value |
|--------|-------|
| Total Prompts Used | [count] |
| AI Tools | [list: Kiro, Claude, ChatGPT, Gemini, v0.dev, etc.] |
| Duration | 3.5 hours |
| Approx. Lines Generated | [estimate] |
| Deliverables Produced | 10/10 |

### Prompt Log

#### Phase 1: Requirements & Analysis
| # | Tool | Purpose | Deliverable |
|---|------|---------|-------------|
| 1 | [tool] | [purpose] | D1, D4 |

**Prompt 1:**
```
[actual prompt text]
```
**Output Summary:** [2 sentences describing what was generated]

---
[Repeat for all prompts]

### AI Impact Assessment
- What worked well: [3 points]
- What could improve: [2 points]
- Time savings estimate: ~20 hours manual equivalent compressed to 3.5 hours
- Key insight: [1 sentence about AI-SDLC integration]
```

---

## EMERGENCY / DEBUG PROMPTS

Use these when things break. They are self-contained (no dependencies).

### 🔴 Backend Won't Start

```
My FastAPI application fails to start. Fix it.

ERROR:
[PASTE THE FULL ERROR TRACEBACK]

FILES INVOLVED:
[PASTE main.py OR the file mentioned in the error]

Provide the COMPLETE corrected file. Explain what was wrong in one sentence.
```

### 🔴 CORS / Frontend Can't Connect

```
Frontend at file:// or localhost:5500 cannot reach FastAPI at localhost:8000.
Browser console shows: [PASTE CORS ERROR]

Current main.py CORS setup:
[PASTE THE app.add_middleware(CORSMiddleware, ...) BLOCK]

Frontend fetch example:
[PASTE A FETCH CALL]

Fix: show corrected CORS config AND corrected fetch call.
```

### 🔴 Database Error

```
SQLite error when running the app:
[PASTE ERROR]

Schema DDL:
[PASTE THE RELEVANT CREATE TABLE]

Code causing error:
[PASTE THE FUNCTION/QUERY]

Fix the SQL issue. Show corrected code.
```

### 🔴 LLM API Not Working — Need Mock Responses

```
Google Gemini API is failing (quota/key issue). I need realistic MOCK RESPONSES hardcoded as Python dicts for:

1. {{AI_FEATURE_1}} — analysis result for this scenario: {{CASE_STUDY}}
2. {{AI_FEATURE_2}} — generated content (professional communication/recommendation) for the same scenario
3. {{AI_FEATURE_3}} — assessment with score, grade, summary for the same scenario

Return 3 Python dict literals I can paste directly into ai_service.py as MOCK_RESPONSES = {...}
Make them realistic, detailed, and domain-appropriate for {{DOMAIN}}.
```

### 🔴 Frontend Display Issues

```
The frontend loads but [describe issue: blank page / data not showing / buttons not working].

Browser console errors:
[PASTE CONSOLE ERRORS]

Relevant HTML/JS section:
[PASTE THE PROBLEMATIC SECTION]

Alpine.js data/state:
[PASTE x-data DEFINITION]

Fix the frontend issue. Show corrected code section.
```

---

## EXECUTION CHECKLIST

```
□ 0:00 — Read use case. Fill placeholder table. (5 min)
□ 0:05 — START Prompt 6.1 (backend) in Window 2 immediately
□ 0:05 — Run Prompt 1.1 (requirements) in Window 1
□ 0:15 — Run Prompt 1.2 (SSD) with P1.1 output
□ 0:20 — D1 + D4 saved ✓
□ 0:20 — Run Prompt 2.1 (database) 
□ 0:35 — D3 saved ✓. Copy DDL for P6.1 if not already started with it.
□ 0:35 — Run Prompt 3.1 (architecture) — independent, fast
□ 0:45 — Run Prompt 5.1 (specs) using P1.2 + P2.1 outputs
□ 0:50 — D2 saved ✓
□ 0:55 — Run Prompt 4.1 (wireframes) in v0.dev — screenshot results
□ 1:00 — D5 + D6 saved ✓
□ 1:05 — Backend from P6.1 should be ready. Review, fix errors, test.
□ 1:30 — Backend running. Test with curl/browser.
□ 1:30 — Run Prompt 6.2 (frontend)
□ 2:00 — Frontend connected. Test E2E flow.
□ 2:15 — Run Prompt 6.3 if AI service needs improvement
□ 2:30 — Verify: create → add items → AI features → status change works
□ 2:45 — D7 working ✓
□ 2:45 — GATHER ACTUALS: Copy file list + endpoints + tables from your code (3 min)
□ 2:48 — Run Prompt 7.1 (tests from ACTUAL endpoints) — generates accurate CSV
□ 2:55 — Run Prompt 8.1 (traceability from ACTUAL artifacts) — perfect matrix
□ 3:05 — D8 + D9 saved ✓ (guaranteed accurate because built from real code)
□ 3:05 — Run Prompt 9.1 (code review agent)
□ 3:20 — Agent running, review own code for demo ✓. D10 done.
□ 3:20 — Run Prompt 10.1 (README)
□ 3:25 — Compile prompt history (P10.2)
□ 3:30 — ALL 10 DELIVERABLES COMPLETE 🎉
```

---

## PRO TIPS

1. **Start P6.1 at minute 5** — It generates the most code. Let it cook while you do docs.
2. **SQLite = zero setup** — `import sqlite3` is all you need. No Docker, no servers.
3. **Mock LLM always** — Even with a working API key, keep mocks. If quota runs out mid-demo, you survive.
4. **Screenshots ARE wireframes** — Your working app screenshots serve double-duty for D5.
5. **Review Agent on YOUR code** — The ultimate demo moment. Shows meta-level SDLC thinking.
6. **Copy every prompt as you go** — Jury scores prompt history. Don't reconstruct later.
7. **Complete > Perfect** — A basic deliverable (partial marks) always beats a missing one (0 marks).
8. **Same AI session** — Keep prompts in one conversation where context builds (especially P6.1 → P6.2 → P6.3).
9. **v0.dev for instant UI** — Paste prompt 4.1, get production React in 30 seconds. Screenshot it.
10. **If stuck > 10 min on one thing** — Move on. Come back with a fresh debug prompt later.
