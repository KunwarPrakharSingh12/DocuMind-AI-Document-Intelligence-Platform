
# 📚 DocuMind – AI Document Intelligence Platform

AI-powered platform for PDF management, semantic search, and document-based question answering using RAG, vector embeddings, and LLMs with contextual responses and source citations.

## ✨ Features

- PDF document upload and management
- Automated PDF text extraction
- Document chunking and embedding generation
- Semantic search using vector similarity
- AI-powered question answering
- Context-aware responses with source citations
- PostgreSQL-based document storage

## 🛠️ Tech Stack

- **Frontend:** React.js
- **Backend:** Python, FastAPI
- **Database:** PostgreSQL, pgvector
- **AI:** RAG, LLM API, Vector Embeddings
- **Deployment:** Docker

## 🏗️ RAG Architecture

```text
PDF Upload
    |
Text Extraction
    |
Document Chunking
    |
Embedding Generation
    |
PostgreSQL + pgvector
    |
User Query
    |
Semantic Search
    |
Relevant Context Retrieval
    |
LLM Processing
    |
AI Answer + Source Citations
```

## ⚙️ Installation

### 1. Clone Repository

```bash
git clone https://github.com/KunwarPrakharSingh12/DocuMind-AI-Document-Intelligence-Platform.git
cd DocuMind
```

### 2. Backend Setup

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Start the server:

```bash
uvicorn app.main:app --reload
```

### 3. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

## 🔑 Environment Variables

Create a `.env` file:

```env
DATABASE_URL=your_postgresql_connection
LLM_API_KEY=your_api_key
```

## 🚀 Future Enhancements

- Multi-document conversational search
- DOCX and TXT document support
- Chat history and saved conversations
- User authentication
- Hybrid search and reranking
- AI-powered document summarization

## 👨‍💻 Author

**Kunwar Prakhar Singh**

