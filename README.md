# 📚 PDF RAG Chatbot

An AI-powered **Retrieval-Augmented Generation (RAG)** chatbot that allows users to upload PDF documents and ask questions about their content. The application combines **FastAPI**, **LangChain**, **Google Gemini**, **FAISS**, and **Streamlit** to deliver accurate, context-aware responses.

---

## 🚀 Features

* 📄 Upload PDF documents
* 🔄 Automatic document indexing
* 🧠 FAISS vector database for semantic search
* 🤖 Google Gemini powered question answering
* 💬 Interactive chat interface with Streamlit
* 📝 Chat history using Streamlit Session State
* ⚡ FastAPI backend for API services
* 🎯 Real-time retrieval from uploaded documents
* 🔄 Upload a new PDF without restarting the application
* 🗑️ Clear chat history with one click

---

## 🛠️ Tech Stack

### Backend

* FastAPI
* LangChain
* Google Gemini API
* FAISS
* HuggingFace Embeddings
* Pydantic

### Frontend

* Streamlit

### Other Libraries

* PyPDF
* Python-dotenv
* Requests

---

## 📂 Project Structure

```text
PDF-RAG-Chatbot/
│
├── uploads/                 # Uploaded PDF files
├── vector_store/            # FAISS vector database
│
├── app.py                   # FastAPI application
├── rag.py                   # RAG pipeline
├── create_vector_db.py      # PDF indexing logic
├── models.py                # Pydantic models
├── streamlit_app.py         # Streamlit UI
│
├── requirements.txt
├── README.md
├── .env
└── .gitignore
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/<your-repository>.git

cd <your-repository>
```

---

### 2. Create a Virtual Environment

**Windows**

```bash
python -m venv venv

venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv venv

source venv/bin/activate
```

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Configure Environment Variables

Create a `.env` file in the project root.

```env
GOOGLE_API_KEY=your_google_api_key
```

---

## ▶️ Run the FastAPI Backend

```bash
uvicorn app:app --reload
```

Backend will be available at:

```
http://127.0.0.1:8000
```

Swagger API Documentation:

```
http://127.0.0.1:8000/docs
```

---

## ▶️ Run the Streamlit Application

Open a new terminal and run:

```bash
streamlit run streamlit_app.py
```

The application will open in your browser.

---

## 📖 How to Use

1. Start the FastAPI backend.
2. Launch the Streamlit application.
3. Upload a PDF document from the sidebar.
4. Wait for indexing to complete.
5. Ask questions about the uploaded document.
6. View AI-generated answers in the chat interface.
7. Clear the conversation or upload another PDF whenever needed.

---

## 📸 Screenshots

Add screenshots of the application here.

### Home Page

```
screenshots/home.png
```

### PDF Upload

```
screenshots/upload.png
```

### Chat Interface

```
screenshots/chat.png
```

---

## 📌 API Endpoints

| Method | Endpoint  | Description          |
| ------ | --------- | -------------------- |
| GET    | `/`       | Health Check         |
| POST   | `/upload` | Upload and Index PDF |
| POST   | `/ask`    | Ask Questions        |

---

## 🔮 Future Improvements

* Support multiple PDF documents
* Conversation memory across sessions
* Source citations in responses
* Dark mode UI
* Docker support
* Cloud deployment
* User authentication

---

## 👨‍💻 Author

**Kunal Walunj**

* AI & Data Science Student
* Passionate about Machine Learning, Generative AI, and NLP

---

## ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub.
