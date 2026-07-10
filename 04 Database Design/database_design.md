# Database Design

## Project
AI Knowledge Discovery & Decision Assistant

## Database Platform
- SQLite for relational metadata and transactional data
- Chroma for vector embeddings and semantic search

## Design Goals
- Store users, uploaded documents, processing metadata, extracted entities, and chat sessions.
- Support semantic search with vector embeddings.
- Maintain auditability for document processing and interactions.
- Support multi-document analysis, citation, and retrieval.

## Logical Data Model
### Core Entities
- users
- documents
- document_chunks
- document_entities
- document_topics
- chat_sessions
- chat_messages
- retrieval_sources

### Relationships
- One user can upload many documents.
- One document has many chunks, entities, and topics.
- One chat session contains many messages.
- One message can reference many retrieval sources.

## Core Tables

### users
| Column | Type | Constraints | Description |
|---|---|---|---|
| user_id | UUID | PK | Unique user identifier |
| email | VARCHAR(255) | UNIQUE, NOT NULL | Authenticated email |
| display_name | VARCHAR(200) |  | User display name |
| auth_provider | VARCHAR(50) | NOT NULL | Google or GitHub |
| created_at | TIMESTAMP | NOT NULL | Account creation time |

### documents
| Column | Type | Constraints | Description |
|---|---|---|---|
| document_id | UUID | PK | Unique document ID |
| user_id | UUID | FK → users.user_id | Owner of the document |
| file_name | VARCHAR(500) | NOT NULL | Original file name |
| file_type | VARCHAR(50) |  | pdf, docx, txt, etc. |
| file_path | TEXT |  | Local storage path |
| status | VARCHAR(30) | NOT NULL | Queued, Processing, Ready, Failed |
| upload_time | TIMESTAMP | NOT NULL | Upload timestamp |
| summary_text | TEXT |  | Auto-generated summary |
| metadata_json | JSON |  | Document metadata |

### document_chunks
| Column | Type | Constraints | Description |
|---|---|---|---|
| chunk_id | UUID | PK | Unique chunk ID |
| document_id | UUID | FK → documents.document_id | Parent document |
| chunk_index | INTEGER | NOT NULL | Order within document |
| chunk_text | TEXT | NOT NULL | Chunk content |
| page_ref | VARCHAR(100) |  | Page or section reference |
| embedding_ref | TEXT |  | Reference to the vector record stored in Chroma |
| created_at | TIMESTAMP | NOT NULL | Chunk creation time |

### document_entities
| Column | Type | Constraints | Description |
|---|---|---|---|
| entity_id | UUID | PK | Unique entity ID |
| document_id | UUID | FK → documents.document_id | Related document |
| entity_type | VARCHAR(100) | NOT NULL | Person, Organization, Date, etc. |
| entity_value | VARCHAR(500) | NOT NULL | Extracted entity value |
| confidence_score | NUMERIC(5,4) |  | Extraction confidence |

### document_topics
| Column | Type | Constraints | Description |
|---|---|---|---|
| topic_id | UUID | PK | Unique topic ID |
| document_id | UUID | FK → documents.document_id | Related document |
| topic_name | VARCHAR(200) | NOT NULL | Topic label |
| topic_score | NUMERIC(5,4) |  | Relevance score |

### chat_sessions
| Column | Type | Constraints | Description |
|---|---|---|---|
| session_id | UUID | PK | Conversation session identifier |
| user_id | UUID | FK → users.user_id | Owner of the session |
| session_name | VARCHAR(200) |  | Optional user-defined title |
| created_at | TIMESTAMP | NOT NULL | Creation time |

### chat_messages
| Column | Type | Constraints | Description |
|---|---|---|---|
| message_id | UUID | PK | Message identifier |
| session_id | UUID | FK → chat_sessions.session_id | Parent session |
| role | VARCHAR(20) | NOT NULL | user or assistant |
| message_text | TEXT | NOT NULL | User question or answer |
| created_at | TIMESTAMP | NOT NULL | Message time |

### retrieval_sources
| Column | Type | Constraints | Description |
|---|---|---|---|
| source_id | UUID | PK | Source identifier |
| message_id | UUID | FK → chat_messages.message_id | Related chat message |
| chunk_id | UUID | FK → document_chunks.chunk_id | Supporting chunk |
| citation_text | TEXT |  | Snippet used for answer grounding |
| similarity_score | NUMERIC(5,4) |  | Retrieval similarity score |

## Recommended Indexes
- idx_documents_user_id — list documents by owner
- idx_documents_status — track processing status
- idx_chunks_document_id — fetch chunks by document
- Chroma vector collection for semantic similarity search
- idx_entities_document_id — filter entities by document
- idx_messages_session_id — load conversation history

## ERD Diagram

```mermaid
erDiagram
    USERS ||--o{ DOCUMENTS : uploads
    DOCUMENTS ||--o{ DOCUMENT_CHUNKS : contains
    DOCUMENTS ||--o{ DOCUMENT_ENTITIES : has
    DOCUMENTS ||--o{ DOCUMENT_TOPICS : has
    USERS ||--o{ CHAT_SESSIONS : creates
    CHAT_SESSIONS ||--o{ CHAT_MESSAGES : contains
    CHAT_MESSAGES ||--o{ RETRIEVAL_SOURCES : references
    DOCUMENT_CHUNKS ||--o{ RETRIEVAL_SOURCES : supports

    USERS {
        uuid user_id PK
        string email
        string display_name
        string auth_provider
        timestamp created_at
    }

    DOCUMENTS {
        uuid document_id PK
        uuid user_id FK
        string file_name
        string file_type
        string file_path
        string status
        timestamp upload_time
        text summary_text
        json metadata_json
    }

    DOCUMENT_CHUNKS {
        uuid chunk_id PK
        uuid document_id FK
        int chunk_index
        text chunk_text
        string page_ref
        string embedding_ref
        timestamp created_at
    }

    DOCUMENT_ENTITIES {
        uuid entity_id PK
        uuid document_id FK
        string entity_type
        string entity_value
        numeric confidence_score
    }

    DOCUMENT_TOPICS {
        uuid topic_id PK
        uuid document_id FK
        string topic_name
        numeric topic_score
    }

    CHAT_SESSIONS {
        uuid session_id PK
        uuid user_id FK
        string session_name
        timestamp created_at
    }

    CHAT_MESSAGES {
        uuid message_id PK
        uuid session_id FK
        string role
        text message_text
        timestamp created_at
    }

    RETRIEVAL_SOURCES {
        uuid source_id PK
        uuid message_id FK
        uuid chunk_id FK
        text citation_text
        numeric similarity_score
    }
```

## Entity Relationship Summary
- A user uploads many documents.
- A document contains many chunks and entities.
- Each chunk can be retrieved and cited in many assistant responses.
- Each conversation message can point to multiple evidence sources.
