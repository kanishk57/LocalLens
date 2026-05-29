# Contributing to LocalLens

Thank you for your interest in contributing! This guide covers the development setup, code standards, and the workflow for making contributions to LocalLens.

---

## 📋 Table of Contents

- [Development Setup](#development-setup)
- [Project Architecture](#project-architecture)
- [Coding Standards](#coding-standards)
- [Data Pipeline Contributions](#data-pipeline-contributions)
- [Submitting Changes](#submitting-changes)
- [Reporting Issues](#reporting-issues)

---

## 🛠️ Development Setup

### Prerequisites

Ensure you have the following installed:

```bash
# Python 3.11+
python --version

# Node.js 18+
node --version

# Docker + Docker Compose
docker --version

# Tesseract OCR
tesseract --version

# Poppler (for PDF rendering)
pdfinfo --version
```

### Local Environment

```bash
# 1. Fork and clone the repo
git clone https://github.com/armaan-choudhary/locallens.git
cd locallens

# 2. Create a feature branch
git checkout -b feat/your-feature-name

# 3. Set up Python virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r backend/requirements.txt

# 4. Set up frontend
cd frontend && npm install && cd ..

# 5. Configure environment
cp backend/.env.example backend/.env
# Edit backend/.env with your local settings

# 6. Start database services
docker compose up -d

# 7. Start development servers
./run.sh
```

---

## 🏗️ Project Architecture

Understanding the data flow is crucial before contributing:

```
Document Upload
      │
      ▼
 [Ingestion Pipeline]          backend/ingestion/
      │
      ├── Text Extraction      PyPDF2 → text chunks
      ├── OCR Processing       Tesseract → scanned text
      └── Visual Extraction    OpenCV → image crops
                │
                ▼
       [Embedding Layer]       backend/embeddings/
                │
                ├── MiniLM     all-MiniLM-L6-v2 → dense vectors
                └── CLIP       openai/clip → image-text vectors
                │
                ▼
         [Storage Layer]       backend/storage/
                │
                ├── Milvus     vector collections
                └── PostgreSQL metadata + sessions
```

---

## 📐 Coding Standards

### Python (Backend)

- Follow **PEP 8** style guidelines
- Use **type hints** on all function signatures
- Write **docstrings** for all public functions
- Keep functions focused and under ~50 lines where possible

```python
# Good
async def retrieve_chunks(
    query: str,
    session_id: str,
    top_k: int = 10,
) -> list[RetrievedChunk]:
    """
    Retrieve top-K document chunks for a given query.

    Args:
        query: The user's natural language query.
        session_id: Active session scope for retrieval.
        top_k: Number of chunks to return.

    Returns:
        List of RetrievedChunk objects sorted by relevance.
    """
    ...
```

### TypeScript (Frontend)

- Use **strict TypeScript** — no `any` types
- Define interfaces in `src/types/`
- Keep components under ~150 lines; extract subcomponents when needed
- Use `async/await` over `.then()` chains

### Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) spec:

```
feat: add hybrid BM25 + dense retrieval support
fix: resolve Milvus connection timeout on startup
docs: update ingestion pipeline diagram
refactor: simplify RRF scoring function
chore: bump sentence-transformers to 3.x
```

---

## 🔧 Data Pipeline Contributions

The ingestion and retrieval pipeline is the core of LocalLens. When modifying pipeline code:

1. **Always test with multiple document types** — PDFs, scanned images, and mixed documents
2. **Benchmark retrieval quality** — run `scripts/eval_retrieval.py` before and after changes
3. **Check embedding dimensions** — changing models requires re-indexing all collections
4. **Milvus schema changes** — document any collection schema modifications in `docs/`

Key files for pipeline work:
- `backend/ingestion/preprocessor.py` — document chunking and OCR
- `backend/embeddings/encoder.py` — embedding generation
- `backend/retrieval/hybrid_retriever.py` — RRF fusion logic
- `backend/generation/llm_runner.py` — LLM inference and streaming

---

## 📤 Submitting Changes

1. Ensure all tests pass:
   ```bash
   cd frontend && npm run test:ux
   ```

2. Run a quick sanity check on the backend:
   ```bash
   cd backend && python check_deps.py
   ```

3. Commit your changes:
   ```bash
   git add .
   git commit -m "feat: your descriptive commit message"
   git push origin feat/your-feature-name
   ```

4. Open a **Pull Request** against the `main` branch with:
   - A clear description of the change
   - Any relevant screenshots for UI changes
   - Notes on performance impact for pipeline changes

---

## 🐛 Reporting Issues

When filing an issue, please include:

- **OS and hardware** (especially GPU model and VRAM)
- **Python and Node.js versions**
- **Error logs** from `backend/backend_server.log`
- **Steps to reproduce**

---

## 👤 Maintainers

| Area | Contact |
|------|---------|
| AI / Backend | Armaan Choudhary |
| Data Pipeline | Kanishk Dhiman |
| Frontend / UI | Arjun Saxena |
| Testing / QA | Kartik Nagar |

---

<sub>LocalLens — Maintained with care for local-first AI.</sub>
