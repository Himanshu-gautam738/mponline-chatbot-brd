# MPOnline FAQ Chatbot 🤖

Production-ready full-stack FAQ chatbot built with FastAPI, React (Vite), PostgreSQL, FAISS, OCR via Tesseract, and a grounded RAG pipeline.
The chatbot answers only from uploaded MPOnline documents and escalates uncertain cases to experts.

---

## 🚀 Features

* RAG-based FAQ answering with OpenAI or Gemini
* PDF and image document upload with OCR
* FAISS local vector search
* PostgreSQL-backed authentication, chat history, grievance system, expert queue, feedback, and analytics
* JWT authentication with `user`, `admin`, and `expert` roles
* React frontend with chat, upload, dashboard, grievance, and expert workflows
* Hindi and English response support

---

## 🧠 Project Documents

* 📄 Chatbot_BRD.pdf

---

## ⚙️ Backend Setup

1. Create PostgreSQL database:

```
CREATE DATABASE faq_chatbot;
```

2. Create and activate virtual environment

3. Install dependencies:

```
pip install -r requirements.txt
```

4. Setup environment variables
   Copy `.env.example` → `.env` and update:

* DATABASE_URL
* SECRET_KEY
* BOOTSTRAP_ADMIN_*
* LLM_PROVIDER
* OPENAI_API_KEY or GEMINI_API_KEY
* TESSERACT_CMD (Windows only)

5. Install Tesseract OCR

6. Run backend:

```
uvicorn app.main:app --reload
```

---

## 💻 Frontend Setup

1. Go to frontend folder:

```
cd frontend
```

2. Install dependencies:

```
npm install
```

3. Create `.env` file:

```
VITE_API_BASE_URL=http://localhost:8000/api
```

4. Run frontend:

```
npm run dev
```

---

## 🔄 System Workflow

1. Start backend with admin credentials in `.env`
2. Login as admin and upload documents
3. Users can register and ask questions
4. Users can submit grievances
5. Admin/Expert can manage queries and escalations
6. View analytics in dashboard

---

## 💬 Chat Experience

* Multiple chat sessions (like ChatGPT)
* Start new chats anytime
* Previous chats saved in sidebar

---

## 🔍 RAG Pipeline

1. Upload PDF/Image documents
2. Extract text (PDF + OCR via Tesseract)
3. Clean and chunk text
4. Generate embeddings (OpenAI / Gemini)
5. Store in FAISS
6. Retrieve relevant chunks
7. Generate answer from context
8. If low confidence → "I don't know" + escalation

---

## 📘 API Documentation

See `API_DOCUMENTATION.md` for endpoint details.

---

## 🛠️ Tech Stack

* Backend: FastAPI
* Frontend: React (Vite)
* Database: PostgreSQL
* Vector DB: FAISS
* AI Models: OpenAI / Gemini
* OCR: Tesseract

---

## 👨‍💻 Author

Himanshu Gautam
