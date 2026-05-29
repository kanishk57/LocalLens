<div align="center">

# 🔍 LocalLens

**Privacy-First · Fully Offline · Multimodal RAG System**

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Milvus](https://img.shields.io/badge/Milvus-Vector_DB-00A1EA?style=for-the-badge&logo=milvus&logoColor=white)](https://milvus.io)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> **LocalLens** is a high-performance, privacy-first Retrieval-Augmented Generation (RAG) system for local document intelligence. Query your private PDFs, scanned images, and diagrams using natural language — entirely offline, with 100% data sovereignty.

</div>

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔒 **Privacy-First** | 100% local execution — no cloud, no telemetry |
| 🧠 **Local LLM** | 4-bit quantized Llama-3 8B via `llama-cpp-python` |
| 📄 **Multimodal Ingestion** | PDFs, scanned images (OCR via Tesseract), and diagrams (OpenCV) |
| 🔍 **Hybrid Retrieval** | Dense (CLIP/MiniLM) + Sparse (BM25) unified via Reciprocal Rank Fusion |
| 📌 **Traceable Citations** | Answers linked to exact document pages and visual snippets |
| 🎨 **Premium UI** | React 19 + glassmorphism design system |
| 🔄 **Streaming Responses** | Real-time token streaming with integrated hallucination checker |
| 💬 **Session Management** | Context-aware chat with dynamic document scoping |

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        LocalLens Stack                       │
├──────────────┬──────────────────────┬───────────────────────┤
│   Frontend   │       Backend        │      Data Layer        │
│  React 19    │    FastAPI + CORS    │   Milvus (vectors)    │
│  Vite 6.x    │  Streaming RAG API  │  PostgreSQL (meta)    │
│  Tailwind    │  Hallucination Check │  Local GGUF Model     │
└──────────────┴──────────────────────┴───────────────────────┘
        │                 │
        └─────── ✦ ───────┘
              localhost
         :5173      :8000
```

**Ingestion Pipeline:**
```
Raw Document → [PyPDF2 / Tesseract / OpenCV] → Chunks + Visual Crops
    → [MiniLM Embeddings] → Milvus        (semantic search)
    → [BM25 Index]        → In-memory     (keyword search)
    → [CLIP Embeddings]   → Milvus        (image-text search)
```

**Query Pipeline:**
```
User Query → Embed → [Dense Retrieval + Sparse BM25] → RRF Fusion
    → Top-K Chunks + Images → Llama-3 8B → Stream Response → Citation Map
```

---

## ⚙️ System Requirements

- **OS**: Linux (developed on PopOS / Fedora)
- **Python**: 3.11+
- **Node.js**: 18+
- **Docker**: Required for Milvus and PostgreSQL
- **GPU**: NVIDIA with 8GB+ VRAM recommended
- **System Deps**: `sudo apt-get install tesseract-ocr poppler-utils`

---

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/armaan-choudhary/locallens.git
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

### 4. Add the LLM Model
Place your Llama-3 8B GGUF model file in the `./models/` directory.

### 5. Configure Environment
```bash
cp backend/.env.example backend/.env
# Edit backend/.env with your settings
```

### 6. Run the Full Stack
```bash
# Linux / macOS
chmod +x run.sh && ./run.sh

# Windows
run.bat
```

This starts:
- 🗄️ **Milvus + PostgreSQL** via Docker Compose
- ⚡ **FastAPI backend** at `http://localhost:8000`
- 🌐 **Vite frontend** at `http://localhost:5173`

---

## 📁 Project Structure

```
locallens/
├── backend/
│   ├── api/            # FastAPI route handlers
│   ├── ingestion/      # Document preprocessing pipeline
│   ├── embeddings/     # MiniLM + CLIP embedding modules
│   ├── retrieval/      # Hybrid retrieval (BM25 + Dense + RRF)
│   ├── generation/     # LLM inference + hallucination checker
│   ├── citation/       # Citation mapping and source linking
│   ├── storage/        # Milvus + PostgreSQL connectors
│   ├── config.py       # Central configuration
│   └── main.py         # Application entrypoint
├── frontend/
│   ├── src/
│   │   ├── components/ # Reusable UI components
│   │   ├── pages/      # Application pages
│   │   ├── api/        # API client layer
│   │   └── types/      # TypeScript type definitions
│   └── tests/          # Playwright E2E tests
├── docs/               # Architecture diagrams & documentation
├── scripts/            # DB reset and utility scripts
├── models/             # Local LLM model weights (gitignored)
├── docker-compose.yml  # Milvus + PostgreSQL services
└── run.sh              # One-command startup script
```

---

## 🧪 Testing

LocalLens uses **Playwright** for automated UI and UX verification:

```bash
cd frontend
npm run test:ux
```

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup, coding standards, and the contribution workflow.

---

## 👥 Team

| Role | Contributor |
|------|-------------|
| 🧠 Lead Developer / AI Engineer | **Armaan Choudhary** |
| 🎨 UI/UX Developer | **Arjun Saxena** |
| 🔧 Data Pipeline Engineer | **Kanishk Dhiman** |
| ✅ QA / Evaluation Specialist | **Kartik Nagar** |

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

<div align="center">
  <sub>Built with ❤️ for local-first AI · <strong>LocalLens</strong> — Your documents, your data, your intelligence.</sub>
</div>
