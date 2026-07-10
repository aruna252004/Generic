# AI Hackathon — Generic Prompt Playbook (Any BFSI Use Case)

## How to Use This Document

This playbook contains **template prompts** with placeholders. On hackathon day:
1. Read the use case provided
2. Fill in the `{{PLACEHOLDER}}` values
3. Copy-paste into your AI tool
4. Generate deliverables

### Placeholders to Fill First (spend 5 min on this)

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{{APP_NAME}}` | Name of the application | Loan Document Tracker |
| `{{DOMAIN}}` | Banking sub-domain | Retail Banking / Insurance / Payments |
| `{{PROBLEM_STATEMENT}}` | 1-2 sentence problem | Help loan officers track document collection |
| `{{CASE_STUDY}}` | The provided case study text | Customer Rajesh applies for Home Loan... |
| `{{PERSONAS}}` | Key user roles (3-5) | Loan Officer, Reviewer, Customer |
| `{{KEY_ENTITIES}}` | Main data objects (4-6) | Applications, Documents, Customers, Assignments |
| `{{KEY_WORKFLOWS}}` | Main process flows (3-5) | Intake → Validate → Assign → Review |
| `{{AI_FEATURES}}` | Where LLM is used (2-3) | Auto-classification, Summary generation, Reminder drafting |
| `{{TECH_STACK}}` | Your chosen tech | FastAPI + SQLite + HTML/Tailwind + Gemini |

---

## PHASE 1: Requirements & Story Decomposition (20 min)

### Prompt 1.1 — Functional Requirements Document

```
You are a Senior Business Analyst in {{DOMAIN}}. Generate a comprehensive Functional Requirements Document for "{{APP_NAME}}."

## Context
{{PROBLEM_STATEMENT}}

## Case Study
{{CASE_STUDY}}

## Generate the following sections:

### 1. Personas (minimum 5)
- {{PERSONAS}} (expand with names, goals, pain points for each)
- For each persona: Name, Role, Goals (3+), Pain Points (2+)

### 2. User Stories (minimum 15)
Format each as:
- ID (US-001), Title
- As a [persona], I want [action], So that [benefit]
- Acceptance Criteria (Given/When/Then)
- Priority (Must/Should/Could)
- Business Rules referenced

### 3. Business Rules (minimum 10)
Cover:
- Data validation rules
- Workflow/state transition rules
- SLA and escalation rules
- Business logic rules specific to {{DOMAIN}}
- Access control rules

### 4. Non-Functional Requirements
- Performance (response times, concurrent users)
- Security (authentication, authorization, encryption, audit)
- Availability and reliability
- Usability (responsive, accessible)
- Scalability

### 5. User Journeys (3 complete flows)
- Happy path (end-to-end success)
- Exception path (error/rejection → recovery)
- Escalation path (SLA breach → resolution)

### 6. Screen-Level Requirements
For each screen: purpose, key fields, actions, validations, navigation
Identify 6-8 screens needed for the application.

### 7. Assumptions & Constraints
- 5+ assumptions
- 5+ constraints (technology, time, scope)

Format as professional Markdown with headings, tables, and structured content.
```

### Prompt 1.2 — Story-to-Spec Decomposition (SSD)

```
You are a Technical Product Owner. Using the following requirements [PASTE OUTPUT FROM PROMPT 1.1], decompose them into implementation-ready specification units.

## Generate:

### 1. Module Breakdown
Identify 5-7 logical modules for {{APP_NAME}}. Format:
- MOD-01: [Module Name] — [Brief description]
- MOD-02: ...

### 2. Epic-to-Story Mapping Table
| Epic ID | Epic Name | Module | User Stories |
|---------|-----------|--------|--------------|

### 3. Workflow Definitions
For each module:
- Trigger event
- Process steps (numbered, 4-8 steps)
- Decision points (if/else branches)
- Output/result
- Error handling

### 4. Business Rules Registry
| Rule ID | Rule Name | Module | Condition | Action | Priority |
|---------|-----------|--------|-----------|--------|----------|

### 5. Validation Rules Registry
| Val ID | Field/Entity | Rule | Error Message | Severity |
|--------|-------------|------|---------------|----------|

### 6. Implementation-Ready Spec Units
For each user story:
- Spec Unit ID (SU-XXX)
- Parent Story (US-XXX)
- Component (Frontend/Backend/Database/AI)
- Description (1-2 sentences)
- Input/Output
- Dependencies
- Complexity (S/M/L)

Format as Markdown with tables.
```


---

## PHASE 2: Database Design (20 min)

### Prompt 2.1 — Database Schema + ER Diagram + Data Dictionary

```
You are a Database Architect for a {{DOMAIN}} application. Design a complete relational database for "{{APP_NAME}}."

## Requirements Summary
{{PROBLEM_STATEMENT}}

Key entities to model: {{KEY_ENTITIES}}
Key workflows: {{KEY_WORKFLOWS}}

## Deliver ALL of the following:

### 1. Logical Data Model
List all entities with their attributes and relationships in plain English.
Minimum 8-10 tables covering:
- Core business entities (from {{KEY_ENTITIES}})
- User/role management
- Workflow state tracking
- AI-generated content storage
- Audit trail

### 2. Physical Database Schema (SQLite-compatible DDL)
Generate CREATE TABLE statements with:
- Primary keys (INTEGER PRIMARY KEY AUTOINCREMENT)
- Foreign keys with ON DELETE/UPDATE actions
- NOT NULL constraints where appropriate
- DEFAULT values for status and timestamp fields
- CHECK constraints for enum/status fields
- Indexes for frequently queried columns
- created_at/updated_at TIMESTAMP on all tables

### 3. ER Diagram in Mermaid syntax
```mermaid
erDiagram
    [Generate complete ER diagram with all tables and relationships]
```

### 4. Sample Data
INSERT statements for:
- At least 3 users with different roles
- Reference/lookup data
- 5+ records for the main business entity in various statuses
- Associated child records showing various states
- Sample data matching the provided case study: {{CASE_STUDY}}

### 5. Data Dictionary
| Table | Column | Type | Nullable | Default | Description |
|-------|--------|------|----------|---------|-------------|

### 6. Status Enums
Define all valid status values for each status field in the schema.
Show allowed transitions (state machine).

Format as professional Markdown.
```

---

## PHASE 3: Architecture Diagrams (15 min)

### Prompt 3.1 — Architecture Diagrams

```
You are a Solutions Architect. Generate architecture diagrams for "{{APP_NAME}}" — a {{DOMAIN}} application.

## Tech Stack:
{{TECH_STACK}}
(Example: Frontend: HTML5+Tailwind+Alpine.js | Backend: Python FastAPI | DB: SQLite | AI: Google Gemini API | Auth: JWT)

## Generate 5 diagrams in PlantUML AND Mermaid syntax:

### 1. Logical Architecture Diagram
Layers: Presentation → API/Business Logic → Data Access → Database
Cross-cutting: Authentication, Logging/Audit, AI Services

### 2. Technical Architecture Diagram
Show actual technology at each layer. Include:
- Client (browser technology)
- API framework
- Database engine
- External AI/LLM service
- Auth mechanism

### 3. Data Flow Diagram
Show complete flow for 3-4 key operations:
- Primary entity creation
- Key business process (the main workflow)
- AI-assisted feature invocation
- Reporting/summary generation

### 4. Integration Architecture
Show how the app integrates with:
- LLM API (request/response, prompt templates)
- File/document storage
- Notification/communication service (even if mocked)

### 5. Security Architecture
- Authentication flow (login → token → protected routes)
- Role-based access matrix (show which roles access what)
- Data protection (encryption, PII handling)
- Audit logging points

Provide PlantUML (@startuml/@enduml) and Mermaid versions for Markdown rendering.
```

---

## PHASE 4: Wireframes (10 min)

### Prompt 4.1 — UI Design (for v0.dev / Lovable / Bolt.new)

```
Build a professional {{DOMAIN}} application UI for "{{APP_NAME}}". Use React + Tailwind CSS. Design should look like a modern fintech/banking internal tool (clean, professional, blue/gray color scheme).

## Application Context
{{PROBLEM_STATEMENT}}
Key personas: {{PERSONAS}}

## Screens needed (6-8 screens):

### 1. Dashboard / Home
- Summary metric cards (4-5 key KPIs relevant to the use case)
- Recent activity table with status badges
- Quick action buttons for common tasks

### 2. Primary Entity List View
- Data table with key columns + status badges
- Filters and search bar
- Color-coded status (green=complete, yellow=pending, red=critical, blue=in-progress)
- Click-to-detail navigation

### 3. Create/Intake Form
- Logical field groupings with section headers
- Appropriate input types (text, select, date, file upload, number with currency)
- Validation indicators
- Submit with confirmation

### 4. Detail/360-View
- Entity header with key info + status badge
- Tabbed content (Details | Documents/Items | AI Actions | Activity Log)
- Action sidebar (status change, assignment, quick actions)
- Progress indicators where applicable

### 5. Workflow/Tracking View
- Kanban board OR pipeline view showing items by status
- Cards with: key identifier, assignee, age/days, priority indicator
- Drag-drop or button-based status transitions
- Filter by assignee, status, priority

### 6. AI-Assisted Feature Screen
- Action buttons to invoke AI features ({{AI_FEATURES}})
- Loading state with skeleton/spinner
- Results display (cards, formatted text, scores)
- Edit/refine capability for AI-generated content
- Send/apply action button

### 7. Reporting/Summary View
- Visual score or assessment display (circular gauge, progress bars)
- AI-generated narrative summary
- Checklist with pass/fail/pending indicators
- Recommendation section with clear call-to-action

Generate complete React components with Tailwind styling. Make it look production-ready.
```


---

## PHASE 5: SPECS / DSL in Markdown or YAML (folded into Phase 2)

### Prompt 5.1 — Structured SPECS

```
You are a Specification Engineer. Generate structured YAML specifications for "{{APP_NAME}}."

## Generate specs for each API endpoint and screen:

### API Spec Format:
spec_id: SPEC-XXX
title: [Name]
module: [Module]
type: api
endpoint:
  method: POST|GET|PUT|DELETE
  path: /api/v1/...
  auth_required: true
  roles: [list of roles]
request:
  body:
    field_name:
      type: string|integer|enum|date|file
      required: true|false
      validation: [rules]
      description: "..."
response:
  success: {status: 200, body: {...}}
  errors: [{status: 400, message: "..."}]

### Screen Spec Format:
spec_id: SPEC-XXX
title: [Name]
type: screen
screen:
  route: /path
  layout: form|table|dashboard|kanban
  access_roles: [...]
  sections:
    - name: "Section"
      fields:
        - name: field_name
          label: "Label"
          type: text|select|date|file
          required: true
          validation: [{rule, value, message}]

## Generate specs for these endpoint categories:
1. Authentication (login, current user)
2. CRUD for primary entity (create, list with filters, get by id, update)
3. Workflow actions (status change, assignment)
4. Document/item management (upload, validate, reject)
5. AI-powered features (2-3 endpoints for {{AI_FEATURES}})
6. Dashboard/reporting (stats, metrics)

Total: 10-14 endpoint specs + 6-8 screen specs.

## Also generate the project file tree:
```
{{APP_NAME}}/
├── backend/
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── models.py (Pydantic schemas)
│   ├── routers/ (one per module)
│   ├── services/ (business logic + AI)
│   ├── middleware/ (auth)
│   └── seed_data.py
├── frontend/
│   ├── index.html
│   └── js/api.js
├── database/
│   ├── schema.sql
│   └── seed.sql
├── requirements.txt
├── README.md
└── .env.example
```

Format as clean YAML within Markdown.
```

---

## PHASE 6: Working Software — THE BIG ONE (100 min)

### Prompt 6.1 — Backend: FastAPI Application

```
Build a complete Python FastAPI backend for "{{APP_NAME}}" — a {{DOMAIN}} application.

## Context
{{PROBLEM_STATEMENT}}
Case study: {{CASE_STUDY}}

## Tech Stack:
- Python 3.11+ with FastAPI
- SQLite via sqlite3 (no ORM — keep it simple and fast)
- Pydantic v2 for request/response schemas
- JWT authentication (python-jose + passlib)
- Google Gemini API (google-generativeai) for AI features
- CORS enabled for frontend at any origin

## Database Schema:
[PASTE YOUR DDL FROM PROMPT 2.1 OUTPUT HERE]

## Implement these endpoint groups:

### 1. Auth (2 endpoints)
- POST /api/auth/login — username/password → JWT token
- GET /api/auth/me — token → current user info

### 2. Primary Entity CRUD (5-6 endpoints)
- POST /api/{{primary_entity}} — Create
- GET /api/{{primary_entity}} — List with query filters (status, assignee, type)
- GET /api/{{primary_entity}}/{id} — Get with related records
- PUT /api/{{primary_entity}}/{id} — Update
- PUT /api/{{primary_entity}}/{id}/assign — Assign owner
- PUT /api/{{primary_entity}}/{id}/status — Change status (validate transitions)

### 3. Child/Related Entity Management (3-4 endpoints)
- POST /api/{{primary_entity}}/{id}/{{child_entity}} — Add/upload
- PUT /api/{{child_entity}}/{child_id}/validate — Approve
- PUT /api/{{child_entity}}/{child_id}/reject — Reject with reason
- GET /api/{{primary_entity}}/{id}/{{child_entity}}/checklist — Required vs actual

### 4. AI Services (3 endpoints for {{AI_FEATURES}})
- POST /api/{{primary_entity}}/{id}/ai/analyze — AI analysis/classification
- POST /api/{{primary_entity}}/{id}/ai/generate — AI content generation (reminder, summary, recommendation)
- POST /api/{{primary_entity}}/{id}/ai/assess — AI assessment/scoring

### 5. Dashboard (1-2 endpoints)
- GET /api/dashboard/stats — Counts by status, overdue items, recent activity

## Implementation Requirements:
1. Proper HTTP status codes and error responses ({detail: "message"})
2. JWT middleware protecting all routes except login
3. Role-based access control (define 4-5 roles appropriate for {{DOMAIN}})
4. Audit log entry for every state-changing operation
5. Well-crafted LLM prompts specific to {{DOMAIN}} context
6. seed_data.py that populates:
   - 5 users (one per role, password: "password123")
   - Reference/lookup data
   - 5+ main entity records in various statuses (include case study data)
   - Related child records in mixed states
7. requirements.txt with pinned versions
8. .env.example with GEMINI_API_KEY=your_key_here
9. Graceful fallback: if no API key, return realistic MOCK responses
10. File upload support (save to ./uploads/ directory)

## File Structure:
- main.py (app init, CORS, router includes, startup event to init DB)
- config.py (load .env settings)
- database.py (get_connection, init_db from schema SQL)
- models.py (all Pydantic request/response models)
- routers/auth.py
- routers/{{primary_entity}}.py
- routers/{{child_entity}}.py
- routers/ai_services.py
- routers/dashboard.py
- services/ai_service.py (Gemini + mock fallback)
- middleware/auth.py (get_current_user dependency)
- seed_data.py

Generate COMPLETE code for every file. No placeholders, no "...", no TODO comments. Full working implementation.
```

### Prompt 6.2 — Frontend: HTML + Tailwind + Alpine.js

```
Build a complete single-page frontend for "{{APP_NAME}}" using HTML5, Tailwind CSS (CDN), and Alpine.js (CDN).

## Context
{{PROBLEM_STATEMENT}}
Personas: {{PERSONAS}}

## Requirements:
- Single index.html with all views managed by Alpine.js state
- Professional {{DOMAIN}} UI (blue/slate colors, clean typography, proper spacing)
- Responsive (desktop + tablet)
- Connects to backend at http://localhost:8000/api/

## Views to implement:

### 1. Login
- Clean centered form (username + password)
- Store JWT in localStorage
- Show error message on failure
- Redirect to dashboard on success

### 2. Dashboard
- 4-5 metric cards with icons (totals, by-status counts, overdue count)
- Recent items table (last 10) with status badges
- "Create New" primary action button

### 3. List View
- Data table: ID | Key Field 1 | Key Field 2 | Status | Assigned | Date | Actions
- Color-coded status badges
- Filter row (status dropdown, assignee dropdown, search text)
- Row click → detail view

### 4. Create Form
- Grouped fields with section headers
- Appropriate inputs (text, select, number with ₹ prefix, date, file)
- Client-side validation (required fields, formats)
- Submit → API call → redirect to detail

### 5. Detail View (the most complex screen)
- Header bar: primary identifier + status badge + assigned to
- Tabs:
  - Tab 1: Related items/documents (table with status, actions: upload/validate/reject)
  - Tab 2: AI Actions (buttons for each of {{AI_FEATURES}}, shows results in cards)
  - Tab 3: Activity/Audit log (timeline of events)
- Side panel: Assign dropdown, Status change dropdown, action buttons
- Progress indicator (X of Y items complete)

### 6. Navigation
- Left sidebar: icon + label links (Dashboard, List, Create New)
- Top bar: app name, current user display, role badge, logout button
- Active page highlight in sidebar

## Technical Implementation:
- Alpine.js x-data on body for global state (currentView, token, user, data)
- Separate function per API call using fetch + Authorization header
- Loading spinners (SVG animate) during API calls
- Toast notifications (fixed bottom-right, auto-dismiss 3s)
- 401 response → clear token → show login
- Tailwind via CDN, Alpine.js via CDN, Heroicons inline SVGs
- Format currency as ₹ with comma separators
- Dates formatted as DD-MMM-YYYY

Generate COMPLETE index.html — fully functional, production-quality. No placeholders.
Also generate api.js with all API helper functions.
```


### Prompt 6.3 — AI Service (LLM Integration)

```
Generate the complete ai_service.py for "{{APP_NAME}}". This uses Google Gemini API for AI-powered features.

## Setup:
- Package: google-generativeai
- Model: gemini-1.5-flash
- Fallback: realistic mock responses when no API key

## AI Features to implement:

### Feature 1: {{AI_FEATURE_1_NAME}} (Analysis/Classification)
Input: [describe input data from your use case]
Purpose: [what this AI feature does]
Prompt template: "You are a {{DOMAIN}} specialist. Given [input description], analyze and provide [expected output]. Return JSON with: {field1: ..., field2: [...], field3: ...}"

### Feature 2: {{AI_FEATURE_2_NAME}} (Content Generation)
Input: [describe input data]
Purpose: [generate communication, recommendation, etc.]
Prompt template: "You are a professional {{DOMAIN}} expert. Given [context], generate [type of content]. Ensure it is: professional, specific to the case, actionable. Return JSON with: {subject: ..., body: ..., tone: ...}"

### Feature 3: {{AI_FEATURE_3_NAME}} (Assessment/Scoring)
Input: [describe input data — entity details, related items, statuses]
Purpose: [assess readiness, risk, quality, etc.]
Prompt template: "You are a senior {{DOMAIN}} reviewer. Assess: [what to assess]. Return JSON with: {score: 0-100, recommendation: READY|NOT_READY|NEEDS_ATTENTION, summary: ..., risk_factors: [...], next_steps: [...]}"

## Implementation Requirements:
- Each function: async, handles errors, retries once on failure
- Log all prompts and responses (for audit trail)
- Parse LLM JSON response safely (handle malformed JSON)
- Return Python dicts
- Mock responses that look realistic for demo scenarios
- Mock responses should reference the case study data: {{CASE_STUDY}}
```

---

## PHASE 7: Test Scripts (10 min)

### Prompt 7.1 — Functional Test Cases CSV

```
Generate a comprehensive CSV of functional test cases for "{{APP_NAME}}" — a {{DOMAIN}} application.

## Application Modules:
- Authentication & Authorization
- {{MODULE_1}} (primary entity management)
- {{MODULE_2}} (child entity / document management)
- {{MODULE_3}} (AI-powered features)
- Dashboard & Reporting

## CSV Format (header row first):
TestID,Module,TestType,Priority,Title,Preconditions,Steps,TestData,ExpectedResult,ActualResult,Status

## Generate 40+ test cases covering:

### Positive Tests (10+):
- Successful authentication
- CRUD operations on primary entity (create, read, update)
- Child entity operations (add, validate, reject)
- Workflow transitions (each valid transition)
- AI feature invocations (each feature with valid input)
- Dashboard data accuracy
- Assignment operations
- Search and filter functionality

### Negative Tests (10+):
- Invalid credentials
- Missing required fields on create
- Invalid data types/formats
- Invalid file types or oversized uploads
- Invalid state transitions
- Unauthorized access (no token)
- Forbidden access (wrong role)
- Duplicate record creation
- Operations on non-existent IDs
- Required fields on reject/update operations

### Boundary Tests (5+):
- Minimum and maximum values for numeric fields
- Empty strings vs null
- Maximum length strings
- File size at exact limit
- Date boundaries (past dates, future dates)

### Workflow/Integration Tests (5+):
- Complete happy-path end-to-end
- Error recovery flow (reject → fix → re-submit)
- SLA/escalation trigger scenario
- Reassignment flow
- Closure/completion flow

### Security Tests (5+):
- SQL injection attempts
- XSS in text fields
- Token expiry handling
- Horizontal access (accessing another user's data)
- Privilege escalation attempt

### AI Output Validation Tests (5+):
- AI returns valid JSON structure
- AI response contains contextually correct content
- AI handles edge cases (empty input, minimal data)
- AI response time within acceptable limit
- AI scoring within defined range

Output as valid CSV. Double-quote fields containing commas. Leave ActualResult and Status columns empty (to be filled during testing).
```

---

## PHASE 8: Traceability Matrix (10 min)

### Prompt 8.1 — Traceability Matrix CSV

```
Generate a Traceability Matrix in CSV format for "{{APP_NAME}}."

## CSV Columns:
RequirementID,UserStory,Module,SpecID,DatabaseTable,CodeModule,APIEndpoint,TestCaseIDs,AIPromptUsed,AIOutput,DemoEvidence

## Requirements to trace (generate 15+ rows):

Map every major requirement of the application end-to-end. Requirements should cover:
1. Primary entity creation and management
2. Child entity / document handling
3. AI-powered feature #1 ({{AI_FEATURE_1_NAME}})
4. AI-powered feature #2 ({{AI_FEATURE_2_NAME}})
5. AI-powered feature #3 ({{AI_FEATURE_3_NAME}})
6. Assignment and ownership
7. Workflow/status management
8. Authentication and authorization
9. Dashboard and reporting
10. Audit trail
11. Validation and rejection flows
12. SLA/time-based monitoring
13. Multi-type/category support
14. Search and filtering
15. Data security and PII protection

## For each row:
- RequirementID: REQ-001, REQ-002, ...
- UserStory: US-XXX (from requirements doc)
- Module: MOD-XX: Module Name
- SpecID: SPEC-XXX (from YAML specs)
- DatabaseTable: actual table name(s) from schema
- CodeModule: actual file path (e.g., routers/xxx.py, services/xxx.py)
- APIEndpoint: actual endpoint (e.g., POST /api/xxx)
- TestCaseIDs: comma-separated test IDs (e.g., TC-001,TC-005,TC-022)
- AIPromptUsed: "Yes - [prompt name]" or "N/A"
- AIOutput: brief description of AI output or "N/A"
- DemoEvidence: screenshot/recording reference

Ensure:
- No orphan requirements (every REQ has at least 1 test)
- No untested AI features
- Cross-module traceability is visible

Output as valid CSV.
```


---

## PHASE 9: Code Quality Review Agent (15 min)

### Prompt 9.1 — Code Review Agent

```
Build a standalone Code Quality Review Agent as a single-file FastAPI application (review_agent.py). This agent reviews Python source code against a quality checklist and produces SonarQube-style findings.

## What it does:
- Reads all .py files from a given project directory
- Sends code to Google Gemini (or returns mock analysis) with a structured quality checklist
- Displays results in a web UI

## Endpoints:
- GET / — Serve embedded HTML UI
- POST /api/review — Accept {"project_path": "..."}, analyze code, return structured results
- GET /api/review/latest — Return most recent stored review

## Quality Checklist (12 criteria, each scored 1-10):
1. Maintainability
2. Readability
3. Modularity
4. Coding Standards (PEP8)
5. Naming Conventions
6. Code Duplication (DRY)
7. Exception Handling
8. Security
9. Configuration Handling
10. Database Access Quality
11. Test Readiness
12. Traceability to Specifications

## LLM Prompt:
"You are a senior code quality reviewer. Perform a SonarQube-style assessment of the following Python files. Evaluate each against the 12-point checklist. Return valid JSON:
{
  overall_quality_score: 0-100,
  grade: A|B|C|D|F,
  checklist_results: [{criterion, score: 1-10, findings, severity: critical|major|minor|info}],
  critical_issues: [strings],
  major_issues: [strings],
  minor_issues: [strings],
  improvement_recommendations: [strings],
  strengths: [strings],
  summary: string
}"

## Frontend (embedded in Python as HTML string):
- Tailwind CSS + Alpine.js via CDN
- Input: project path text field (default: ../backend)
- "Run Review" button with loading spinner
- Results:
  - Large score number with color (green >80, yellow >60, orange >40, red <=40)
  - Grade badge
  - Checklist table (criterion | score bar | findings | severity badge)
  - Collapsible sections: Critical Issues, Major Issues, Minor Issues
  - Recommendations list
  - Strengths list
  - Summary in a highlighted box
- Review history table at bottom

## Mock mode (no API key):
Return realistic review scoring ~72/100 (Grade B) with:
- 1 critical issue
- 3 major issues
- 5 minor issues
- Specific, realistic findings (not generic text)

## Run with:
pip install fastapi uvicorn google-generativeai python-dotenv
uvicorn review_agent:app --port 8001

Generate the COMPLETE single-file implementation. Production quality, no placeholders.
```

---

## PHASE 10: Final Polish (10 min)

### Prompt 10.1 — Project README

```
Generate a professional README.md for "{{APP_NAME}}" — built during an AI-assisted SDLC hackathon (AI Friday ChennAI, July 2026).

Include:
1. Title with badge-style indicators (tech stack, status)
2. Overview (2-3 paragraphs: problem, solution, AI integration)
3. Features (10+ bullet points)
4. Tech Stack table (Layer | Technology | Purpose)
5. Architecture overview (brief + reference to diagram file)
6. Project structure (file tree)
7. Setup Instructions:
   - Prerequisites
   - Install dependencies
   - Configure environment (.env)
   - Initialize database
   - Run application
   - Access URLs (backend: 8000, frontend: file://, review agent: 8001)
8. Demo Credentials table (username | password | role)
9. API Endpoints table (Method | Path | Description | Auth Required)
10. AI Features section (what each does, which model, fallback behavior)
11. Deliverables list (all 10 hackathon deliverables with file locations)
12. Tools Used section (AI tools used during development)
13. Screenshots section (placeholder references)
```

### Prompt 10.2 — Prompt History Document

```
Format my hackathon prompt history into a professional document for jury evaluation.

## Structure:
# Prompt History — {{APP_NAME}}
## Event: AI Friday ChennAI — July 2026

## Summary Table
| Metric | Value |
|--------|-------|
| Total Prompts | X |
| AI Tools Used | [list] |
| Duration | 3.5 hours |
| Lines Generated | ~X |
| Deliverables | 10/10 |

## Detailed Prompt Log
For each prompt used:
### Prompt #N
- **Tool:** [which AI tool]
- **Phase:** [Requirements/Design/Development/Testing/Documentation]
- **Purpose:** [1-line what it was for]
- **Prompt:** [the actual prompt text]
- **Output Summary:** [1-2 line summary of result]
- **Deliverable:** [which of the 10 deliverables]
- **Time:** [approximate time spent]

## AI Impact Assessment
- Deliverables fully AI-assisted: 10/10
- Estimated time saved: ~20 hours manual effort
- Key AI contributions: [top 5]
- Quality improvements: [list]

[PASTE YOUR ACTUAL PROMPTS AND I WILL FORMAT THEM]
```

---

## BONUS: Emergency Fix Prompts

### Fix: API Startup Error
```
My FastAPI app fails to start with this error:
[PASTE ERROR]

File structure: [PASTE]
Relevant code: [PASTE]

Fix the error. Provide complete corrected file(s). Explain what was wrong.
```

### Fix: CORS / Frontend-Backend Connection
```
Frontend cannot reach backend. CORS error in browser console:
[PASTE ERROR]

Backend CORS config: [PASTE main.py CORS section]
Frontend fetch code: [PASTE]

Fix all CORS and connectivity issues. Show corrected code.
```

### Fix: LLM Integration Failure
```
Google Gemini API call is failing with: [PASTE ERROR]

Current code: [PASTE ai_service.py]

Options:
1. Fix the API call if it's a code issue
2. If it's an auth/quota issue, provide complete mock responses that look realistic for this use case: {{CASE_STUDY}}

Provide the fix or complete mock implementation.
```

### Fix: Database Error
```
Getting SQLite error: [PASTE ERROR]

Schema: [PASTE schema.sql or relevant DDL]
Code causing error: [PASTE]

Fix the SQL/database issue. Show corrected code.
```

---

## Quick Reference: Filling Placeholders

When you get the use case on hackathon day, spend 5 minutes filling this table:

```
APP_NAME = ________________________________
DOMAIN = ________________________________
PROBLEM_STATEMENT = ________________________________
          ________________________________
CASE_STUDY = ________________________________
          ________________________________
          ________________________________
PERSONAS = ________________________________
KEY_ENTITIES = ________________________________
KEY_WORKFLOWS = ________________________________
AI_FEATURES = ________________________________
AI_FEATURE_1_NAME = ________________ (analysis/classification type)
AI_FEATURE_2_NAME = ________________ (content generation type)
AI_FEATURE_3_NAME = ________________ (assessment/scoring type)
TECH_STACK = FastAPI + SQLite + HTML/Tailwind/Alpine.js + Gemini
```

Then search-replace all `{{...}}` in this document and you're ready to go.

---

## Execution Checklist

- [ ] **0:00** — Read use case, fill placeholder table (5 min)
- [ ] **0:05** — Start Prompt 6.1 (backend) in one AI tool window
- [ ] **0:05** — Simultaneously run Prompt 1.1 (requirements) in another window
- [ ] **0:20** — D1 + D4 generated ✓
- [ ] **0:40** — D3 (Database) + D6 (Specs) generated ✓
- [ ] **0:55** — D2 (Architecture) generated ✓
- [ ] **1:05** — D5 (Wireframes) from v0.dev ✓
- [ ] **1:05** — Backend code from Prompt 6.1 ready — fix any issues
- [ ] **1:30** — Backend API running and tested
- [ ] **2:00** — Frontend connected (Prompt 6.2 output)
- [ ] **2:30** — AI features working or mocked
- [ ] **2:45** — End-to-end demo flow works ✓
- [ ] **3:05** — D8 (Tests) + D9 (Traceability) CSVs generated ✓
- [ ] **3:20** — D10 (Code Review Agent) running ✓
- [ ] **3:30** — README + Prompt History compiled ✓
- [ ] **3:30** — DONE 🎉

---

## Pro Tips

1. **Parallel execution** — Run code generation prompts while working on docs
2. **SQLite = zero setup** — `import sqlite3`, no server needed
3. **Mock LLM responses** — If API key fails, hardcoded responses still demonstrate architecture
4. **Screenshots = wireframes** — Working app screenshots serve double duty for D5
5. **Code Review Agent on YOUR code** — The killer demo moment
6. **Save every prompt** — Jury explicitly evaluates prompt history
7. **Complete > Perfect** — A basic deliverable beats a missing one (0 marks)
8. **Same session context** — Use same AI chat for related prompts (context carries over)
9. **Test with seed data** — Don't waste time creating test data manually
10. **v0.dev for instant UI** — Paste Prompt 4.1, get React components in 30 seconds
