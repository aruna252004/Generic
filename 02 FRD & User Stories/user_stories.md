# User Stories
## AI Knowledge Discovery & Decision Assistant (AKDDA)

**Document ID:** UST-001
**Version:** 1.1
**Date:** 2026-07-10
**Status:** BASELINE
**Author:** Team 8

---

## 1. Overview

This document captures all user stories for the AKDDA system.
Stories follow the format: `As a <Actor>, I want to <Goal>, so that <Benefit>.`
Each story maps to one or more Functional Requirements for traceability.

ID scheme: `US-XXX` | Epic: `EPIC-0X` | Acceptance Criteria: `AC-US-XXX-N`

---

## 2. Personas

| Persona ID | Name                | Role Description                                           |
|------------|---------------------|------------------------------------------------------------|
| ACT-001    | Business Analyst    | Uploads documents, queries knowledge, reviews insights     |
| ACT-002    | Executive           | Reviews summaries and makes strategic decisions            |
| ACT-003    | Knowledge Manager   | Manages document library, tags, and access controls        |
| ACT-004    | System Administrator| Configures platform, manages users and infrastructure      |

---

## 3. User Stories by Epic


### EPIC-01: Document Ingestion & Management

---

#### US-001 — Upload Multiple Document Formats

| Field        | Detail                          |
|--------------|---------------------------------|
| **ID**       | US-001                          |
| **Epic**     | EPIC-01                         |
| **Actor**    | ACT-001 Business Analyst        |
| **FR Ref**   | FR-001                          |
| **Priority** | MUST                            |
| **Status**   | APPROVED                        |

**Story:**
As a **Business Analyst**, I want to upload multiple documents in various formats (PDF, DOCX, PPTX, XLSX, TXT, email) in a single batch, so that I can ingest all materials related to a strategic initiative at once without manual conversion.

**Acceptance Criteria:**
- AC-US-001-1: I can select and upload multiple files simultaneously via drag-and-drop or file browser.
- AC-US-001-2: Supported formats are clearly indicated and unsupported formats are rejected with a helpful message.
- AC-US-001-3: An upload progress bar shows individual file status.
- AC-US-001-4: Each successfully uploaded document is assigned a unique Document ID.
- AC-US-001-5: I receive a summary notification when the batch upload completes.

---

#### US-002 — Monitor Document Processing Status

| Field        | Detail                          |
|--------------|---------------------------------|
| **ID**       | US-002                          |
| **Epic**     | EPIC-01                         |
| **Actor**    | ACT-001 Business Analyst        |
| **FR Ref**   | FR-002                          |
| **Priority** | MUST                            |
| **Status**   | APPROVED                        |

**Story:**
As a **Business Analyst**, I want to see the real-time processing status of each uploaded document, so that I know when documents are ready to query and can identify any failures.

**Acceptance Criteria:**
- AC-US-002-1: A document list view shows status for each document: Queued, Processing, Ready, Failed.
- AC-US-002-2: Failed documents display an actionable error description.
- AC-US-002-3: I am notified (in-app) when all documents in a batch are ready.
- AC-US-002-4: I can retry a failed document without re-uploading it.

---

#### US-003 — View and Edit Extracted Metadata

| Field        | Detail                          |
|--------------|---------------------------------|
| **ID**       | US-003                          |
| **Epic**     | EPIC-01                         |
| **Actor**    | ACT-001 Business Analyst        |
| **FR Ref**   | FR-003                          |
| **Priority** | SHOULD                          |
| **Status**   | APPROVED                        |

**Story:**
As a **Business Analyst**, I want to view the metadata and entities automatically extracted from each document, and correct any errors, so that the knowledge index is accurate and my search results are reliable.

**Acceptance Criteria:**
- AC-US-003-1: A document detail page displays extracted entities, topics, and auto-generated summary.
- AC-US-003-2: I can edit entity values and topic tags inline.
- AC-US-003-3: Changes to metadata are saved and reflected in search immediately.
- AC-US-003-4: The original AI-extracted values are retained as a reference.

---

#### US-004 — Manage Document Library

| Field        | Detail                          |
|--------------|---------------------------------|
| **ID**       | US-004                          |
| **Epic**     | EPIC-01                         |
| **Actor**    | ACT-003 Knowledge Manager       |
| **FR Ref**   | FR-001, FR-005                  |
| **Priority** | MUST                            |
| **Status**   | APPROVED                        |

**Story:**
As a **Knowledge Manager**, I want to organise, tag, and delete documents in the knowledge library, so that the index stays current, relevant, and free of outdated content.

**Acceptance Criteria:**
- AC-US-004-1: I can create folders/collections to organise documents.
- AC-US-004-2: I can add custom tags to any document.
- AC-US-004-3: I can delete a document, which removes all its chunks, embeddings, and metadata from the index.
- AC-US-004-4: A confirmation dialog with document name and impact warning appears before deletion.
- AC-US-004-5: I can view index statistics: total documents, total chunks, storage used, last indexed date.


---

### EPIC-02: Natural Language Query & Retrieval

---

#### US-005 — Ask a Natural Language Question

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-005                                 |
| **Epic**     | EPIC-02                                |
| **Actor**    | ACT-001 Business Analyst               |
| **FR Ref**   | FR-007                                 |
| **Priority** | MUST                                   |
| **Status**   | APPROVED                               |

**Story:**
As a **Business Analyst**, I want to type a question in plain English and receive a relevant, grounded answer drawn from the uploaded documents, so that I can discover knowledge without needing to manually search through hundreds of pages.

**Acceptance Criteria:**
- AC-US-005-1: A chat input accepts free-text questions up to 2,000 characters.
- AC-US-005-2: The system returns an answer within 10 seconds.
- AC-US-005-3: The answer clearly states which documents it is based on.
- AC-US-005-4: If no relevant content is found, the system says so rather than guessing.
- AC-US-005-5: I can press Enter or click Send to submit.

---

#### US-006 — Ask Follow-Up Questions in Context

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-006                                 |
| **Epic**     | EPIC-02                                |
| **Actor**    | ACT-001 Business Analyst               |
| **FR Ref**   | FR-007                                 |
| **Priority** | MUST                                   |
| **Status**   | APPROVED                               |

**Story:**
As a **Business Analyst**, I want to ask follow-up questions that build on previous answers in the same session, so that I can have a natural investigative conversation without restating context each time.

**Acceptance Criteria:**
- AC-US-006-1: The system retains context for at least the last 10 conversation turns.
- AC-US-006-2: Pronouns and references (e.g., "it", "that policy") are resolved correctly from prior turns.
- AC-US-006-3: I can ask "Expand on point 3" or "What does that mean?" and receive a relevant response.
- AC-US-006-4: I can start a new conversation to clear context.

---

#### US-007 — Filter Search by Document Attributes

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-007                                 |
| **Epic**     | EPIC-02                                |
| **Actor**    | ACT-001 Business Analyst               |
| **FR Ref**   | FR-006, FR-007                         |
| **Priority** | SHOULD                                 |
| **Status**   | APPROVED                               |

**Story:**
As a **Business Analyst**, I want to scope my query to specific document types, date ranges, or topic tags, so that I get focused results from the most relevant subset of the knowledge base.

**Acceptance Criteria:**
- AC-US-007-1: A filter panel allows selection of document type, date range, author, and topic tag.
- AC-US-007-2: Applied filters are shown as chips above the chat.
- AC-US-007-3: The search and answer generation respect the active filters.
- AC-US-007-4: I can clear individual filters or all filters at once.

---

#### US-008 — View Source Chunks for an Answer

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-008                                 |
| **Epic**     | EPIC-02                                |
| **Actor**    | ACT-001 Business Analyst               |
| **FR Ref**   | FR-006, FR-008, FR-011                 |
| **Priority** | MUST                                   |
| **Status**   | APPROVED                               |

**Story:**
As a **Business Analyst**, I want to see exactly which passages from which documents were used to generate an answer, so that I can verify accuracy and trace claims back to primary sources.

**Acceptance Criteria:**
- AC-US-008-1: Each answer includes numbered inline citations `[1]`, `[2]`, etc.
- AC-US-008-2: A "Sources" panel lists each citation with document name, page, and section.
- AC-US-008-3: Clicking a citation opens the source document highlighted at the relevant passage.
- AC-US-008-4: Each source shows its relevance/similarity score.


---

### EPIC-03: AI Reasoning & Insight Generation

---

#### US-009 — Identify Conflicting Information Across Documents

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-009                                 |
| **Epic**     | EPIC-03                                |
| **Actor**    | ACT-001 Business Analyst               |
| **FR Ref**   | FR-010                                 |
| **Priority** | MUST                                   |
| **Status**   | APPROVED                               |

**Story:**
As a **Business Analyst**, I want the system to automatically flag contradictions or conflicting statements found across different documents, so that I am aware of inconsistencies before making a decision.

**Acceptance Criteria:**
- AC-US-009-1: Conflicts are highlighted in the answer with a warning indicator (⚠).
- AC-US-009-2: Each conflict shows both conflicting excerpts with their respective source documents.
- AC-US-009-3: The system indicates which document is more recent or authoritative where determinable.
- AC-US-009-4: A dedicated "Conflicts" section is available in the answer panel.

---

#### US-010 — Receive Recommended Next Steps

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-010                                 |
| **Epic**     | EPIC-03                                |
| **Actor**    | ACT-001 Business Analyst               |
| **FR Ref**   | FR-010                                 |
| **Priority** | MUST                                   |
| **Status**   | APPROVED                               |

**Story:**
As a **Business Analyst**, I want the system to recommend specific next steps or decision options based on the retrieved knowledge, so that I have a starting point for action rather than just information.

**Acceptance Criteria:**
- AC-US-010-1: Each response where applicable includes a "Recommended Next Steps" section.
- AC-US-010-2: Each recommendation is backed by a cited source document.
- AC-US-010-3: Recommendations are numbered and actionable (not vague).
- AC-US-010-4: I can click a recommendation to ask a follow-up question about it.

---

#### US-011 — Generate a Document Summary

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-011                                 |
| **Epic**     | EPIC-03                                |
| **Actor**    | ACT-001 Business Analyst               |
| **FR Ref**   | FR-011                                 |
| **Priority** | MUST                                   |
| **Status**   | APPROVED                               |

**Story:**
As a **Business Analyst**, I want to generate a concise summary of a single document or a set of documents, so that I can quickly grasp the key points without reading every page.

**Acceptance Criteria:**
- AC-US-011-1: I can trigger "Summarise" from any document or from a query result.
- AC-US-011-2: Summary length options: Brief, Standard, Detailed.
- AC-US-011-3: Every point in the summary cites its source document and page.
- AC-US-011-4: The summary is generated within 15 seconds.

---

#### US-012 — Generate Executive Summary Report

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-012                                 |
| **Epic**     | EPIC-03                                |
| **Actor**    | ACT-001 Business Analyst, ACT-002 Executive |
| **FR Ref**   | FR-011                                 |
| **Priority** | MUST                                   |
| **Status**   | APPROVED                               |

**Story:**
As a **Business Analyst**, I want to generate a one-page executive summary with key findings, conflicts identified, and recommended next steps, so that I can present concise insights to leadership without manual writing.

**Acceptance Criteria:**
- AC-US-012-1: An "Executive Summary" button generates a structured one-page report.
- AC-US-012-2: The report contains: Overview, Key Findings, Conflicts Identified, Recommended Next Steps, Source References.
- AC-US-012-3: The report is exportable as PDF and DOCX.
- AC-US-012-4: The report includes a generation timestamp and document scope.

---

#### US-013 — Export Summary with Citations

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-013                                 |
| **Epic**     | EPIC-03                                |
| **Actor**    | ACT-001 Business Analyst               |
| **FR Ref**   | FR-011                                 |
| **Priority** | SHOULD                                 |
| **Status**   | APPROVED                               |

**Story:**
As a **Business Analyst**, I want to export any AI-generated summary as a PDF or DOCX with citations intact, so that I can share findings with stakeholders in a professional format.

**Acceptance Criteria:**
- AC-US-013-1: Export options (PDF, DOCX) are available on every summary view.
- AC-US-013-2: Exported document includes all inline citations and a bibliography.
- AC-US-013-3: Exported document retains structure (headings, bullet points, sections).
- AC-US-013-4: File name defaults to `AKDDA_Summary_YYYYMMDD.pdf`.


---

### EPIC-04: Human Review & Decision Support

---

#### US-014 — Review and Validate AI Insights

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-014                                 |
| **Epic**     | EPIC-04                                |
| **Actor**    | ACT-001 Business Analyst               |
| **FR Ref**   | FR-012                                 |
| **Priority** | MUST                                   |
| **Status**   | APPROVED                               |

**Story:**
As a **Business Analyst**, I want to annotate AI-generated insights with my own comments and flag items that need further review, so that I can layer my judgment on top of the AI output.

**Acceptance Criteria:**
- AC-US-014-1: I can add inline annotations to any sentence or finding.
- AC-US-014-2: I can flag any insight as "Needs Clarification".
- AC-US-014-3: Annotations are saved per user and session.
- AC-US-014-4: Annotations are included in exported reports.

---

#### US-015 — Accept or Reject Recommendations

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-015                                 |
| **Epic**     | EPIC-04                                |
| **Actor**    | ACT-001 Business Analyst, ACT-002 Executive |
| **FR Ref**   | FR-012                                 |
| **Priority** | MUST                                   |
| **Status**   | APPROVED                               |

**Story:**
As a **Business Analyst**, I want to formally accept, reject, or defer each AI recommendation and record my reasoning, so that there is an auditable record of how decisions were reached.

**Acceptance Criteria:**
- AC-US-015-1: Each recommendation has action buttons: Accept / Reject / Defer / Needs Clarification.
- AC-US-015-2: Selecting an action prompts for an optional free-text rationale.
- AC-US-015-3: The decision, rationale, user, and timestamp are stored in the audit trail.
- AC-US-015-4: Decision status is visible in the UI alongside each recommendation.

---

#### US-016 — Share Decision Report

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-016                                 |
| **Epic**     | EPIC-04                                |
| **Actor**    | ACT-001 Business Analyst               |
| **FR Ref**   | FR-012                                 |
| **Priority** | SHOULD                                 |
| **Status**   | APPROVED                               |

**Story:**
As a **Business Analyst**, I want to share a decision report containing the AI summary, my annotations, and recorded decisions with colleagues via email or a shareable link, so that stakeholders stay informed.

**Acceptance Criteria:**
- AC-US-016-1: A "Share" button generates a secure, time-limited link (default 7 days).
- AC-US-016-2: I can also share via email by entering recipient addresses.
- AC-US-016-3: Shared reports are read-only for recipients.
- AC-US-016-4: I can revoke a shared link at any time.

---

#### US-017 — Executive Review of Decision Insights

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-017                                 |
| **Epic**     | EPIC-04                                |
| **Actor**    | ACT-002 Executive                      |
| **FR Ref**   | FR-012, FR-011                         |
| **Priority** | MUST                                   |
| **Status**   | APPROVED                               |

**Story:**
As an **Executive**, I want to receive a clean, one-page briefing with the key findings, conflicts, and recommended actions derived from the knowledge base, so that I can make an informed decision in minutes rather than hours.

**Acceptance Criteria:**
- AC-US-017-1: Executive view shows only the Executive Summary — no raw chat interface.
- AC-US-017-2: The briefing fits on a single screen / printed page.
- AC-US-017-3: I can click any cited source to view the original passage.
- AC-US-017-4: I can approve or note a decision directly from the executive view.


---

### EPIC-05: Administration & Security

---

#### US-018 — Manage Users and Roles

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-018                                 |
| **Epic**     | EPIC-05                                |
| **Actor**    | ACT-004 System Administrator           |
| **FR Ref**   | FR-013                                 |
| **Priority** | MUST                                   |
| **Status**   | APPROVED                               |

**Story:**
As a **System Administrator**, I want to create, update, and deactivate user accounts and assign roles (Admin, Knowledge Manager, Analyst, Executive), so that access is appropriately governed.

**Acceptance Criteria:**
- AC-US-018-1: Admin panel lists all users with their roles and last login.
- AC-US-018-2: I can create a new user, assign a role, and send an invite email.
- AC-US-018-3: I can change a user's role or deactivate their account.
- AC-US-018-4: Deactivated users cannot log in and their active sessions are terminated.
- AC-US-018-5: Role permission matrix is visible and documented in the UI.

---

#### US-019 — Configure LLM and Embedding Models

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-019                                 |
| **Epic**     | EPIC-05                                |
| **Actor**    | ACT-004 System Administrator           |
| **FR Ref**   | FR-009, FR-004                         |
| **Priority** | SHOULD                                 |
| **Status**   | APPROVED                               |

**Story:**
As a **System Administrator**, I want to configure which LLM and embedding models the platform uses, so that the organisation can control cost, performance, and data residency.

**Acceptance Criteria:**
- AC-US-019-1: A settings panel lists available LLM options (e.g., GPT-4o, Claude 3, Llama 3) and embedding models.
- AC-US-019-2: Changing the LLM takes effect for new queries immediately.
- AC-US-019-3: Changing the embedding model triggers a re-indexing job with a status indicator.
- AC-US-019-4: API keys and model endpoints are stored encrypted and never exposed in the UI.

---

#### US-020 — View and Export Audit Logs

| Field        | Detail                                 |
|--------------|----------------------------------------|
| **ID**       | US-020                                 |
| **Epic**     | EPIC-05                                |
| **Actor**    | ACT-004 System Administrator           |
| **FR Ref**   | FR-014                                 |
| **Priority** | MUST                                   |
| **Status**   | APPROVED                               |

**Story:**
As a **System Administrator**, I want to search, filter, and export the audit log of all user actions, so that I can support compliance reviews and security investigations.

**Acceptance Criteria:**
- AC-US-020-1: Audit log shows: timestamp, user, action type, resource affected, and outcome.
- AC-US-020-2: I can filter by date range, user, and action type.
- AC-US-020-3: I can export the filtered log as CSV.
- AC-US-020-4: Logs are retained for a minimum of 12 months.
- AC-US-020-5: The audit log is read-only; no admin can modify or delete entries.


### EPIC-06: Workspace & Collaboration Management

---

#### US-021 — Create and Manage Workspaces

| Field        | Detail                                          |
|--------------|-------------------------------------------------|
| **ID**       | US-021                                          |
| **Epic**     | EPIC-06                                         |
| **Actor**    | ACT-003 Knowledge Manager                       |
| **FR Ref**   | FR-015                                          |
| **Priority** | MUST                                            |
| **Status**   | APPROVED                                        |

**Story:**
As a **Knowledge Manager**, I want to create and manage workspaces for different teams or strategic initiatives, so that document collections and decisions are kept isolated and relevant for each group.

**Acceptance Criteria:**
- AC-US-021-1: I can create a new workspace with a name and description.
- AC-US-021-2: Each workspace is assigned a unique Workspace ID (`WS-XXXXX`).
- AC-US-021-3: I can rename, archive, or request deletion of a workspace.
- AC-US-021-4: I can assign users to a workspace with specific roles.
- AC-US-021-5: Workspace statistics (documents, storage, active users) are visible on the workspace dashboard.
- AC-US-021-6: Archived workspaces are read-only but remain accessible for historical queries.

---

#### US-022 — Switch Between Workspaces

| Field        | Detail                                          |
|--------------|-------------------------------------------------|
| **ID**       | US-022                                          |
| **Epic**     | EPIC-06                                         |
| **Actor**    | ACT-001 Business Analyst                        |
| **FR Ref**   | FR-015                                          |
| **Priority** | MUST                                            |
| **Status**   | APPROVED                                        |

**Story:**
As a **Business Analyst**, I want to switch between workspaces I am assigned to without logging out, so that I can work on multiple initiatives efficiently in a single session.

**Acceptance Criteria:**
- AC-US-022-1: A workspace switcher is accessible from the navigation header at all times.
- AC-US-022-2: Switching workspaces reloads the document library and query context for the selected workspace.
- AC-US-022-3: My conversation history and filters reset when switching workspaces.
- AC-US-022-4: I cannot see or access workspaces I am not assigned to.

---

#### US-023 — View and Manage Document Versions

| Field        | Detail                                          |
|--------------|-------------------------------------------------|
| **ID**       | US-023                                          |
| **Epic**     | EPIC-06                                         |
| **Actor**    | ACT-001 Business Analyst, ACT-003 Knowledge Manager |
| **FR Ref**   | FR-016                                          |
| **Priority** | SHOULD                                          |
| **Status**   | APPROVED                                        |

**Story:**
As a **Business Analyst**, I want to see the version history of a document and choose which version to query against, so that I can track how source material has changed over time and ensure I am working with the correct version.

**Acceptance Criteria:**
- AC-US-023-1: The document detail page shows a version history list with version number, upload date, and uploader.
- AC-US-023-2: I can select a prior version to view its content and metadata.
- AC-US-023-3: The active version used for querying is clearly indicated (e.g., "v3 — Active").
- AC-US-023-4: I can switch the active query version from the document detail page (Knowledge Manager role required).
- AC-US-023-5: A diff summary between any two versions is available, showing section-level changes.

---

#### US-024 — Explore Related Knowledge

| Field        | Detail                                          |
|--------------|-------------------------------------------------|
| **ID**       | US-024                                          |
| **Epic**     | EPIC-06                                         |
| **Actor**    | ACT-001 Business Analyst                        |
| **FR Ref**   | FR-017                                          |
| **Priority** | SHOULD                                          |
| **Status**   | APPROVED                                        |

**Story:**
As a **Business Analyst**, I want the system to show me related knowledge sections and entity connections after each answer, so that I can discover relevant information I might not have thought to ask about directly.

**Acceptance Criteria:**
- AC-US-024-1: A "Related Knowledge" panel appears alongside each answer with up to 5 semantically related document sections.
- AC-US-024-2: Each related item shows its document name, section heading, and relevance score.
- AC-US-024-3: Clicking a related item generates a summary of that section with citations.
- AC-US-024-4: I can view a knowledge graph showing how entities connect across documents.
- AC-US-024-5: I can pin related items to my session for later reference.
- AC-US-024-6: The system highlights when the same entity appears across multiple documents.

---

#### US-025 — Configure Notification Preferences

| Field        | Detail                                          |
|--------------|-------------------------------------------------|
| **ID**       | US-025                                          |
| **Epic**     | EPIC-06                                         |
| **Actor**    | ACT-001 Business Analyst, ACT-003 Knowledge Manager |
| **FR Ref**   | FR-018                                          |
| **Priority** | SHOULD                                          |
| **Status**   | APPROVED                                        |

**Story:**
As a **Business Analyst**, I want to configure which events trigger in-app or email notifications for me, so that I stay informed about relevant activity without being overwhelmed by irrelevant alerts.

**Acceptance Criteria:**
- AC-US-025-1: A notification settings page lists all notification types with toggle options: In-App / Email / Off.
- AC-US-025-2: Notification types include: document processing complete, conflict detected, report shared with me, workspace digest.
- AC-US-025-3: Changes to preferences take effect immediately.
- AC-US-025-4: I receive a test notification when saving new preferences to confirm delivery is working.

---

#### US-026 — Receive Workspace Activity Alerts

| Field        | Detail                                          |
|--------------|-------------------------------------------------|
| **ID**       | US-026                                          |
| **Epic**     | EPIC-06                                         |
| **Actor**    | ACT-003 Knowledge Manager                       |
| **FR Ref**   | FR-018                                          |
| **Priority** | SHOULD                                          |
| **Status**   | APPROVED                                        |

**Story:**
As a **Knowledge Manager**, I want to receive a weekly activity digest for each workspace I manage, so that I can monitor usage, identify stale documents, and keep the knowledge base healthy without manually checking.

**Acceptance Criteria:**
- AC-US-026-1: A weekly digest email is sent every Monday morning summarising: documents added/deleted, queries run, conflicts detected, decisions recorded.
- AC-US-026-2: The digest is scoped per workspace and sent separately for each managed workspace.
- AC-US-026-3: I can opt out of the digest per workspace from my notification preferences.
- AC-US-026-4: An in-app version of the digest is also available from the workspace dashboard.

---



## 4. User Stories Summary Matrix

| US ID  | Story Title                            | Epic     | Actor(s)          | FR Ref                   | Priority |
|--------|----------------------------------------|----------|-------------------|--------------------------|----------|
| US-001 | Upload Multiple Document Formats       | EPIC-01  | ACT-001           | FR-001                   | MUST     |
| US-002 | Monitor Document Processing Status    | EPIC-01  | ACT-001           | FR-002                   | MUST     |
| US-003 | View and Edit Extracted Metadata       | EPIC-01  | ACT-001           | FR-003                   | SHOULD   |
| US-004 | Manage Document Library                | EPIC-01  | ACT-003           | FR-001, FR-005           | MUST     |
| US-005 | Ask a Natural Language Question        | EPIC-02  | ACT-001           | FR-007                   | MUST     |
| US-006 | Ask Follow-Up Questions in Context     | EPIC-02  | ACT-001           | FR-007                   | MUST     |
| US-007 | Filter Search by Document Attributes   | EPIC-02  | ACT-001           | FR-006, FR-007           | SHOULD   |
| US-008 | View Source Chunks for an Answer       | EPIC-02  | ACT-001           | FR-006, FR-008, FR-011   | MUST     |
| US-009 | Identify Conflicting Information       | EPIC-03  | ACT-001           | FR-010                   | MUST     |
| US-010 | Receive Recommended Next Steps         | EPIC-03  | ACT-001           | FR-010                   | MUST     |
| US-011 | Generate a Document Summary            | EPIC-03  | ACT-001           | FR-011                   | MUST     |
| US-012 | Generate Executive Summary Report      | EPIC-03  | ACT-001, ACT-002  | FR-011                   | MUST     |
| US-013 | Export Summary with Citations          | EPIC-03  | ACT-001           | FR-011                   | SHOULD   |
| US-014 | Review and Validate AI Insights        | EPIC-04  | ACT-001           | FR-012                   | MUST     |
| US-015 | Accept or Reject Recommendations       | EPIC-04  | ACT-001, ACT-002  | FR-012                   | MUST     |
| US-016 | Share Decision Report                  | EPIC-04  | ACT-001           | FR-012                   | SHOULD   |
| US-017 | Executive Review of Decision Insights  | EPIC-04  | ACT-002           | FR-012, FR-011           | MUST     |
| US-018 | Manage Users and Roles                 | EPIC-05  | ACT-004           | FR-013                   | MUST     |
| US-019 | Configure LLM and Embedding Models     | EPIC-05  | ACT-004           | FR-009, FR-004           | SHOULD   |
| US-020 | View and Export Audit Logs             | EPIC-05  | ACT-004           | FR-014                   | MUST     |
| US-021 | Create and Manage Workspaces           | EPIC-06  | ACT-003           | FR-015                   | MUST     |
| US-022 | Switch Between Workspaces              | EPIC-06  | ACT-001           | FR-015                   | MUST     |
| US-023 | View and Manage Document Versions      | EPIC-06  | ACT-001, ACT-003  | FR-016                   | SHOULD   |
| US-024 | Explore Related Knowledge              | EPIC-06  | ACT-001           | FR-017                   | SHOULD   |
| US-025 | Configure Notification Preferences     | EPIC-06  | ACT-001, ACT-003  | FR-018                   | SHOULD   |
| US-026 | Receive Workspace Activity Alerts      | EPIC-06  | ACT-003           | FR-018                   | SHOULD   |

---

## 5. Story Count by Epic

| Epic    | Name                                    | Stories | MUST | SHOULD |
|---------|-----------------------------------------|---------|------|--------|
| EPIC-01 | Document Ingestion & Management         | 4       | 3    | 1      |
| EPIC-02 | Natural Language Query & Retrieval      | 4       | 3    | 1      |
| EPIC-03 | AI Reasoning & Insight Generation       | 5       | 4    | 1      |
| EPIC-04 | Human Review & Decision Support         | 4       | 3    | 1      |
| EPIC-05 | Administration & Security               | 3       | 2    | 1      |
| EPIC-06 | Workspace & Collaboration Management    | 6       | 2    | 4      |
| **Total**|                                        | **26**  | **17**| **9** |

---

## 6. Gap Analysis Summary

| Gap ID  | Area          | Gap Description                                                | Resolution          |
|---------|---------------|----------------------------------------------------------------|---------------------|
| GAP-001 | FRD           | Workspace/project scoping only in Business Rules, not a full FR| Added FR-015        |
| GAP-002 | FRD           | Document versioning only as an AC item, not a full FR          | Added FR-016        |
| GAP-003 | FRD           | Related knowledge discovery not explicitly specified           | Added FR-017        |
| GAP-004 | FRD           | No notification/alert management requirement defined           | Added FR-018        |
| GAP-005 | User Stories  | No US covering workspace creation and management (FR-015)      | Added US-021        |
| GAP-006 | User Stories  | No US covering workspace switching (FR-015)                    | Added US-022        |
| GAP-007 | User Stories  | No US covering document version history (FR-016)               | Added US-023        |
| GAP-008 | User Stories  | No US covering related knowledge exploration (FR-017)          | Added US-024        |
| GAP-009 | User Stories  | No US covering notification preferences (FR-018)               | Added US-025        |
| GAP-010 | User Stories  | No US covering workspace activity digest (FR-018)              | Added US-026        |

---

## 7. Revision History

| Version | Date       | Author | Description                                                        |
|---------|------------|--------|--------------------------------------------------------------------|
| 1.0     | 2026-07-10 | Team 8 | Initial baseline — 20 stories, 5 epics                             |
| 1.1     | 2026-07-10 | Team 8 | Gap analysis vs reference doc — added EPIC-06, US-021 to US-026    |
