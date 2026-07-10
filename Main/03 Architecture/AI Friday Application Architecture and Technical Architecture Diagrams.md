# Application Architecture and Technical Architecture Diagrams

**Project:** AI Friday - AI Knowledge Discovery & Decision Assistant

**Scope:** Architecture view for document ingestion, knowledge discovery, AI-assisted insight generation, and decision support.

---

## 1. Architecture Overview

The solution is designed as a layered application where a Business Analyst can upload multiple business documents, track processing progress, extract metadata and entities, build a searchable knowledge base, ask natural-language questions, and receive grounded answers with citations and decision-oriented summaries.

### Layers

- **Presentation Layer**
  - Web UI for upload, search, chat, and results display
  - Responsive and user-friendly for analysts

- **Application Layer**
  - API services for document management and question answering
  - Workflow orchestration for ingestion and retrieval

- **AI & Intelligence Layer**
  - Document parsing and chunking
  - Embedding generation and semantic retrieval
  - LLM-based summarization and recommendation generation

- **Data & Storage Layer**
  - Relational database for metadata and user data
  - Vector store for semantic retrieval
  - Object storage for uploaded files

---

## 2. Application Architecture Diagram

Below is the original SVG diagram (embedded). It visualizes Web UI → API Services → Ingestion & Retrieval → RAG & LLM, and the data stores (Relational DB, Vector Store, Object Storage).

```svg
<svg width="100%" height="420" viewBox="0 0 1000 420" xmlns="http://www.w3.org/2000/svg">
  <rect x="40" y="40" width="920" height="340" rx="16" fill="#f8fbff" stroke="#cfe2f3" />
  <rect x="70" y="85" width="160" height="80" rx="10" fill="#0b2d4f" fill-opacity="0.95" />
  <text x="150" y="122" text-anchor="middle" fill="#fff" font-size="20" font-weight="700">Web UI</text>
  <text x="150" y="145" text-anchor="middle" fill="#fff" font-size="13">Upload / Ask / Review</text>

  <rect x="280" y="85" width="180" height="80" rx="10" fill="#1763b8" fill-opacity="0.95" />
  <text x="370" y="122" text-anchor="middle" fill="#fff" font-size="20" font-weight="700">API Services</text>
  <text x="370" y="145" text-anchor="middle" fill="#fff" font-size="13">Auth / Upload / Query</text>

  <rect x="520" y="85" width="180" height="80" rx="10" fill="#2a8fcd" fill-opacity="0.95" />
  <text x="610" y="122" text-anchor="middle" fill="#fff" font-size="20" font-weight="700">Ingestion & Retrieval Services</text>
  <text x="610" y="145" text-anchor="middle" fill="#fff" font-size="13">Parse / Chunk / Embed / Retrieve</text>

  <rect x="760" y="85" width="160" height="80" rx="10" fill="#4f9dd9" fill-opacity="0.95" />
  <text x="840" y="122" text-anchor="middle" fill="#fff" font-size="20" font-weight="700">RAG & LLM Layer</text>
  <text x="840" y="145" text-anchor="middle" fill="#fff" font-size="13">Reason / Summarize / Cite</text>

  <rect x="190" y="255" width="220" height="90" rx="10" fill="#f4b400" fill-opacity="0.95" />
  <text x="300" y="292" text-anchor="middle" fill="#fff" font-size="20" font-weight="700">Relational DB</text>
  <text x="300" y="315" text-anchor="middle" fill="#fff" font-size="13">Users / Documents / Metadata</text>

  <rect x="450" y="255" width="220" height="90" rx="10" fill="#1e8e3e" fill-opacity="0.95" />
  <text x="560" y="292" text-anchor="middle" fill="#fff" font-size="20" font-weight="700">Vector Store</text>
  <text x="560" y="315" text-anchor="middle" fill="#fff" font-size="13">Embeddings / Semantic Search</text>

  <rect x="710" y="255" width="220" height="90" rx="10" fill="#d93025" fill-opacity="0.95" />
  <text x="820" y="292" text-anchor="middle" fill="#fff" font-size="20" font-weight="700">Object Storage</text>
  <text x="820" y="315" text-anchor="middle" fill="#fff" font-size="13">Uploaded Files / Raw Content</text>

  <line x1="230" y1="125" x2="280" y2="125" stroke="#2d5a7b" stroke-width="3" />
  <line x1="460" y1="125" x2="520" y2="125" stroke="#2d5a7b" stroke-width="3" />
  <line x1="700" y1="125" x2="760" y2="125" stroke="#2d5a7b" stroke-width="3" />
  <line x1="300" y1="165" x2="300" y2="255" stroke="#2d5a7b" stroke-width="3" />
  <line x1="560" y1="165" x2="560" y2="255" stroke="#2d5a7b" stroke-width="3" />
  <line x1="820" y1="165" x2="820" y2="255" stroke="#2d5a7b" stroke-width="3" />
</svg>
```

---

## 3. Technical Architecture Diagram

```svg
<svg width="100%" height="480" viewBox="0 0 1000 480" xmlns="http://www.w3.org/2000/svg">
  <rect x="40" y="40" width="920" height="400" rx="16" fill="#f8fbff" stroke="#cfe2f3" />
  <rect x="70" y="95" width="180" height="90" rx="10" fill="#0b2d4f" />
  <text x="160" y="132" text-anchor="middle" fill="#fff" font-size="20" font-weight="700">Frontend</text>
  <text x="160" y="155" text-anchor="middle" fill="#fff" font-size="13">React</text>

  <rect x="300" y="95" width="180" height="90" rx="10" fill="#1763b8" />
  <text x="390" y="132" text-anchor="middle" fill="#fff" font-size="20" font-weight="700">Backend API</text>
  <text x="390" y="155" text-anchor="middle" fill="#fff" font-size="13">Python FastAPI</text>

  <rect x="540" y="95" width="180" height="90" rx="10" fill="#2a8fcd" />
  <text x="630" y="132" text-anchor="middle" fill="#fff" font-size="20" font-weight="700">Document Processing Pipeline</text>
  <text x="630" y="155" text-anchor="middle" fill="#fff" font-size="13">OCR / Parse / Chunk / Embed</text>

  <rect x="770" y="95" width="160" height="90" rx="10" fill="#4f9dd9" />
  <text x="850" y="132" text-anchor="middle" fill="#fff" font-size="20" font-weight="700">LangChain + Ollama</text>
  <text x="850" y="155" text-anchor="middle" fill="#fff" font-size="13">RAG / Summary / Citation</text>

  <rect x="190" y="280" width="220" height="90" rx="10" fill="#f4b400" />
  <text x="300" y="317" text-anchor="middle" fill="#fff" font-size="20" font-weight="700">SQLite</text>
  <text x="300" y="340" text-anchor="middle" fill="#fff" font-size="13">Auth / Audit / Metadata</text>

  <rect x="450" y="280" width="220" height="90" rx="10" fill="#1e8e3e" />
  <text x="560" y="317" text-anchor="middle" fill="#fff" font-size="20" font-weight="700">Vector DB</text>
  <text x="560" y="340" text-anchor="middle" fill="#fff" font-size="13">Chroma</text>

  <rect x="710" y="280" width="220" height="90" rx="10" fill="#d93025" />
  <text x="820" y="317" text-anchor="middle" fill="#fff" font-size="20" font-weight="700">File Storage</text>
  <text x="820" y="340" text-anchor="middle" fill="#fff" font-size="13">Local Storage</text>

  <line x1="250" y1="140" x2="300" y2="140" stroke="#2d5a7b" stroke-width="3" />
  <line x1="480" y1="140" x2="540" y2="140" stroke="#2d5a7b" stroke-width="3" />
  <line x1="720" y1="140" x2="770" y2="140" stroke="#2d5a7b" stroke-width="3" />
  <line x1="390" y1="185" x2="390" y2="280" stroke="#2d5a7b" stroke-width="3" />
  <line x1="630" y1="185" x2="630" y2="280" stroke="#2d5a7b" stroke-width="3" />
  <line x1="850" y1="185" x2="850" y2="280" stroke="#2d5a7b" stroke-width="3" />
</svg>
```

---

## 4. End-to-End Data Flow

```svg
<svg width="100%" height="320" viewBox="0 0 1000 320" xmlns="http://www.w3.org/2000/svg">
  <rect x="40" y="50" width="140" height="70" rx="10" fill="#0b2d4f" />
  <text x="110" y="90" text-anchor="middle" fill="#fff" font-size="18" font-weight="700">Upload Batch</text>

  <rect x="240" y="50" width="140" height="70" rx="10" fill="#1763b8" />
  <text x="310" y="90" text-anchor="middle" fill="#fff" font-size="18" font-weight="700">Parse / OCR</text>

  <rect x="440" y="50" width="140" height="70" rx="10" fill="#2a8fcd" />
  <text x="510" y="90" text-anchor="middle" fill="#fff" font-size="18" font-weight="700">Extract Metadata</text>

  <rect x="640" y="50" width="140" height="70" rx="10" fill="#1e8e3e" />
  <text x="710" y="90" text-anchor="middle" fill="#fff" font-size="18" font-weight="700">Chunk & Embed</text>

  <rect x="840" y="50" width="120" height="70" rx="10" fill="#4f9dd9" />
  <text x="900" y="90" text-anchor="middle" fill="#fff" font-size="18" font-weight="700">Store in SQLite + Chroma</text>

  <rect x="180" y="200" width="180" height="70" rx="10" fill="#d93025" />
  <text x="270" y="240" text-anchor="middle" fill="#fff" font-size="18" font-weight="700">User Question</text>

  <rect x="420" y="200" width="180" height="70" rx="10" fill="#f4b400" />
  <text x="510" y="240" text-anchor="middle" fill="#fff" font-size="18" font-weight="700">Semantic Retrieval</text>

  <rect x="660" y="200" width="180" height="70" rx="10" fill="#0b2d4f" />
  <text x="750" y="240" text-anchor="middle" fill="#fff" font-size="18" font-weight="700">RAG Answer + Citation</text>

  <line x1="180" y1="85" x2="240" y2="85" stroke="#2d5a7b" stroke-width="3" />
  <line x1="380" y1="85" x2="440" y2="85" stroke="#2d5a7b" stroke-width="3" />
  <line x1="580" y1="85" x2="640" y2="85" stroke="#2d5a7b" stroke-width="3" />
  <line x1="780" y1="85" x2="840" y2="85" stroke="#2d5a7b" stroke-width="3" />
  <line x1="270" y1="120" x2="270" y2="200" stroke="#2d5a7b" stroke-width="3" />
  <line x1="360" y1="235" x2="420" y2="235" stroke="#2d5a7b" stroke-width="3" />
  <line x1="600" y1="235" x2="660" y2="235" stroke="#2d5a7b" stroke-width="3" />
</svg>
```

---

## 5. Recommended Technology Stack

| Layer | Recommended Option | Reason |
|---|---|---|
| Frontend | React | Fast and simple UI development for document upload and analysis workflows |
| Backend | Python FastAPI | Strong fit for AI integrations, APIs, and lightweight service orchestration |
| Database | SQLite | Lightweight relational storage for users, documents, metadata, and audit information |
| Vector Search | Chroma | Efficient semantic retrieval through a dedicated vector store |
| LLM | Ollama | Local LLM execution for summarization, Q&A, and recommendation generation |
| Storage | Local Storage | Simple, local-first storage for uploaded documents and generated artifacts |
| Framework | LangChain | Useful for orchestrating document loading, prompting, retrieval, and LLM workflows |

---

## 6. Security and Nonfunctional Considerations

- **Security**
  - Public authentication using Google or GitHub
  - Authorization to restrict document access for analysts, knowledge managers, and executives
  - Secure storage of uploaded files, embeddings, and generated outputs

- **Performance**
  - Fast document upload and indexing
  - Low-latency retrieval for user queries

- **Reliability**
  - Failure handling for ingestion and LLM calls
  - Clear status and audit logging

- **Scalability**
  - Modular services for future growth
  - Separate storage and compute for large document volumes

---

*Converted from `AI Friday Application Architecture and Technical Architecture Diagrams.html`*
