# Functional Specification
## AI Knowledge Discovery & Decision Assistant (AKDDA)

**Document ID:** FS-001  
**Version:** 1.0  
**Date:** 2026-07-10  
**Status:** DRAFT  
**Purpose:** Provide a precise, implementation-ready specification for the AKDDA platform.

---

## 1. Product Overview

The AKDDA platform enables users to ingest documents, extract knowledge, store semantic indexes, and interact with the system through natural-language conversations. The solution must support document upload, processing, indexing, retrieval, evidence-backed answers, conflict detection, and review workflows.

### 1.1 Goals
- Allow users to upload and process heterogeneous business documents.
- Build a searchable knowledge layer over document content and metadata.
- Support natural-language querying with grounded, cited responses.
- Detect inconsistencies across sources and present them clearly.
- Provide a clean modular foundation for future implementation and code generation.

### 1.2 Non-Goals
- The platform is not a general-purpose LLM chat application.
- The initial version does not target multi-tenant enterprise administration beyond basic workspace isolation.
- The platform does not require full collaborative editing features in v1.

---

## 2. Scope

### 2.1 In Scope
- Document ingestion and processing
- Metadata and entity extraction
- Chunking and embedding generation
- Semantic retrieval and chat-based interaction
- Citation and evidence display
- Conflict detection and recommendation support
- Basic user/session/document lifecycle management

### 2.2 Out of Scope
- Advanced permissions matrix beyond role-based workspace access
- Complex document collaboration workflows
- Full enterprise analytics and dashboarding
- Multi-region deployment orchestration

---

## 3. Actors and Roles

| Role | Description |
|---|---|
| Business Analyst | Primary end user; uploads documents, asks questions, reviews insights |
| Executive | Reviews executive summaries and decision-ready outputs |
| Knowledge Manager | Maintains document library, tags, quality, and index health |
| System Administrator | Manages configuration, users, and platform operations |
| AI Processing Service | Automated backend service that parses, indexes, retrieves, and reasons |

---

## 4. System Architecture Summary

### 4.1 Runtime Layers
1. Presentation Layer
   - React-based web UI
2. Application Layer
   - FastAPI-based backend services
3. Processing Layer
   - Parsing, OCR, chunking, metadata extraction, embedding generation
4. Data Layer
   - SQLite for relational data
   - Chroma for vector storage and semantic retrieval
5. AI Layer
   - Ollama-based LLM and embedding models

### 4.2 Core Data Flow
1. Upload documents
2. Validate file format and size
3. Persist document metadata in SQLite
4. Parse and extract content
5. Chunk content and generate embeddings
6. Store embeddings in Chroma
7. Create searchable knowledge entries
8. Answer user questions with retrieval and citations
9. Present conflicts and recommendations

---

## 5. Functional Modules

### 5.1 Document Intake Module

#### Purpose
Accept and validate uploaded files and maintain their lifecycle state.

#### Responsibilities
- Validate supported file types and size limits
- Store files in local storage
- Create database record for each document
- Track status: queued, processing, ready, failed
- Support duplicate detection and replacement/versioning

#### Inputs
- File upload payload
- User identity
- Workspace context

#### Outputs
- Document record
- Processing job created
- Status update and notifications

#### Validation Rules
- File extension must be in the supported list
- File size must be <= 100 MB per file
- Batch upload size must be <= 500 MB
- Duplicate records are detected using file hash and name

---

### 5.2 Document Processing Module

#### Purpose
Parse and transform uploaded documents into structured content.

#### Responsibilities
- Extract text from PDF, DOCX, TXT, PPTX, XLSX, CSV, email, and image-based content
- Preserve document structure where possible
- Generate semantic chunks from content
- Normalize content for downstream analysis

#### Inputs
- Uploaded document artifact
- Processing configuration

#### Outputs
- Parsed text
- Structured content blocks
- Chunked content
- Processing status updates

#### Validation Rules
- Native documents must be parsed with >= 95% text extraction accuracy target
- OCR must achieve >= 85% accuracy for image-based content
- Documents over 50 pages must be processed asynchronously with progress tracking

---

### 5.3 Metadata and Enrichment Module

#### Purpose
Extract metadata, entities, topics, and summaries from processed content.

#### Responsibilities
- Extract named entities
- Identify key topics
- Generate a short summary
- Detect relationships where inferable
- Persist enrichment results

#### Inputs
- Parsed text and document metadata

#### Outputs
- Metadata record
- Entity records
- Topic records
- Summary text

#### Validation Rules
- Summary length should be <= 200 words
- Entity extraction support includes person, organization, date, location, policy reference, project name, and financial figure
- Enrichment results must be editable by authorized users

---

### 5.4 Embedding and Index Module

#### Purpose
Create searchable semantic indexes from document chunks.

#### Responsibilities
- Generate embeddings for each chunk
- Store chunk metadata in SQLite
- Store embeddings and vector references in Chroma
- Maintain chunk-to-document relationship
- Support re-indexing when model configuration changes

#### Inputs
- Chunked content
- Embedding model configuration

#### Outputs
- Chunk record with embedding reference
- Chroma vector record
- Search index metadata

#### Validation Rules
- Embedding reference must be persisted in SQLite
- Chroma record must be retrievable using the same reference
- Each document chunk must have a unique chunk identifier
- Embedding model must be configurable

---

### 5.5 Retrieval and Query Module

#### Purpose
Handle natural-language question answering with grounded evidence.

#### Responsibilities
- Accept user questions
- Retrieve semantically similar chunks
- Apply filters for document type, date range, topic, author, and workspace
- Compose answers using retrieved evidence
- Support follow-up questions in conversation context

#### Inputs
- User query
- Session context
- Active filters
- Retrieved evidence set

#### Outputs
- Answer text
- Evidence citations
- Source references
- Confidence indicators

#### Validation Rules
- Query response time target is <= 10 seconds for standard queries
- Response must include citations to supporting chunks
- If no relevant evidence is found, the system must state that clearly
- Filters must be enforced in retrieval logic

---

### 5.6 Conversation and Context Module

#### Purpose
Maintain multi-turn conversational interactions.

#### Responsibilities
- Persist chat sessions
- Store chat messages
- Track conversation turns
- Retain last N turns in context
- Support follow-up references and context reset

#### Inputs
- User prompt
- Session identifier
- Historical messages

#### Outputs
- Session state
- Updated chat history
- Context-aware answer

#### Validation Rules
- Minimum context retention target is 10 prior turns
- A new conversation can reset context
- Message history must be persisted per session

---

### 5.7 Insight and Reasoning Module

#### Purpose
Detect inconsistencies and generate decision-oriented insights.

#### Responsibilities
- Compare evidence across documents
- Flag conflicts and contradictions
- Generate next-step recommendations
- Summarize key findings

#### Inputs
- Retrieved evidence set
- Document metadata
- User question context

#### Outputs
- Conflict list
- Recommendation list
- Insight summary

#### Validation Rules
- Conflicts must include source references
- Recommendations must be grounded in retrieved evidence
- The system must clearly distinguish evidence from inference

---

### 5.8 Governance and Administration Module

#### Purpose
Support content stewardship and operational oversight.

#### Responsibilities
- Manage document lifecycle actions
- Track audit information
- Control indexing and deletion operations
- Provide visibility into collection health

#### Inputs
- Administrative commands
- Document lifecycle actions

#### Outputs
- Audit trail
- Deletion confirmation and execution
- Health and index statistics

#### Validation Rules
- Deleting a document must remove associated chunks, metadata, and references
- Administrative actions must be traceable
- Workspace isolation must be enforced

---

## 6. Data Model Specification

### 6.1 Entity Definitions

#### users
| Field | Type | Required | Description | Validation |
|---|---|---|---|---|
| user_id | UUID | Yes | Unique identifier | Must be unique |
| email | VARCHAR | Yes | User email | Must be valid email format |
| display_name | VARCHAR | No | Display name | Max 200 chars |
| auth_provider | VARCHAR | Yes | Auth system | Must be one of Google/GitHub |
| created_at | TIMESTAMP | Yes | Account creation time | Auto-generated |

#### documents
| Field | Type | Required | Description | Validation |
|---|---|---|---|---|
| document_id | UUID | Yes | Unique document identifier | Must be unique |
| user_id | UUID | Yes | Owning user | Must reference existing user |
| file_name | VARCHAR | Yes | Original file name | Max 500 chars |
| file_type | VARCHAR | No | File type | Must be supported type |
| file_path | TEXT | No | Stored file path | Must be readable path |
| status | VARCHAR | Yes | Processing status | Must be queued/processing/ready/failed |
| upload_time | TIMESTAMP | Yes | Upload time | Auto-generated |
| summary_text | TEXT | No | Auto-generated summary | Max 200 words |
| metadata_json | JSON | No | Structured metadata | Must be valid JSON |

#### document_chunks
| Field | Type | Required | Description | Validation |
|---|---|---|---|---|
| chunk_id | UUID | Yes | Unique chunk identifier | Must be unique |
| document_id | UUID | Yes | Parent document | Must reference existing document |
| chunk_index | INTEGER | Yes | Order in document | Must be >= 0 |
| chunk_text | TEXT | Yes | Chunk content | Must not be empty |
| page_ref | VARCHAR | No | Source page or section | Max 100 chars |
| embedding_ref | TEXT | No | Chroma vector reference | Must be non-empty if indexed |
| created_at | TIMESTAMP | Yes | Chunk creation time | Auto-generated |

#### document_entities
| Field | Type | Required | Description | Validation |
|---|---|---|---|---|
| entity_id | UUID | Yes | Unique entity identifier | Must be unique |
| document_id | UUID | Yes | Parent document | Must reference existing document |
| entity_type | VARCHAR | Yes | Entity category | Must be non-empty |
| entity_value | VARCHAR | Yes | Entity value | Must be non-empty |
| confidence_score | NUMERIC | No | Confidence score | Must be between 0 and 1 |

#### document_topics
| Field | Type | Required | Description | Validation |
|---|---|---|---|---|
| topic_id | UUID | Yes | Unique topic identifier | Must be unique |
| document_id | UUID | Yes | Parent document | Must reference existing document |
| topic_name | VARCHAR | Yes | Topic label | Must be non-empty |
| topic_score | NUMERIC | No | Topic relevance | Must be between 0 and 1 |

#### chat_sessions
| Field | Type | Required | Description | Validation |
|---|---|---|---|---|
| session_id | UUID | Yes | Session identifier | Must be unique |
| user_id | UUID | Yes | Session owner | Must reference existing user |
| session_name | VARCHAR | No | Optional session title | Max 200 chars |
| created_at | TIMESTAMP | Yes | Session creation time | Auto-generated |

#### chat_messages
| Field | Type | Required | Description | Validation |
|---|---|---|---|---|
| message_id | UUID | Yes | Message identifier | Must be unique |
| session_id | UUID | Yes | Parent session | Must reference existing session |
| role | VARCHAR | Yes | Sender role | Must be user/assistant/system |
| message_text | TEXT | Yes | Message content | Must not be empty |
| created_at | TIMESTAMP | Yes | Message time | Auto-generated |

#### retrieval_sources
| Field | Type | Required | Description | Validation |
|---|---|---|---|---|
| source_id | UUID | Yes | Source identifier | Must be unique |
| message_id | UUID | Yes | Referenced message | Must reference existing message |
| chunk_id | UUID | Yes | Supporting chunk | Must reference existing chunk |
| citation_text | TEXT | No | Evidence excerpt | Must not exceed practical size |
| similarity_score | NUMERIC | No | Similarity score | Must be between 0 and 1 |

---

## 7. Validation Logic Specification

### 7.1 File Validation
- Supported extension list: `.pdf`, `.docx`, `.doc`, `.xlsx`, `.xls`, `.pptx`, `.ppt`, `.txt`, `.csv`, `.msg`, `.eml`
- Unsupported files must be rejected with a clear message
- Duplicate detection uses file name + content hash

### 7.2 Document Status Rules
- Initial status: `queued`
- On processing start: `processing`
- On successful completion: `ready`
- On error: `failed`

### 7.3 Retrieval Rules
- Semantic retrieval uses embeddings from Chroma
- Retrieved evidence must be filtered to the active workspace
- Retrieved chunks must be ranked by relevance score
- Citation count should be visible to the user

### 7.4 Security Rules
- Only authenticated users may upload and query content
- Documents must be scoped to workspace or tenant context
- Sensitive operations must be logged

---

## 8. API and Service Contract Overview

### 8.1 Core Services
- `DocumentService`
- `ProcessingService`
- `EnrichmentService`
- `EmbeddingService`
- `RetrievalService`
- `ConversationService`
- `InsightService`
- `AdminService`

### 8.2 Suggested Endpoints
| Method | Path | Purpose |
|---|---|---|
| POST | `/documents/upload` | Upload one or more documents |
| GET | `/documents/{id}` | Retrieve document metadata |
| GET | `/documents/{id}/status` | Fetch document processing status |
| POST | `/documents/{id}/reprocess` | Retry failed processing |
| POST | `/chat/query` | Submit a natural-language question |
| GET | `/chat/sessions/{id}` | Retrieve session history |
| POST | `/chat/sessions` | Create a new conversation |
| GET | `/insights/conflicts` | Retrieve conflict analysis |

---

## 9. File Tree Structure

```text
AI Friday/
├── 01_Requirements/
│   ├── functional_requirements.md
│   ├── user_stories.md
│   ├── use_cases.md
│   ├── non_functional_requirements.md
│   ├── database_design.md
│   ├── database_design.html
│   ├── database_design.dbml
│   ├── ERD.svg
│   └── story_to_spec_decomposition.md
├── src/
│   ├── api/
│   │   ├── main.py
│   │   ├── routes/
│   │   │   ├── documents.py
│   │   │   ├── chat.py
│   │   │   └── admin.py
│   │   └── schemas/
│   │       ├── document.py
│   │       ├── chat.py
│   │       └── common.py
│   ├── services/
│   │   ├── document_service.py
│   │   ├── processing_service.py
│   │   ├── enrichment_service.py
│   │   ├── embedding_service.py
│   │   ├── retrieval_service.py
│   │   ├── conversation_service.py
│   │   └── insight_service.py
│   ├── models/
│   │   ├── sqlite_models.py
│   │   └── vector_models.py
│   ├── repositories/
│   │   ├── document_repository.py
│   │   ├── chat_repository.py
│   │   └── audit_repository.py
│   ├── integrations/
│   │   ├── ollama_client.py
│   │   └── chroma_client.py
│   └── utils/
│       ├── file_utils.py
│       ├── validation.py
│       └── logging.py
├── tests/
│   ├── test_documents.py
│   ├── test_retrieval.py
│   ├── test_chat.py
│   ├── test_insights.py
│   └── test_admin.py
├── data/
│   ├── uploads/
│   ├── processed/
│   └── seeds/
├── docs/
│   └── architecture.md
└── README.md
```

---

## 10. Code-Generation Readiness Notes

The specification is structured to support code generation by ensuring:

- each module has a clear purpose and responsibility
- each data entity has explicit fields and validation rules
- workflows are broken into deterministic steps
- API contracts are defined at a high level
- the file structure is organized for implementation

### 10.1 Implementation Guidance
- Backend services should be implemented as thin orchestration layers
- Repositories should encapsulate SQLite and Chroma access
- Business rules should be validated in service or schema layers
- Errors should be normalized and surfaced consistently

---

## 11. Acceptance Summary

The platform is considered ready for implementation when:
- document upload and processing workflows are executable end-to-end
- queries return grounded answers with citations
- conflicts are surfaced with traceable evidence
- CRUD and lifecycle behaviors are covered by tests
- the system can be built using the proposed folder structure and services
