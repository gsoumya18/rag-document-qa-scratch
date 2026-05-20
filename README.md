# RAG Document Q&A System

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=flat)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat&logo=html5&logoColor=white)

An AI-powered document intelligence system built from scratch — no LangChain, no shortcuts. Upload any PDF, ask questions in plain English, get answers grounded in your document.

> Built to solve a real problem: most teams waste hours digging through long documents. This makes that instant.

---

## Why This Exists

ChatGPT has a token limit. Large documents don't fit. And when you paste sensitive business data into ChatGPT, it leaves your server.

This system solves both:
- Handles documents of any size by chunking intelligently
- Your data never leaves your server
- Answers are grounded in the actual document — no hallucinations

---

## How It Works

```
User uploads PDF
       ↓
Text extracted → Split into chunks
       ↓
Chunks converted to vector embeddings (all-MiniLM-L6-v2)
       ↓
Embeddings stored in ChromaDB vector store
       ↓
User asks a question
       ↓
Top-k relevant chunks retrieved by cosine similarity
       ↓
GPT generates answer grounded in those chunks
       ↓
Answer returned to user
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Vector Store | ChromaDB |
| Embeddings | sentence-transformers (all-MiniLM-L6-v2, runs locally, free) |
| LLM | OpenAI GPT API |
| PDF Processing | PyMuPDF |
| Frontend | HTML, CSS, JavaScript |

---

## Setup & Run

```bash
# Install dependencies
pip install fastapi uvicorn chromadb openai pymupdf python-dotenv sentence-transformers

# Add your OpenAI API key
echo "OPENAI_API_KEY=your_key_here" > .env

# Run the server
uvicorn main:app --reload
```

Visit `http://127.0.0.1:8000` to use the app.  
API docs at `http://127.0.0.1:8000/docs`

---

## Project Structure

```
rag-document-qa-scratch/
├── main.py           # FastAPI backend + RAG pipeline
├── static/
│   └── index.html    # Frontend UI
├── .env              # API keys (not committed)
├── .gitignore
└── README.md
```

---

## Why RAG over ChatGPT Directly?

| | RAG System | ChatGPT |
|---|---|---|
| Large documents | Handles any size | Token limit |
| Data privacy | Stays on your server | Sent to OpenAI |
| Hallucinations | Grounded in document | Can hallucinate |
| Cost at scale | Cheap (only chunks sent) | Expensive |
| Persistence | Upload once, query forever | No memory |

---

## What's Next

- Multi-document support — query across multiple PDFs
- Chat history — maintain context across questions
- Source citations — show exact page and paragraph
- LangChain integration — cleaner retrieval pipeline
- Docker deployment — containerize for cloud

---

## Author

**Soumya Reddy Gaddam**  
Data Engineer | AWS Certified | MSCS @ UNC Charlotte

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/gsred)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/gsoumyar)