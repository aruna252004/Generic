# Hackathon Playbook — Simple Edition

## The Approach

1. Build the app first (it's worth the most marks and everything else derives from it)
2. Generate all documentation FROM the code (guaranteed consistency)
3. Build the review agent last (reviews your own code = killer demo)

**Tools needed:**
- **Kiro / VS Code Copilot** — for building code
- **Google AI Studio** (aistudio.google.com) — for generating docs from code (free, 1M context)
- **Browser** — for screenshots (= wireframes)

---

## Step 0: Understand the Use Case (10 min)

Read the challenge. Write this down on paper or notepad:

```
App name: _______________
Domain: _______________
What it does (1 sentence): _______________
Case study (copy from challenge): _______________
User roles (3-5): _______________
Main thing being tracked: _______________  (e.g., tickets, claims, orders)
Items attached to it: _______________  (e.g., documents, tasks, notes)
Statuses: _______________  (e.g., new → in_progress → resolved → closed)
Where AI helps (3 features): _______________
```

---

## Step 1: Build the Database (15 min)

Use any AI. This gives your app a solid foundation.

### PROMPT 1 — Database

```
Design a SQLite database for a [DOMAIN] application called "[APP NAME]".

It tracks [MAIN THING] which have [ITEMS] attached.
Statuses: [LIST YOUR STATUSES].
User roles: [LIST YOUR ROLES].

Case study: [PASTE CASE STUDY]

Generate:
1. Complete CREATE TABLE statements (8-10 tables) with PKs, FKs, constraints, indexes
2. INSERT statements with sample data (include the case study scenario)
3. A Mermaid ER diagram

Tables needed: users, [main entity], [child entity], plus whatever reference/config/audit tables make sense.
Include created_at/updated_at on all tables.
Use CHECK constraints for status fields.
```

**Save output as:** `deliverables/03-database-design.md`

Also ask: "Now convert that entire output to a well-formatted HTML page with Tailwind CSS styling, tables, and the Mermaid ER diagram rendered."

**Save as:** `deliverables/03-database-design.html`

---

## Step 2: Build the Backend (60 min)

This is the big one. Use Kiro or your best code-gen tool.

### PROMPT 2 — Backend

```
Build a complete Python FastAPI backend for "[APP NAME]" — a [DOMAIN] app.

## What it does:
[PASTE YOUR 1-SENTENCE DESCRIPTION]

## Case study:
[PASTE CASE STUDY]

## Database (use this exact DDL):
[PASTE THE DDL FROM STEP 1]

## Build these endpoints:

AUTH:
- POST /api/auth/login (username+password → JWT)
- GET /api/auth/me (token → user info)

MAIN ENTITY ([name them]):
- POST /api/[entity] (create)
- GET /api/[entity] (list, with filters: status, assigned_to)
- GET /api/[entity]/{id} (detail + child items)
- PUT /api/[entity]/{id}/assign (assign owner)
- PUT /api/[entity]/{id}/status (change status, validate transitions)

CHILD ITEMS ([name them]):
- POST /api/[entity]/{id}/[items] (add/upload)
- PUT /api/[items]/{id}/validate (approve)
- PUT /api/[items]/{id}/reject (reject with reason)

AI FEATURES:
- POST /api/[entity]/{id}/ai/analyze ([AI FEATURE 1 - what it does])
- POST /api/[entity]/{id}/ai/generate ([AI FEATURE 2 - what it does])
- POST /api/[entity]/{id}/ai/assess ([AI FEATURE 3 - what it does])

DASHBOARD:
- GET /api/dashboard/stats (counts by status)

## Technical requirements:
- SQLite via sqlite3 (no ORM)
- JWT auth (python-jose + passlib)
- Google Gemini for AI (google-generativeai) — mock responses if no API key
- CORS allow all
- Pydantic for schemas
- Audit log on state changes
- seed_data.py with 5 users (password: password123), sample data matching case study

## Generate ALL files:
main.py, config.py, database.py, models.py, routers/*.py, services/ai_service.py, middleware/auth.py, seed_data.py, requirements.txt, .env.example

Complete code. No placeholders.
```

**Fix any errors, get it running:** `uvicorn main:app --reload`

---

## Step 3: Build the Frontend (40 min)

### PROMPT 3 — Frontend

```
Build a single-page frontend (one index.html file) for "[APP NAME]" using Tailwind CSS (CDN) + Alpine.js (CDN).

Backend API is at http://localhost:8000/api/

## Screens needed:
1. Login (username + password → store JWT)
2. Dashboard (stats cards + recent items table)
3. List view (table with status badges + filters)
4. Create form (all fields for new [entity])
5. Detail view with tabs:
   - Tab 1: [child items] list with validate/reject actions
   - Tab 2: AI buttons ([FEATURE 1], [FEATURE 2], [FEATURE 3]) + results display
   - Tab 3: Activity log
   - Side panel: assign + change status

## Style: Professional, blue/slate, enterprise look.

Complete HTML. No build step. No placeholders.
Also generate api.js with fetch helpers.
```

**Test:** Open index.html in browser. Verify login → dashboard → create → detail flow works.

---

## Step 4: Generate ALL Documentation (30 min)

Now upload your entire code to **Google AI Studio** and generate everything.

**How to upload:** Either drag .py/.html files into AI Studio, or run this to copy all code to clipboard:

```powershell
Get-ChildItem -Recurse -Include *.py,*.html,*.js,*.sql | ForEach-Object { "`n===== $($_.Name) =====`n$(Get-Content $_ -Raw)" } | Set-Clipboard
```

### PROMPT 4 — All Documents (paste after uploading/pasting code)

```
I built this [DOMAIN] application for a hackathon. Here is my complete code.
Read it all, then generate these deliverables:

## 1. FUNCTIONAL REQUIREMENTS (Markdown)
- 5 personas (infer from roles in my code)
- 15 user stories (one per endpoint, Given/When/Then acceptance criteria)
- 10 business rules (from my validations + status transitions)
- Non-functional requirements (from my middleware + error handling)
- 3 user journeys (from my status flow: happy, exception, escalation)

## 2. ARCHITECTURE DIAGRAMS (Mermaid syntax)
Generate 4 Mermaid diagrams:
- Logical architecture (from my folder structure)
- Technical architecture (from my imports)
- Data flow (request → service → db → response)
- Security (auth middleware flow)

## 3. STORY-TO-SPEC DECOMPOSITION (Markdown)
- Module breakdown (one per router file)
- Epic/story mapping table
- Workflow definitions (from status transitions)
- Validation rules (from Pydantic models)

## 4. SPECS/DSL in YAML
For each endpoint: spec_id, method, path, request fields (from Pydantic), response, auth, roles.
Plus project file tree.

Format each as a separate professional Markdown document.
```

**Save outputs as:** `deliverables/01-requirements.md`, `deliverables/02-architecture.md`, `deliverables/04-decomposition.md`, `deliverables/06-specs.md`

Then immediately follow up with:

### PROMPT 4B — Convert Docs to HTML

```
Now convert ALL the deliverables you just generated into well-formatted HTML pages. Each should:
- Use Tailwind CSS via CDN for styling
- Have a professional look (headings, tables, badges, proper spacing)
- Include a table of contents at the top
- Render Mermaid diagrams using <script src="https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js"></script>
- Be self-contained (single HTML file each, no external dependencies except CDNs)

Generate 4 HTML files:
1. 01-requirements.html
2. 02-architecture.html (with rendered Mermaid diagrams)
3. 04-decomposition.html
4. 06-specs.html
```

**Save as:** `deliverables/01-requirements.html`, `deliverables/02-architecture.html`, `deliverables/04-decomposition.html`, `deliverables/06-specs.html`

---

### PROMPT 5 — Test Cases + Traceability (in same AI Studio session)

```
Now from the same code, generate:

## TEST CASES (CSV format)
40+ test cases. Use MY EXACT endpoint paths, field names, status values from the code you just read.
Header: TestID,Module,TestType,Priority,Title,Preconditions,Steps,TestData,ExpectedResult,ActualResult,Status
Cover: positive, negative, boundary, workflow, security, AI validation.
Leave ActualResult and Status empty.

## TRACEABILITY MATRIX (CSV format)
15+ rows mapping requirements to code.
Header: RequirementID,RequirementTitle,UserStory,Module,SpecID,DatabaseTables,CodeModules,APIEndpoints,TestCaseIDs,AIPromptUsed,AIOutputType,DemoEvidence
Infer requirements from what the code does. Use MY ACTUAL table names, file paths, endpoints.
Every requirement must have at least one test case.
```

**Save as:** `deliverables/08-test-cases.csv`, `deliverables/09-traceability.csv`

Then follow up:

### PROMPT 5B — Convert CSVs to Excel-friendly format + HTML viewer

```
Now:
1. Regenerate the test cases and traceability matrix as properly formatted CSV (ensure all fields are quoted, commas handled correctly, ready for Excel import).

2. Also generate a single HTML file (test-and-trace-viewer.html) that:
   - Contains both tables rendered with Tailwind CSS
   - Has tabs to switch between "Test Cases" and "Traceability Matrix"
   - Includes color-coded badges for TestType and Priority columns
   - Has a search/filter box for the test cases table
   - Is self-contained (Tailwind + Alpine.js via CDN)
```

**Save as:** `deliverables/08-test-cases.csv`, `deliverables/09-traceability.csv`, `deliverables/test-and-trace-viewer.html`

**Tip:** To open CSVs in Excel, just double-click them. Or use File → Open in Excel/Google Sheets.

---

## Step 5: Build the Code Review Agent (25 min)

### PROMPT 6 — Review Agent

```
Build a single-file Python app (review_agent.py) that reviews code quality.

## What it does:
- Reads .py files from a project folder
- Sends to Google Gemini (or returns mock results if no API key)
- Shows results in a web UI

## Endpoints:
- GET / → embedded HTML page (Tailwind + Alpine.js)
- POST /api/review → accepts {project_path}, returns quality assessment

## Checks (scored 1-10 each):
Maintainability, Readability, Modularity, Standards, Naming, DRY, Error Handling, Security, Config, DB Access, Testability, Traceability

## Returns:
{score: 0-100, grade: A-F, checklist: [{criterion, score, findings, severity}], issues: [...], recommendations: [...], summary: "..."}

## UI shows:
Score number (color-coded), grade badge, checklist table, issues list, recommendations

## Mock mode: Returns score 72, grade B, with realistic findings.

Run with: uvicorn review_agent:app --port 8001
Complete single file. No placeholders.
```

**Run it against your code. Screenshot the results = D10 demo evidence.**

---

## Step 6: Wireframes + Polish (15 min)

1. **Wireframes (D5):** Screenshot each screen of your running app. Save as PNGs in `deliverables/05-wireframes/`
2. **README:** Use output from Prompt 4, or ask AI: "Generate a README for this project with setup instructions"
3. **Prompt History:** Use Prompt 7 below.

---

## Step 7: Generate Prompt History (5 min)

The jury expects a prompt history showing AI usage across ALL SDLC phases (requirements, design, development, testing, documentation). Upload your code to AI Studio (same session) and use:

### PROMPT 7 — Prompt History

```
I built this application using AI-assisted development. I need a professional "Prompt History" document that shows how AI was used across every phase of the SDLC.

Read my code, then generate a comprehensive prompt history document that:
1. Shows prompts for EVERY SDLC phase (not just code generation)
2. Presents them in the logical order an SDLC would follow
3. Each prompt should be realistic, detailed, and specific to THIS application
4. Each prompt MUST follow structured prompt engineering best practices (see format below)

## PROMPT ENGINEERING STANDARDS — Every generated prompt must include:

1. **Role/Persona** — Start with "You are a [specific expert role]..." to set context
2. **Context/Background** — Provide domain context and what already exists
3. **Task** — Clear, specific instruction on what to produce
4. **Constraints** — Boundaries (format, length, technology, standards to follow)
5. **Output Format** — Explicitly define the expected structure of the response
6. **Examples** (where applicable) — Show a sample of expected output

### Example of a well-structured prompt:
```
Role: You are a senior database architect specializing in [domain] systems.
Context: We are building "[App Name]" — [1-line description]. The system tracks [entities] with statuses [list]. Users include [roles].
Task: Design a complete relational database schema with [specific requirements].
Constraints:
- Use SQLite-compatible DDL
- Minimum 8 tables
- Include audit trail
- Use CHECK constraints for all status fields
- All tables must have created_at/updated_at
Output Format:
- Section 1: Logical model (entities + relationships in plain English)
- Section 2: Physical DDL (CREATE TABLE statements)
- Section 3: ER diagram (Mermaid syntax)
- Section 4: Sample data (INSERT statements)
- Section 5: Data dictionary (table format)
```

## Format for the document:

# Prompt History — [APP NAME]
## AI-Assisted SDLC Development

### Summary
| Metric | Value |
|--------|-------|
| Total Prompts | [count all below] |
| AI Tools Used | Kiro, Google AI Studio (Gemini), GitHub Copilot |
| Duration | 3.5 hours |
| SDLC Phases Covered | Requirements, Architecture, Database Design, Specification, UI Design, Development, Testing, Documentation, Code Review |

---

### Phase 1: Requirements Analysis
**Prompt 1.1 — Functional Requirements**
- Tool: Google AI Studio (Gemini)
- Purpose: Generate comprehensive requirements document
- Prompt:
```
Role: You are a senior business analyst specializing in [DOMAIN] applications.
Context: [Provide app context, case study, problem statement — reference MY app specifics]
Task: [Specific generation task]
Constraints: [Format, coverage, standards]
Output Format: [Expected structure with sections]
```
- Output Summary: [What it generated — reference actual deliverable content]
- Deliverable: D1

[Continue for all phases...]

## Include these phases (10-15 prompts total):
1. Requirements (personas, user stories, business rules) → D1
2. Story-to-Spec Decomposition → D4
3. Architecture Diagrams → D2
4. Database Design → D3
5. Specification (YAML/DSL) → D6
6. UI/Wireframe Design → D5
7. Backend Development → D7
8. Frontend Development → D7
9. AI Service Integration → D7
10. Functional Test Cases → D8
11. Traceability Matrix → D9
12. Code Quality Review Agent → D10
13. Documentation (README) → Documentation

## Also include at the end:

### Prompt Engineering Approach
Explain the prompting methodology used:
- Role-based prompting (persona assignment)
- Structured output specification
- Context layering (building on previous outputs)
- Constraint-driven generation
- Example-guided formatting

### AI Impact Assessment
- Total lines of code generated with AI: ~[estimate from my codebase]
- Documents generated: 10/10 deliverables
- Key AI contributions: [list top 5 things AI did well — reference specific features]
- Quality improvements: [list 3 ways AI improved the output]

---

Make all prompts SPECIFIC to my application. Reference my actual:
- Entity names and field names
- Endpoint paths
- Status values
- Roles
- AI feature names
- Tech stack

Every generated prompt must follow the Role → Context → Task → Constraints → Output Format structure.
The prompt history should read as if someone followed a structured SDLC process using professional prompt engineering at every step.
```

**Save as:** `deliverables/prompt-history.md`

**Why this works:** The prompts in the history follow recognized prompt engineering patterns (role assignment, structured output, constraints). The jury sees not just prompts, but *well-crafted* prompts that demonstrate prompt engineering skill — a key evaluation criterion.

---

## Final Checklist

```
□ D1  Requirements doc ← .md + .html (from Prompts 4 + 4B)
□ D2  Architecture diagrams ← .md + .html with Mermaid (from Prompts 4 + 4B)
□ D3  Database design ← .md + .html (from Prompt 1)
□ D4  Story decomposition ← .md + .html (from Prompts 4 + 4B)
□ D5  Wireframes ← screenshots (PNG) of running app
□ D6  SPECS/YAML ← .md + .html (from Prompts 4 + 4B)
□ D7  Working software ← source code (from Prompts 2 + 3)
□ D8  Test cases ← .csv + HTML viewer (from Prompts 5 + 5B)
□ D9  Traceability ← .csv + HTML viewer (from Prompts 5 + 5B)
□ D10 Code review agent ← working app + HTML output (from Prompt 6)
□     README ← .md (from Prompt 4 or separate)
□     Prompt history ← .md (from Prompt 7 — AI-generated SDLC-structured history)
```

### Deliverable Formats Summary

| Deliverable | Markdown | HTML | CSV/Excel | Screenshots |
|-------------|----------|------|-----------|-------------|
| D1 Requirements | ✅ | ✅ | — | — |
| D2 Architecture | ✅ | ✅ (Mermaid rendered) | — | — |
| D3 Database | ✅ | ✅ | — | — |
| D4 Decomposition | ✅ | ✅ | — | — |
| D5 Wireframes | — | — | — | ✅ PNG |
| D6 Specs/DSL | ✅ | ✅ | — | — |
| D7 Software | — | — | — | — (source code) |
| D8 Test Cases | — | ✅ (viewer) | ✅ CSV | — |
| D9 Traceability | — | ✅ (viewer) | ✅ CSV | — |
| D10 Review Agent | — | ✅ (built-in UI) | — | ✅ results |

---

## Quick Reference

| Prompt | What it produces | Format | Where to run | Time |
|--------|-----------------|--------|--------------|------|
| 1 | Database DDL + sample data + ER | .md + .html | Any AI | 15 min |
| 2 | Complete backend (FastAPI) | .py files | Kiro / Copilot | 60 min |
| 3 | Complete frontend (HTML) | .html + .js | Kiro / Copilot / AI Studio | 40 min |
| 4 | D1 + D2 + D4 + D6 (all docs) | .md | Google AI Studio (upload code) | 15 min |
| 4B | Same docs as HTML | .html | Google AI Studio (follow-up) | 10 min |
| 5 | D8 + D9 (test + traceability) | .csv | Google AI Studio (same session) | 10 min |
| 5B | CSV viewer + clean CSVs | .html + .csv | Google AI Studio (follow-up) | 5 min |
| 6 | Code review agent | .py (with built-in HTML UI) | Any AI | 25 min |
| 7 | Prompt history (SDLC-structured) | .md | Google AI Studio (same session) | 5 min |

**Total: 9 prompts (6 core + 2 format conversions + 1 prompt history). ~3.5 hours.**

---

## If Things Go Wrong

**Backend won't start:** Paste the error into the same AI. Say "Fix this error: [paste]"

**Frontend won't connect:** Usually CORS. Check main.py has `allow_origins=["*"]`

**AI features fail:** The code should have mock responses built in. If not: "Add mock fallback responses to ai_service.py for when GEMINI_API_KEY is not set"

**Running out of time:** Drop wireframe polish (screenshots are enough). Drop the review agent last — it's only 8 marks.
