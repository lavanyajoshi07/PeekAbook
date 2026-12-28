# PeekABook

> PeekABook converts lecture notes and diagrams into source-grounded Q&A notes, flip-card quizzes, and adaptive weak-topic insights for faster exam preparation.

- **Project Area:** Education and Learning Tools
- **Target User:** College and university students (ages 18–24) preparing for exams or placements

---

## Core Features

1. **Notes Mode** — Concise, source-grounded Q&A notes displayed openly with clickable page citations back to the original document.
2. **Quiz Mode** — Interactive flip-card multiple-choice questions (MCQs) with realistic distractors and a **Sure vs. Guess** confidence toggle.
3. **Time Mode** — Time-boxed study sessions that prioritize high-yield and shaky concepts so you focus where it matters most.
4. **Diagram Occlusion** — Masks labels on uploaded diagrams using PaddleOCR bounding boxes for active visual recall.
5. **Topic Insights** — Categorizes strong and weak topics with one-click **Revisit Topic** and **Quick Quiz** actions.

---

## AI & Extraction Pipeline

PeekABook processes uploaded PDFs, lecture notes, and diagram images through a three-stage pipeline:

1. **Document Parsing (`PyMuPDF`)** — Extracts structured text, page numbers, and embedded images from uploaded lecture PDFs to preserve exact source citations.
2. **Diagram Text & Bounding Box Detection (`PaddleOCR`)** — Detects text labels and bounding box coordinates inside extracted or uploaded diagrams so labels can be masked interactively in Diagram Occlusion mode.
3. **Study Content Generation (`Google Gemini API`)** — Synthesizes concise, source-grounded Q&A notes, realistic MCQ distractors, and topic tags anchored to the extracted page content.

---

## Tech Stack

| Layer | Technology | Location |
| --- | --- | --- |
| **Frontend** | Next.js (TypeScript) + Tailwind CSS | `/frontend` |
| **Backend** | FastAPI (Python) + PyMuPDF + PaddleOCR + Google Gemini API | `/backend` |
| **Database** | PostgreSQL | — |
| **Authentication** | JWT Authentication (`HS256`) | — |
| **Deployment** | Vercel (frontend) + Render (backend) | — |

---

## Repository Structure

```text
PeekABook/
├── frontend/          # Next.js (TypeScript) + Tailwind CSS client app (planned)
├── backend/           # FastAPI (Python) API & AI extraction pipeline (planned)
├── .env.example       # Safe template for required environment variables
├── .gitignore         # Git ignore rules for env, Node, Python, uploads, and IDE files
└── README.md          # Project overview and setup documentation
```

---

## Environment Variables

Copy [`.env.example`](.env.example) and fill in your local or deployment values (never commit real secrets):

- **Backend (`/backend/.env` or root `.env`):**
  - `DATABASE_URL` — PostgreSQL connection string
  - `JWT_SECRET` — Secret key used to sign JWT tokens
  - `JWT_ALGORITHM` — JWT signing algorithm (default: `HS256`)
  - `JWT_EXPIRE_MINUTES` — Token expiration window in minutes (default: `1440`)
  - `GEMINI_API_KEY` — Google Gemini API key
  - `FRONTEND_URL` — Allowed frontend origin for CORS (default: `http://localhost:3000`)
- **Frontend (`/frontend/.env.local`):**
  - `NEXT_PUBLIC_API_URL` — Base URL of the FastAPI backend (default: `http://localhost:8000`)

---

## Local Setup

> **Note:** Create your local environment files from `.env.example` before starting the servers, and ensure PostgreSQL is running locally.

### 1. Backend (FastAPI)

```bash
cd backend

# Create and activate a virtual environment
python -m venv .venv
# macOS / Linux:
source .venv/bin/activate
# Windows (PowerShell):
# .\.venv\Scripts\Activate.ps1

# Install dependencies
pip install -r requirements.txt

# Configure environment variables (copy from root .env.example)
cp ../.env.example .env

# Run the development server
uvicorn main:app --reload --port 8000
```

The API will be available at `http://localhost:8000` (interactive docs at `http://localhost:8000/docs`).

### 2. Frontend (Next.js)

```bash
cd frontend

# Install dependencies
npm install

# Configure environment variables (set NEXT_PUBLIC_API_URL from ../.env.example)
cp ../.env.example .env.local

# Run the development server
npm run dev
```

The web app will be available at `http://localhost:3000`.

---

## License

This project is licensed under the **MIT License**.

```text
MIT License

Copyright (c) 2026 PeekABook Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
