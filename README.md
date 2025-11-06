# 🧠 Knowledge Assistant — Offline Local-Only Document Q&A System

An **offline, local-only knowledge assistant** that ingests PDFs and images, performs OCR, chunks and embeds text, stores embeddings in a local vector index, and serves **question answering with citations** through a simple web UI.

> 💡 No paid APIs. No subscriptions.  
> Optional local LLM rewrite (via Ollama) — only if your hardware supports it.

---

## 🚀 Features

- 🧾 **PDF + Image Ingestion** — Extract text automatically (OCR fallback included)
- ✂️ **Chunking** — Split text into overlapping semantic chunks
- 🧠 **Local Embeddings** — Powered by `Qwen/Qwen3-Embedding-0.6B`
- ⚡ **Vector Search** — Using FAISS for ultra-fast nearest neighbor lookup
- 💬 **Question Answering** — Retrieve context-rich answers with citations
- ✍️ **Optional Rewrite** — Use a local LLM (like `mistral:7b` via Ollama)
- 🌐 **FastAPI Backend** — RESTful routes for upload, query, and export
- 🔒 **100% Offline** — All operations run locally. No internet needed.

---

## 🗂️ Folder Structure

```bash
knowledge-assistant/
│
├── app.py                   # Main FastAPI backend
├── upload.py                # Handles uploads, PDF parsing, and OCR
├── chunk_texts.py           # Cleans and splits text into chunks
├── embed_chunks.py          # Embeds chunks and updates FAISS index
│
├── data/
│   ├── docs_raw/            # Original uploaded files
│   ├── docs_processed/      # Cleaned text files
│   ├── chunks/              # JSONL chunks
│   ├── vector_index/        # FAISS index + metadata
│   └── exports/             # Markdown exports
│
├── requirements.txt
└── README.md
```

# ⚙️ Setup

Tested on **Python 3.13.5**.



## 1️⃣ Clone the repository
```bash
git clone https://github.com/<areez-khurram>/knowledge-assistant.git
cd knowledge-assistant
cd backend
```

## 2️⃣ Create a virtual environment
```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

## 3️⃣ Install dependencies
```bash
pip install -r requirements.txt
```
## 4️⃣ Run the Backend
```bash
# Start FastAPI development server
uvicorn app:app --reload
```
Server starts at:

## 💬 Optional: Local LLM Rewrite
```bash
# Command used for rewriting via Ollama
subprocess.run(["ollama", "run", "mistral:7b", prompt])
```

🧠 Tip: Run this to download the model:
```bash 
ollama pull mistral:7b
```
To switch models:

["ollama", "run", "llama3"]   # example replacement

➡️  http://localhost:8000

## API Endpoints
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/upload/` | Upload and process PDF/image |
| `POST` | `/ask/` | Retrieve relevant text chunks |
| `POST` | `/ask_llm/` | Ask local LLM for structured JSON answers |
| `POST` | `/export_markdown/` | Export Q&A session as .md file |
| `GET` | `/index_info/` | Inspect FAISS index metadata |
| `GET` | `/` | Health check |


```mermaid
flowchart LR
    A[Upload File PDF/Image] --> B[Extract + OCR]
    B --> C[Save Processed Text]
    C --> D[Chunk + Embed Qwen3]
    D --> E[FAISS Index]
    E --> F[Ask Query]
    F --> G[Retrieve Answer]
    G --> H[Rewrite Ollama]
    H --> I[Export Markdown]

```
# 🧠 Core Modules

## 1️⃣ Upload.py
 - Accepts PDF/image uploads
 - Runs OCR (via pytesseract)
 - Stores cleaned text in /docs_processed/
 

## 2️⃣ Chunk_texts.py 
 - Cleans text and splits into overlapping chunks
 - Saves .jsonl files in /data/chunks/
 - Updates meta.json with global chunk IDs
 

## 3️⃣ Embed_chunks.py
 - Loads Qwen/Qwen3-Embedding-0.6B
 - Encodes all chunks → updates index.faiss
 - Fully local embedding workflow

# 📦 Requirements
```bash
fastapi
uvicorn
pytesseract
Pillow
pymupdf
numpy
faiss-cpu
sentence-transformers
httpx
torch
```


#### 🧩 Install Ollama separately if you want local LLM rewrite.


