<div align="center">

# 🔍 LocalLens

**Privacy-First · Fully Offline · Multimodal RAG System**

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Milvus](https://img.shields.io/badge/Milvus-Vector_DB-00A1EA?style=for-the-badge&logo=milvus&logoColor=white)](https://milvus.io)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> **LocalLens** is a high-performance, privacy-first Retrieval-Augmented Generation (RAG) system for local document intelligence. Query your private PDFs, scanned images, and diagrams using natural language — entirely offline, with 100% data sovereignty.

</div>

---

## 📸 Interface Preview

Here is how the LocalLens Glassmorphic workspace looks in action:

| **Document Upload & Workspace** | **Document Chat Interface** |
| :---: | :---: |
| ![Document List](Photos/Screenshot%20From%202026-04-19%2013-21-44.png) | ![Chat UI](Photos/Screenshot%20From%202026-04-19%2013-26-17.png) |
| **Interactive Citations & Snippets** | **Ingestion Status Dashboard** |
| ![Citations](Photos/Screenshot%20From%202026-04-19%2013-27-10.png) | ![Ingestion Logging](Photos/Screenshot%20From%202026-04-19%2013-28-19.png) |

---

## ✨ Key Features

* **🔒 Privacy-First Architecture**: 100% local execution — no external API calls, cloud telemetry, or data leaks.
* **🧠 Local LLM Serving**: Optimized inference for quantized GGUF models (`Llama-3 8B` or `Qwen-8B`) utilizing GPU acceleration via `llama-cpp-python`.
* **📄 Multimodal Ingestion Pipeline**: Extracts text from native PDFs (PyPDF2), executes OCR on scanned documents (Tesseract), and isolates diagram regions (OpenCV).
* **🔍 Hybrid Retrieval Engine**: Combines Dense Vector Search (CLIP / MiniLM) with Sparse Keyword Search (BM25), fused via Reciprocal Rank Fusion (RRF).
* **📌 Visual Citations**: Links generated AI answers to precise coordinates, showing snippet crops and page-level citations.
* **🛡️ Hallucination Verification**: Evaluates generated text sentences against source contexts using NLI-based cosine similarity to flag unsupported claims.

---

## 🏗️ Technical Architecture & Data Flow

```
                        ┌──────────────────────────────┐
                        │        User Query            │
                        └──────────────┬───────────────┘
                                       │
                                       ▼
                       ┌──────────────────────────────┐
                       │      Encoding / Embed        │
                       │     (MiniLM / Open CLIP)     │
                       └──────────────┬───────────────┘
                                       │
                ┌──────────────────────┼──────────────────────┐
                ▼                      ▼                      ▼
    ┌──────────────────────┐┌──────────────────────┐┌──────────────────────┐
    │     Dense Search     ││     Image Search     ││    Sparse Search     │
    │  (Milvus Text Coll)  ││ (Milvus Image Coll)  ││   (In-Memory BM25)   │
    └──────────┬───────────┘└──────────┬───────────┘└──────────┬───────────┘
               │                       │                       │
               └───────────────────────┼───────────────────────┘
                                       ▼
                       ┌──────────────────────────────┐
                       │  Reciprocal Rank Fusion (RRF)│
                       └──────────────┬───────────────┘
                                       │
                                       ▼
                       ┌──────────────────────────────┐
                       │      Local LLM Runner        │
                       │      (Llama-3/Qwen GGUF)     │
                       └──────────────┬───────────────┘
                                       │
                                       ▼
                       ┌──────────────────────────────┐
                       │     Hallucination Checker    │
                       │              &               │
                       │       Citation Mapper        │
                       └──────────────┬───────────────┘
                                       │ (SSE Stream)
                                       ▼
                       ┌──────────────────────────────┐
                       │      Glassmorphic UI         │
                       └──────────────────────────────┘
```

---

## 🗄️ Database Schemas & Storage Design

LocalLens utilizes a dual-database setup: **PostgreSQL** for relational metadata and chat session management, and **Milvus** for fast vector similarity search.

### 1. PostgreSQL Schema (`backend/storage/schema.sql`)
* **`documents`**: Tracks document metadata, including page count, original filenames, and unique MD5 hashes for automated de-duplication.
* **`text_chunks`**: Persists semantic text passages, mapped page numbers, and indices linked to Milvus vector IDs.
* **`image_regions`**: Saves coordinates (bounding boxes `X1`, `Y1`, `X2`, `Y2`), page references, and local file paths for extracted charts/diagrams.
* **`chat_sessions` & `chat_messages`**: Maintains a full history of conversations, including assistant outputs, user queries, associated citations, and claim-verification tags.
* **`session_documents`**: Manages the mapping for document-specific context scoping.

### 2. Milvus Vector Collections
* **Text Collection (`text_chunks`)**:
  * **Vector Dimension**: 384 (generated via `all-MiniLM-L6-v2`)
  * **Metric Type**: Inner Product / Cosine
  * **Index Type**: HNSW (Hierarchical Navigable Small World) for sub-second retrieval times.
* **Image Collection (`image_regions`)**:
  * **Vector Dimension**: 512 (generated via `openai/clip-vit-base-patch32`)
  * **Metric Type**: Inner Product / Cosine
  * **Index Type**: HNSW

---

## ⚙️ System Requirements

* **Operating System**: Linux (tested on PopOS, Fedora, and Ubuntu)
* **Runtime**: Python 3.11+ and Node.js 18+
* **Database Services**: Docker (to run Milvus & PostgreSQL containers)
* **System Libraries**: `tesseract-ocr`, `poppler-utils`
* **Hardware**: Dedicated NVIDIA GPU with 8GB+ VRAM (e.g., RTX 3060/4060) is highly recommended for real-time inference speeds.

---

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/kanishk57/LocalLens.git
cd locallens
```

### 2. Backend Setup
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
```

### 3. Frontend Setup
```bash
cd frontend
npm install
cd ..
```

### 4. Setup Models
* Place your model GGUF (e.g., `Qwen3-8B-Q4_K_M.gguf` or `Llama-3-8B-Instruct.gguf`) in the `./models/` directory.

### 5. Start Docker Services & App
```bash
# Set execution permissions and start the stack
chmod +x run.sh
./run.sh
```

---

## 🧪 Evaluation & Testing

Verify system-wide components and client UX using Playwright:
```bash
cd frontend
npm run test:ux
```

---

## 🤝 Contributing

We welcome contributions! Please review the [CONTRIBUTING.md](CONTRIBUTING.md) to understand local development setup, code styles, and PR submission flows.

---

## 👥 Core Development Team

| Team Member | Core Focus & Contributions |
|---|---|
| **Armaan** | **Lead Developer / AI Engineer**: Local LLM serving optimization, hybrid search RRF, API design. |
| **Arjun Saxena** | **UI/UX Developer**: Glassmorphism design system implementation, interactive citations UI, E2E testing. |
| **Kanishk Dhiman** | **Data Pipeline Engineer**: Multimodal ingestion, OpenCV region extraction, database integration & schemas. |
| **Kartik Nagar** | **QA / Evaluation Specialist**: Hallucination evaluation metrics, system latency profiling, QA validation. |

---

<div align="center">
  <sub>Built with ❤️ for local-first AI · <strong>LocalLens</strong> — Your documents, your data, your intelligence.</sub>
</div>
