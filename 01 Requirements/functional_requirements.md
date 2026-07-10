# Functional Requirements Specification
## AI Knowledge Discovery & Decision Assistant

**Document ID:** FRS-001  
**Version:** 1.1  
**Date:** 2026-07-10  
**Status:** BASELINE  
**Author:** Team 8  
**Methodology:** Spec-Driven SDLC  

---

## 1. Introduction

### 1.1 Purpose
This document defines the functional requirements for the **AI Knowledge Discovery & Decision Assistant (AKDDA)** — an AI-powered enterprise application that ingests documents, builds semantic understanding, and assists users in making informed decisions through natural language interaction.

### 1.2 Scope
The system enables enterprise users to upload heterogeneous document types, query knowledge through natural language, retrieve semantically relevant content, detect conflicting information, generate summaries, and produce executive-ready insights with full source citations.

### 1.3 Document Conventions
All requirements follow the ID scheme: `FR-XXX` (Functional Requirement).  
Priority levels: **MUST** (mandatory) | **SHOULD** (high value) | **COULD** (nice to have).  
All FR-IDs are stable and referenced in the Traceability Matrix.

### 1.4 Definitions and Acronyms

| Term     | Definition                                                          |
|----------|---------------------------------------------------------------------|
| AKDDA    | AI Knowledge Discovery & Decision Assistant                         |
| LLM      | Large Language Model                                                |
| RAG      | Retrieval-Augmented Generation                                      |
| NLP      | Natural Language Processing                                         |
| Vector DB| Vector database storing semantic embeddings                         |
| Embedding| Numerical vector representation of text capturing semantic meaning  |
| Chunk    | A sub-section of a document used as the unit of indexing/retrieval  |
| Entity   | Named people, organisations, dates, policies, or concepts extracted |
| NER      | Named Entity Recognition                                            |

---

## 2. System Overview

The AKDDA follows a 12-step functional pipeline derived from the system's functional flow diagram:

```
[1] Upload → [2] Parse → [3] Entity Extract → [4] Embed
      ↓
[5] Index → [7] Query → [6] Semantic Search → [8] RAG Retrieve
      ↓
[9] LLM Reason → [10] Conflict Detect → [11] Summary + Cite → [12] Human Review
```

---

## 3. Actors / Personas

| Actor ID | Actor Name          | Description                                                  |
|----------|---------------------|--------------------------------------------------------------|
| ACT-001  | Business Analyst    | Primary user; uploads documents, asks questions, reviews insights |
| ACT-002  | Executive           | Consumes executive summaries and decision recommendations    |
| ACT-003  | Knowledge Manager   | Manages document library, access controls, and data quality  |
| ACT-004  | System Administrator| Manages platform configuration, users, and infrastructure    |
| ACT-005  | AI/LLM System       | Automated actor performing parsing, embedding, and reasoning |

---

## 4. Functional Requirements

### EPIC-01: Document Ingestion & Management

---

#### FR-001 — Document Upload

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-001                                                                 |
| **Epic**        | EPIC-01: Document Ingestion & Management                               |
| **Flow Step**   | Step 1 — User Uploads Documents                                        |
| **Actor**       | ACT-001 Business Analyst, ACT-003 Knowledge Manager                    |
| **Priority**    | MUST                                                                   |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall allow authenticated users to upload documents in multiple formats including PDF, DOCX, XLSX, PPTX, TXT, CSV, MSG (email), and image-based PDFs.

**Acceptance Criteria:**
- AC-FR-001-1: The system accepts files of type: `.pdf`, `.docx`, `.doc`, `.xlsx`, `.xls`, `.pptx`, `.ppt`, `.txt`, `.csv`, `.msg`, `.eml`.
- AC-FR-001-2: Maximum single file size is 100 MB; maximum batch upload is 500 MB.
- AC-FR-001-3: The system displays an upload progress indicator.
- AC-FR-001-4: Upon successful upload, the system assigns a unique Document ID (`DOC-XXXXX`) and confirms with a success notification.
- AC-FR-001-5: Duplicate documents (same name + hash) shall prompt the user with an option to version or replace.
- AC-FR-001-6: Failed uploads return a descriptive error message without data loss.

**Business Rules:**
- BR-FR-001-1: Only authenticated users may upload documents.
- BR-FR-001-2: Documents are scoped to the user's assigned workspace/project.

---

#### FR-002 — AI Document Processing & Parsing

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-002                                                                 |
| **Epic**        | EPIC-01: Document Ingestion & Management                               |
| **Flow Step**   | Step 2 — AI Document Processing & Parsing                             |
| **Actor**       | ACT-005 AI/LLM System                                                  |
| **Priority**    | MUST                                                                   |
| **Status**      | APPROVED                                                               |

**Description:**  
Upon upload, the system shall automatically parse and extract structured content from documents including text, tables, images (via OCR), and document structure (headings, sections, page numbers).

**Acceptance Criteria:**
- AC-FR-002-1: Text extraction accuracy shall be ≥ 95% for native PDF/DOCX files.
- AC-FR-002-2: Tables are extracted and stored with row/column structure preserved.
- AC-FR-002-3: Image-embedded text is extracted via OCR with ≥ 85% accuracy.
- AC-FR-002-4: Document structure (headings, sections) is preserved as metadata.
- AC-FR-002-5: Each document is split into semantic chunks (200–500 tokens each) with overlap.
- AC-FR-002-6: Parsing status is visible to the user (Queued → Processing → Complete → Failed).
- AC-FR-002-7: Processing completes within 60 seconds for documents up to 50 pages.

---

#### FR-003 — Metadata & Entity Extraction

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-003                                                                 |
| **Epic**        | EPIC-01: Document Ingestion & Management                               |
| **Flow Step**   | Step 3 — Metadata & Entity Extraction (LLM)                           |
| **Actor**       | ACT-005 AI/LLM System                                                  |
| **Priority**    | MUST                                                                   |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall use an LLM to automatically extract metadata, named entities, key topics, relationships, and important concepts from each processed document.

**Acceptance Criteria:**
- AC-FR-003-1: Named entities extracted include: Person, Organisation, Date, Location, Policy Reference, Project Name, Financial Figure.
- AC-FR-003-2: Key topics (up to 10 per document) are identified and stored as searchable tags.
- AC-FR-003-3: Document-level summary (≤ 200 words) is auto-generated per document.
- AC-FR-003-4: Entity relationships (e.g., "Policy X governs Process Y") are captured where inferable.
- AC-FR-003-5: All extracted metadata is stored alongside the document and searchable.
- AC-FR-003-6: Users can view and manually correct extracted metadata via the document detail screen.

---

#### FR-004 — Vector Embedding Generation

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-004                                                                 |
| **Epic**        | EPIC-01: Document Ingestion & Management                               |
| **Flow Step**   | Step 4 — Vector Embedding Generation                                   |
| **Actor**       | ACT-005 AI/LLM System                                                  |
| **Priority**    | MUST                                                                   |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall convert each document chunk into a high-dimensional vector embedding using a pre-trained embedding model to capture semantic meaning.

**Acceptance Criteria:**
- AC-FR-004-1: Each chunk is embedded using a configurable embedding model (default: text-embedding-ada-002 or equivalent).
- AC-FR-004-2: Embeddings are generated for all chunks within 5 minutes of document parsing completion.
- AC-FR-004-3: Embedding dimensionality is consistent across all documents in a workspace.
- AC-FR-004-4: Re-embedding is triggered automatically when the embedding model is changed.

---

#### FR-005 — Enterprise Knowledge Index

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-005                                                                 |
| **Epic**        | EPIC-01: Document Ingestion & Management                               |
| **Flow Step**   | Step 5 — Enterprise Knowledge Index                                    |
| **Actor**       | ACT-005 AI/LLM System, ACT-003 Knowledge Manager                       |
| **Priority**    | MUST                                                                   |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall store relational metadata and document lifecycle information in SQLite, while storing chunk embeddings and semantic indexes in Chroma, to support a scalable and secure knowledge index for fast semantic retrieval.

**Acceptance Criteria:**
- AC-FR-005-1: The index supports at least 10 million chunks per workspace.
- AC-FR-005-2: Index query response time is ≤ 500 ms for semantic search (p95).
- AC-FR-005-3: Data in the index is encrypted at rest (AES-256).
- AC-FR-005-4: The Knowledge Manager can view index statistics (document count, chunk count, last updated).
- AC-FR-005-5: Documents can be deleted from the index, removing all associated chunks, embeddings, and metadata.
- AC-FR-005-6: The index supports multi-workspace isolation (workspace A cannot access workspace B's data).

---

### EPIC-02: Natural Language Query & Retrieval

---

#### FR-006 — Semantic Search (Vector Search)

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-006                                                                 |
| **Epic**        | EPIC-02: Natural Language Query & Retrieval                            |
| **Flow Step**   | Step 6 — Semantic Search (Vector Search)                               |
| **Actor**       | ACT-005 AI/LLM System                                                  |
| **Priority**    | MUST                                                                   |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall perform semantic vector search against the knowledge index to identify the most relevant document chunks for a given user query, using cosine similarity or equivalent distance metric.

**Acceptance Criteria:**
- AC-FR-006-1: Semantic search returns the top-K most relevant chunks (K configurable, default 10).
- AC-FR-006-2: Each returned chunk includes its similarity score, source document ID, page/section reference.
- AC-FR-006-3: Search supports filtering by document type, date range, topic tag, and author.
- AC-FR-006-4: Search latency is ≤ 500 ms (p95) for indexes up to 1 million chunks.
- AC-FR-006-5: Hybrid search (semantic + keyword) is supported to improve precision for exact-term queries.

---

#### FR-007 — Natural Language Question Interface

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-007                                                                 |
| **Epic**        | EPIC-02: Natural Language Query & Retrieval                            |
| **Flow Step**   | Step 7 — User Asks Natural Language Question                           |
| **Actor**       | ACT-001 Business Analyst, ACT-002 Executive                            |
| **Priority**    | MUST                                                                   |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall provide a conversational chat interface where users can ask questions in natural language about the ingested knowledge base. The interface shall maintain conversation context across turns.

**Acceptance Criteria:**
- AC-FR-007-1: Users can type free-text questions up to 2,000 characters.
- AC-FR-007-2: The interface supports multi-turn conversation with context retention (minimum 10 prior turns).
- AC-FR-007-3: The system responds within 10 seconds end-to-end for standard queries.
- AC-FR-007-4: Users can scope queries to specific documents, document types, or date ranges using filters.
- AC-FR-007-5: Conversation history is persisted per user session and retrievable.
- AC-FR-007-6: Users can provide follow-up questions that reference previous answers (e.g., "Expand on point 2").
- AC-FR-007-7: The interface supports keyboard accessibility (WCAG 2.1 AA).

---

#### FR-008 — Relevant Context Retrieval (RAG)

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-008                                                                 |
| **Epic**        | EPIC-02: Natural Language Query & Retrieval                            |
| **Flow Step**   | Step 8 — Relevant Context Retrieval (RAG)                              |
| **Actor**       | ACT-005 AI/LLM System                                                  |
| **Priority**    | MUST                                                                   |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall implement a Retrieval-Augmented Generation (RAG) pipeline that assembles the top retrieved chunks into a coherent context window, which is passed to the LLM for answer generation.

**Acceptance Criteria:**
- AC-FR-008-1: Context window assembles top-K chunks respecting the LLM's token limit.
- AC-FR-008-2: Chunks are ranked and de-duplicated before context assembly.
- AC-FR-008-3: Each chunk in the context retains its source document reference.
- AC-FR-008-4: If insufficient relevant context is found (similarity below threshold), the system notifies the user rather than hallucinating an answer.
- AC-FR-008-5: The RAG pipeline supports re-ranking (cross-encoder or LLM-based) to improve relevance.

---

### EPIC-03: AI Reasoning & Insight Generation

---

#### FR-009 — LLM Reasoning & Knowledge Synthesis

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-009                                                                 |
| **Epic**        | EPIC-03: AI Reasoning & Insight Generation                             |
| **Flow Step**   | Step 9 — LLM Reasoning & Knowledge Synthesis                          |
| **Actor**       | ACT-005 AI/LLM System                                                  |
| **Priority**    | MUST                                                                   |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall use an LLM to reason over the assembled context, synthesise information from multiple sources, and generate accurate, coherent, and grounded answers to user questions.

**Acceptance Criteria:**
- AC-FR-009-1: Generated answers are grounded strictly in retrieved context (no unsupported claims).
- AC-FR-009-2: When the answer spans multiple documents, the system synthesises a unified response.
- AC-FR-009-3: The LLM is prompted to express uncertainty when evidence is insufficient or ambiguous.
- AC-FR-009-4: Answers are structured with: Summary → Key Points → Source Citations.
- AC-FR-009-5: Response token length is configurable (default 500 tokens, max 2,000 tokens).
- AC-FR-009-6: LLM model is configurable by the System Administrator (e.g., GPT-4o, Claude 3, Llama 3).

---

#### FR-010 — Conflict Detection & Recommendation Engine

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-010                                                                 |
| **Epic**        | EPIC-03: AI Reasoning & Insight Generation                             |
| **Flow Step**   | Step 10 — Conflict Detection & Recommendation Engine                  |
| **Actor**       | ACT-005 AI/LLM System                                                  |
| **Priority**    | MUST                                                                   |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall automatically identify conflicting or contradictory statements across retrieved documents, assess confidence levels, and generate actionable recommendations for resolving conflicts or making decisions.

**Acceptance Criteria:**
- AC-FR-010-1: Conflicting facts between documents are detected and flagged in the response (e.g., "Document A states X; Document B states Y — these conflict").
- AC-FR-010-2: Each conflict is presented with the source documents, page/section references, and conflicting excerpts.
- AC-FR-010-3: The system provides a confidence score (0–100%) for each assertion.
- AC-FR-010-4: At least 2 actionable next-step recommendations are generated per response where applicable.
- AC-FR-010-5: Recommendations cite the supporting evidence from source documents.
- AC-FR-010-6: The conflict detection threshold is configurable by the Knowledge Manager.

---

#### FR-011 — AI-Generated Summary with Source Citations

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-011                                                                 |
| **Epic**        | EPIC-03: AI Reasoning & Insight Generation                             |
| **Flow Step**   | Step 11 — AI Generated Summary with Sources                           |
| **Actor**       | ACT-005 AI/LLM System, ACT-001 Business Analyst                        |
| **Priority**    | MUST                                                                   |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall generate concise summaries of findings with inline citations linking every claim to its source document, page number, and section. Users shall be able to export summaries as PDF or DOCX.

**Acceptance Criteria:**
- AC-FR-011-1: Every factual claim in a summary includes an inline citation `[DOC-XXXXX, p.N]`.
- AC-FR-011-2: Citations are clickable and open the source document at the referenced location.
- AC-FR-011-3: Summary length is configurable: Brief (≤ 150 words), Standard (≤ 500 words), Detailed (≤ 1,500 words).
- AC-FR-011-4: Summaries can be exported as PDF and DOCX.
- AC-FR-011-5: An "Executive Summary" format (≤ 1 page) is available as a dedicated output type.
- AC-FR-011-6: Summaries include a structured "Key Findings", "Conflicts Identified", and "Recommended Next Steps" section.

---

### EPIC-04: Human Review & Decision Support

---

#### FR-012 — Human Review & Decision Support Interface

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-012                                                                 |
| **Epic**        | EPIC-04: Human Review & Decision Support                               |
| **Flow Step**   | Step 12 — Human Review & Decision Support                             |
| **Actor**       | ACT-001 Business Analyst, ACT-002 Executive                            |
| **Priority**    | MUST                                                                   |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall provide a structured review interface where users can validate AI-generated insights, annotate findings, accept or reject recommendations, and record final decisions with an audit trail.

**Acceptance Criteria:**
- AC-FR-012-1: Users can annotate any AI-generated insight with free-text comments.
- AC-FR-012-2: Users can mark recommendations as: Accepted / Rejected / Deferred / Needs Clarification.
- AC-FR-012-3: All user decisions are timestamped and attributed to the user (audit trail).
- AC-FR-012-4: The decision record can be exported alongside the supporting summary as a combined report.
- AC-FR-012-5: Users can share a decision report with other users within the workspace via email or link.
- AC-FR-012-6: Decisions are versioned — users can view the history of decisions on a topic.

---

### EPIC-05: Administration & Security

---

#### FR-013 — User Authentication & Access Control

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-013                                                                 |
| **Epic**        | EPIC-05: Administration & Security                                     |
| **Flow Step**   | Cross-cutting — Security                                               |
| **Actor**       | ACT-004 System Administrator, All Actors                               |
| **Priority**    | MUST                                                                   |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall enforce authentication and role-based access control (RBAC) for all users and resources.

**Acceptance Criteria:**
- AC-FR-013-1: Authentication via SSO (SAML 2.0 / OAuth 2.0 / OIDC) and local username/password.
- AC-FR-013-2: Roles defined: Admin, Knowledge Manager, Analyst, Executive (read-only).
- AC-FR-013-3: Role permissions are enforced at API level — not just UI level.
- AC-FR-013-4: Failed login attempts trigger lockout after 5 consecutive failures.
- AC-FR-013-5: JWT tokens expire after 60 minutes; refresh tokens expire after 8 hours.
- AC-FR-013-6: All access events are logged in the audit trail.

---

#### FR-014 — Audit Trail & Activity Logging

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-014                                                                 |
| **Epic**        | EPIC-05: Administration & Security                                     |
| **Flow Step**   | Cross-cutting — Governance                                             |
| **Actor**       | ACT-004 System Administrator                                           |
| **Priority**    | MUST                                                                   |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall maintain a comprehensive, tamper-evident audit trail of all user actions and system events.

**Acceptance Criteria:**
- AC-FR-014-1: All document uploads, deletes, queries, and exports are logged with user ID, timestamp, and action detail.
- AC-FR-014-2: Audit logs are immutable (append-only) and retained for a minimum of 12 months.
- AC-FR-014-3: Administrators can search and filter audit logs by user, action type, and date range.
- AC-FR-014-4: Audit logs can be exported as CSV.


### EPIC-06: Workspace & Collaboration Management

---

#### FR-015 — Workspace & Project Management

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-015                                                                 |
| **Epic**        | EPIC-06: Workspace & Collaboration Management                          |
| **Flow Step**   | Cross-cutting — Multi-tenancy                                          |
| **Actor**       | ACT-003 Knowledge Manager, ACT-004 System Administrator                |
| **Priority**    | MUST                                                                   |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall support the creation and management of isolated workspaces (projects) so that document collections, queries, and decisions are scoped per team or initiative. Each workspace maintains strict data isolation from other workspaces.

**Acceptance Criteria:**
- AC-FR-015-1: Administrators and Knowledge Managers can create, rename, and archive workspaces.
- AC-FR-015-2: Each workspace has a unique ID (`WS-XXXXX`) and a display name.
- AC-FR-015-3: Users are assigned to one or more workspaces with workspace-level role permissions.
- AC-FR-015-4: Documents, indexes, queries, and decisions are fully isolated per workspace.
- AC-FR-015-5: A user can switch between their assigned workspaces from the navigation header.
- AC-FR-015-6: Archiving a workspace disables document upload and queries but retains data.
- AC-FR-015-7: Workspace usage statistics (document count, storage, active users) are visible to the Knowledge Manager.

**Business Rules:**
- BR-FR-015-1: A user cannot access any workspace they have not been explicitly assigned to.
- BR-FR-015-2: Workspace deletion requires System Administrator role and explicit confirmation.

---

#### FR-016 — Document Version Management

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-016                                                                 |
| **Epic**        | EPIC-06: Workspace & Collaboration Management                          |
| **Flow Step**   | Step 1 — User Uploads Documents (Extension)                            |
| **Actor**       | ACT-001 Business Analyst, ACT-003 Knowledge Manager                    |
| **Priority**    | SHOULD                                                                 |
| **Status**      | APPROVED                                                               |

**Description:**  
When a document with the same name or content hash is uploaded to a workspace where it already exists, the system shall create a new version rather than replacing the original, maintaining a complete version history.

**Acceptance Criteria:**
- AC-FR-016-1: Uploading a duplicate document (same name or hash match) presents options: Create New Version or Replace.
- AC-FR-016-2: Each document version is assigned a version number (`v1`, `v2`, etc.) appended to the Document ID.
- AC-FR-016-3: All versions of a document are accessible from the document detail page.
- AC-FR-016-4: The knowledge index uses the latest version by default; users can query against a specific version.
- AC-FR-016-5: Users can view a diff summary between two versions (what was added/removed at the section level).
- AC-FR-016-6: Older versions can be archived but not permanently deleted without Knowledge Manager role.

**Business Rules:**
- BR-FR-016-1: Only one version of a document is active in the index at a time (default: latest).
- BR-FR-016-2: Version history is retained for the lifetime of the workspace.

---

#### FR-017 — Related Knowledge Discovery

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-017                                                                 |
| **Epic**        | EPIC-06: Workspace & Collaboration Management                          |
| **Flow Step**   | Step 6 — Semantic Search (Extension)                                   |
| **Actor**       | ACT-001 Business Analyst, ACT-002 Executive                            |
| **Priority**    | SHOULD                                                                 |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall proactively surface related documents, topics, and entities that are semantically connected to the user's current query or open document, enabling exploratory knowledge discovery beyond direct question-answering.

**Acceptance Criteria:**
- AC-FR-017-1: After each answer, the system displays a "Related Knowledge" panel showing up to 5 related document sections ranked by semantic similarity.
- AC-FR-017-2: Related items display their document name, section, and a relevance score.
- AC-FR-017-3: Clicking a related item opens a summary of that section with citation.
- AC-FR-017-4: Users can navigate a knowledge graph view showing entity relationships across documents.
- AC-FR-017-5: The system highlights when the same entity (e.g., a policy or project) appears across multiple documents.
- AC-FR-017-6: Users can pin related items to their current session for reference.

---

#### FR-018 — Notification & Alert Management

| Field           | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **ID**          | FR-018                                                                 |
| **Epic**        | EPIC-06: Workspace & Collaboration Management                          |
| **Flow Step**   | Cross-cutting — Collaboration                                          |
| **Actor**       | ACT-001 Business Analyst, ACT-003 Knowledge Manager, ACT-004 System Administrator |
| **Priority**    | SHOULD                                                                 |
| **Status**      | APPROVED                                                               |

**Description:**  
The system shall provide in-app and email notifications for key events including document processing completion, conflict detection alerts, shared report access, and workspace activity summaries.

**Acceptance Criteria:**
- AC-FR-018-1: Users receive an in-app notification when document batch processing completes.
- AC-FR-018-2: Users receive an alert when a new conflict is detected in a workspace they belong to.
- AC-FR-018-3: Users receive a notification when a decision report is shared with them.
- AC-FR-018-4: Knowledge Managers receive a weekly workspace activity digest (document count, query count, conflicts detected).
- AC-FR-018-5: All notification preferences (in-app / email / off) are configurable per user per notification type.
- AC-FR-018-6: System Administrators can view a notification delivery log for audit purposes.

---

## 5. Functional Requirements Summary Matrix

| FR ID  | Name                                 | Epic     | Priority | Flow Step    | Actor(s)                     |
|--------|--------------------------------------|----------|----------|--------------|------------------------------|
| FR-001 | Document Upload                      | EPIC-01  | MUST     | Step 1       | ACT-001, ACT-003             |
| FR-002 | AI Document Processing & Parsing     | EPIC-01  | MUST     | Step 2       | ACT-005                      |
| FR-003 | Metadata & Entity Extraction         | EPIC-01  | MUST     | Step 3       | ACT-005                      |
| FR-004 | Vector Embedding Generation          | EPIC-01  | MUST     | Step 4       | ACT-005                      |
| FR-005 | Enterprise Knowledge Index           | EPIC-01  | MUST     | Step 5       | ACT-005, ACT-003             |
| FR-006 | Semantic Search (Vector Search)      | EPIC-02  | MUST     | Step 6       | ACT-005                      |
| FR-007 | Natural Language Question Interface  | EPIC-02  | MUST     | Step 7       | ACT-001, ACT-002             |
| FR-008 | Relevant Context Retrieval (RAG)     | EPIC-02  | MUST     | Step 8       | ACT-005                      |
| FR-009 | LLM Reasoning & Knowledge Synthesis  | EPIC-03  | MUST     | Step 9       | ACT-005                      |
| FR-010 | Conflict Detection & Recommendations | EPIC-03  | MUST     | Step 10      | ACT-005                      |
| FR-011 | AI Summary with Source Citations     | EPIC-03  | MUST     | Step 11      | ACT-005, ACT-001             |
| FR-012 | Human Review & Decision Support      | EPIC-04  | MUST     | Step 12      | ACT-001, ACT-002             |
| FR-013 | User Authentication & Access Control | EPIC-05  | MUST     | Cross-cut    | ACT-004, All                 |
| FR-014 | Audit Trail & Activity Logging       | EPIC-05  | MUST     | Cross-cut    | ACT-004                      |
| FR-015 | Workspace & Project Management       | EPIC-06  | MUST     | Cross-cut    | ACT-003, ACT-004             |
| FR-016 | Document Version Management          | EPIC-06  | SHOULD   | Step 1 Ext.  | ACT-001, ACT-003             |
| FR-017 | Related Knowledge Discovery          | EPIC-06  | SHOULD   | Step 6 Ext.  | ACT-001, ACT-002             |
| FR-018 | Notification & Alert Management      | EPIC-06  | SHOULD   | Cross-cut    | ACT-001, ACT-003, ACT-004    |

---

## 6. Gap Analysis Summary

The following gaps were identified by comparing the reference document (`1.Functional_Requirement.odt`) against the initial baseline (v1.0):

| Gap ID  | Source          | Gap Description                                             | Resolution         |
|---------|-----------------|-------------------------------------------------------------|--------------------|
| GAP-001 | Reference doc   | Workspace/project scoping only in Business Rules, not a FR  | Added FR-015        |
| GAP-002 | Reference doc   | Document versioning only in AC-FR-001-5, not a full FR      | Added FR-016        |
| GAP-003 | Case Study      | Related knowledge discovery not explicitly specified        | Added FR-017        |
| GAP-004 | Case Study      | No notification/alert mechanism defined                     | Added FR-018        |
| GAP-005 | User Stories    | No US covering workspace management (FR-015)               | Added US-021, US-022|
| GAP-006 | User Stories    | No US covering document versioning (FR-016)                | Added US-023        |
| GAP-007 | User Stories    | No US covering related knowledge discovery (FR-017)        | Added US-024        |
| GAP-008 | User Stories    | No US covering notification preferences (FR-018)           | Added US-025, US-026|

---

## 7. Revision History

| Version | Date       | Author | Description                                                    |
|---------|------------|--------|----------------------------------------------------------------|
| 1.0     | 2026-07-10 | Team 8 | Initial baseline — 14 FRs across 5 Epics                      |
| 1.1     | 2026-07-10 | Team 8 | Gap analysis vs reference doc — added EPIC-06, FR-015 to FR-018 |
