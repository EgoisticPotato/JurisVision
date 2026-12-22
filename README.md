# JurisVision — Legal Assistance & Patent Analysis Platform

A full-stack web application designed to help innovators explore legal questions, compare patent documents using multiple NLP similarity methods, detect AI-generated text in uploaded PDFs, and browse/manage legal professionals.

> **Repository note**: Originally developed as a team project (`Saminathan-77/JurisVision`); fork maintained at `EgoisticPotato/JurisVision`.

---

## Features

- **Patent Similarity Analysis (`POST /patentanalysis`)**: Extracts text from two uploaded PDFs (`pdfplumber`), tokenizes with NLTK, and computes four similarity scores side-by-side:
  - **TF-IDF Cosine Similarity** (`scikit-learn`)
  - **LSI (Latent Semantic Indexing)** (`gensim`)
  - **LDA (Latent Dirichlet Allocation)** (`gensim`)
  - **Doc2Vec** (`gensim`)
- **AI-Generated Text Detection (`POST /detectai`)**: Extracts PDF text and classifies it as `AI-generated` or `Human-written` using Google Gemini (`gemini-pro`).
- **Multi-Page React Client (`client/`)**:
  - `AboutUs` (`/`) — overview & landing page
  - `ChatBot` (`/chatbot`) — legal Q&A interface
  - `PatentAnalysis` (`/patentanalysis`) — PDF comparison UI
  - `Detect` (`/detect`) — AI-generated text detection UI
  - `LawyerSearch` (`/lawyersearch`) & `AddLawyer` (`/addlawyer`) — lawyer directory workflows
  - `Login` (`/login`) & `Signup` (`/signup`) — Firebase authentication

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, Uvicorn, `pdfplumber`, NLTK, Gensim (`LSI`, `LDA`, `Doc2Vec`), `scikit-learn`, NumPy, `google-generativeai` |
| Frontend | React 18, Vite (SWC), React Router 6, Material UI (`@mui/material`), Tailwind CSS, Framer Motion, Axios, Lucide React, Firebase |

---

## Project Structure

```
JurisVision/
├── app.py                   # FastAPI server (/patentanalysis, /detectai)
├── requirements.txt         # Python backend dependencies
├── package.json             # Frontend dependencies
├── models/                  # Supporting model assets
└── client/
    └── src/
        ├── App.jsx          # Route definitions
        └── Pages/           # AboutUs, ChatBot, PatentAnalysis, Detect, LawyerSearch, AddLawyer, Login, Signup
```

---

## Setup & Running Locally

### 1. Backend
```bash
pip install -r requirements.txt
pip install google-generativeai python-dotenv
```
Create a `.env` file with:
```env
GEMINI_API_KEY=your_gemini_api_key
```
Start the FastAPI server (runs on `http://localhost:8000`):
```bash
uvicorn app:app --reload
```
*(Note: CORS in `app.py` is configured for `http://localhost:5173`. Note also that `app.py` defines `app = FastAPI()` twice—the second instance hosts `/patentanalysis`, so merge both routes onto one app instance if you need `/detectai` active alongside `/patentanalysis`.)*

### 2. Frontend
```bash
cd client
npm install
npm run dev
```
Open `http://localhost:5173`.
