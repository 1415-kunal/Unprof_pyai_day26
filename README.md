# 📄 PDF RAG API with FastAPI & Gemini

A production-ready Retrieval-Augmented Generation (RAG) API built with **FastAPI**, **LangChain**, **FAISS**, **Hugging Face Embeddings**, and **Google Gemini**.

This API allows users to upload PDF documents, automatically create a vector database, and ask questions about the uploaded content using Retrieval-Augmented Generation (RAG).

---

## 🚀 Features

- Upload PDF documents
- Automatic text extraction
- Smart document chunking
- Sente# PDF RAG Chatbot

A Retrieval-Augmented Generation (RAG) chatbot built using **FastAPI**, **Streamlit**, **LangChain**, **FAISS**, **Hugging Face Embeddings**, and **Google Gemini**. Users can ask questions about an indexed PDF through a clean chat interface.

## Features

- ChatGPT-like Streamlit interface
- FastAPI backend
- RAG pipeline using LangChain
- FAISS vector database
- Google Gemini for answer generation
- Conversation history using Streamlit Session State
- REST API endpoints
- Interactive Swagger UI

## Tech Stack

### Backend

- FastAPI
- LangChain
- Google Gemini
- FAISS
- Hugging Face Embeddings
- PyPDFLoader

### Frontend

- Streamlit

## Project Structure

```
PDF-RAG-API/
│
├── uploads/
├── vectorstore/
│
├── app.py
├── Rag.py
├── create_vector_db.py
├── models.py
├── streamlit_app.py
├── requirements.txt
├── README.md
└── .env
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/PDF-RAG-API.git
```

```bash
cd PDF-RAG-API
```

---

### 2. Create Virtual Environment

Windows

```bash
python -m venv venv
```

Activate

```bash
venv\Scripts\activate
```

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Configure Environment Variables

Create a `.env` file.

```
GOOGLE_API_KEY=your_google_api_key
```

---

## Running the Backend

Start the FastAPI server.

```bash
uvicorn app:app --reload
```

Backend URL

```
http://127.0.0.1:8000
```

Swagger Documentation

```
http://127.0.0.1:8000/docs
```

---

## Running the Streamlit Frontend

Open another terminal.

```bash
streamlit run streamlit_app.py
```

Frontend URL

```
http://localhost:8501
```

---

## API Endpoints

### Home

```
GET /
```

Returns the API status.

---

### Upload PDF

```
POST /upload
```

Uploads a PDF and creates the FAISS vector database.

---

### Ask Question

```
POST /ask
```

Request

```json
{
    "query": "What is Machine Learning?"
}
```

Response

```json
{
    "answer": "Machine Learning is a field of Artificial Intelligence..."
}
```

---

## Workflow

```
User
      │
      ▼
Streamlit UI
      │
      ▼
FastAPI Backend
      │
      ▼
FAISS Retriever
      │
      ▼
Google Gemini
      │
      ▼
Generated Answer
      │
      ▼
Streamlit Chat Interface
```

---

## Current Features

- FastAPI REST API
- Streamlit Chat UI
- Chat History
- Session State
- Google Gemini Integration
- FAISS Vector Store
- PDF Question Answering
- Error Handling

---

## Future Improvements

- Upload PDF directly from Streamlit
- Automatic indexing after upload
- Clear chat button
- Better UI styling
- Multiple PDF support
- Docker deployment

---

## Screenshots

### Streamlit Chat Interface

_Add a screenshot here._

### Swagger UI

_Add a screenshot here._

---

## Author

**Kunal Walunj**

---

## License

This project is licensed under the MIT License.nce Transformer embeddings
- FAISS vector database
- Semantic similarity search
- Google Gemini-powered answer generation
- FastAPI REST API
- Interactive Swagger documentation

---

## 🛠️ Tech Stack

- Python
- FastAPI
- LangChain
- Google Gemini
- Hugging Face Embeddings
- Sentence Transformers
- FAISS
- PyPDF
- Uvicorn

---

## 📁 Project Structure

```
day24-rag-api/
│
├── uploads/
│
├── vector_store/
│   ├── index.faiss
│   └── index.pkl
│
├── app.py
├── config.py
├── create_vector_db.py
├── models.py
├── rag_chain.py
├── requirements.txt
├── README.md
└── .env
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone <your-repository-url>
cd day24-rag-api
```

### Create Virtual Environment

```bash
python -m venv .venv
```

### Activate Environment

Windows

```bash
.venv\Scripts\activate
```

Linux / macOS

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file.

```env
GOOGLE_API_KEY=YOUR_GEMINI_API_KEY
```

---

## ▶️ Run the API

```bash
uvicorn app:app --reload
```

Open Swagger UI:

```
http://127.0.0.1:8000/docs
```

---

# 📤 API Endpoints

## Home

```
GET /
```

Returns a welcome message.

---

## Upload PDF

```
POST /upload
```

Uploads a PDF and creates a FAISS vector database.

### Response

```json
{
  "message": "PDF uploaded and indexed successfully.",
  "filename": "sample.pdf",
  "chunks_created": 52
}
```

---

## Ask Question

```
POST /ask
```

### Request

```json
{
  "query": "What is machine learning?"
}
```

### Response

```json
{
  "question": "What is machine learning?",
  "answer": "Machine Learning (ML) is a field of Artificial Intelligence..."
}
```

---

## 🔄 Workflow

```
Upload PDF
      │
      ▼
Extract Text
      │
      ▼
Split into Chunks
      │
      ▼
Generate Embeddings
      │
      ▼
Store in FAISS
      │
      ▼
Retrieve Relevant Chunks
      │
      ▼
Gemini LLM
      │
      ▼
Generate Answer
```

---

## 📦 Dependencies

- FastAPI
- Uvicorn
- LangChain
- LangChain Community
- LangChain HuggingFace
- LangChain Google GenAI
- HuggingFace Sentence Transformers
- FAISS
- PyPDF
- python-dotenv

---

## 📸 Screenshots

Add screenshots of:

- Swagger UI
- Upload Endpoint
- Ask Endpoint
- Successful API Response

---

## 👨‍💻 Author

**Kunal Walunj**

Artificial Intelligence & Data Science Engineering Student

---

## ⭐ Future Improvements

- Multiple PDF support
- Persistent vector database
- Chat history
- Streaming responses
- Docker support
- Authentication
- Cloud deployment