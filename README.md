[README.md](https://github.com/user-attachments/files/36644627/README.md)
# AI Resume Analyzer & Career Recommendation Agent

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-Vector%20Search-0467DF)
![Groq](https://img.shields.io/badge/Groq-Qwen3.8--27B-F55036)

Upload a resume and get a structured profile, the jobs that fit it best, and practical career advice.

The app extracts text from a PDF or DOCX resume and uses a large language model to turn it into structured data. It then uses Retrieval-Augmented Generation (RAG) to match the candidate with jobs stored in the system.

## Features

- **Resume parsing:** extracts text from PDF and DOCX files.
- **AI analysis:** produces a professional summary, technical skills, soft skills, education and experience.
- **Job matching with RAG:** retrieves the closest jobs by meaning, then gives each one a match score and a short explanation.
- **Career advice:** points out skill gaps and suggests skills to learn, certifications and learning resources.
- **Job management:** create, read, update, delete and search job listings through the API.
- **User accounts:** registration and login with bcrypt-hashed passwords and JWT tokens.
- **Web dashboard:** a lightweight interface in plain HTML, CSS and JavaScript.

## How It Works

```mermaid
flowchart TD
    A[Resume: PDF or DOCX] --> B[Text extraction]
    B --> C[LLM analysis on Groq]
    C --> D[(SQLite)]
    D --> E[Candidate profile]
    J[(Job listings)] --> F[Sentence embeddings]
    E --> F
    F --> G[FAISS search: top 3 jobs]
    G --> H[LLM scoring and explanation]
    E --> I[LLM career advice]
```

1. **Extract:** the resume text is read and saved to the database.
2. **Analyze:** the LLM returns the key information as JSON.
3. **Retrieve:** the profile and all jobs are embedded with `all-MiniLM-L6-v2`, and FAISS finds the three nearest jobs.
4. **Generate:** the LLM scores each retrieved job from 0 to 100% and explains why it fits.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | FastAPI, Pydantic |
| LLM | Qwen3.8-27B through the Groq API |
| Embeddings | Sentence Transformers (`all-MiniLM-L6-v2`) |
| Vector search | FAISS (`IndexFlatL2`) |
| Database | SQLite |
| Authentication | PyJWT, Passlib (bcrypt) |
| File parsing | PyPDF2, python-docx |
| Frontend | HTML, CSS, JavaScript |

## Getting Started

### Prerequisites

- Python 3.10 or later
- A [Groq API key](https://console.groq.com/keys)

### 1. Clone the repository

```bash
git clone https://github.com/Ganna-Eslam/AI_Resume_Analyzer.git
cd AI_Resume_Analyzer
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
```

### 3. Install the dependencies

```bash
pip install fastapi uvicorn "pydantic[email]" python-multipart PyJWT "passlib[bcrypt]" PyPDF2 python-docx groq faiss-cpu sentence-transformers numpy
```

### 4. Configure the keys

In `main.py`, set these two values to your own:

| Variable | Description |
| --- | --- |
| `GROQ_API_KEY` | Your Groq API key |
| `SECRET_KEY` | A long random string used to sign JWT tokens |

> **Important:** never commit real keys to a public repository.

### 5. Start the API

```bash
uvicorn main:app --reload
```

The embedding model is downloaded the first time the server starts. The API runs at `http://127.0.0.1:8000`, with interactive documentation at `http://127.0.0.1:8000/docs`.

### 6. Open the web app

Open `index.html` in your browser while the API is running.

## Usage

1. Register an account and log in.
2. Add a few jobs using the **Admin: Add New Job** form.
3. Upload a resume and click **Upload & Analyze**.
4. Click **Match Jobs** or **Get Career Advice**.

## API Reference

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/register` | Create a user account |
| `POST` | `/login` | Log in and receive a JWT token |
| `POST` | `/upload-resume?user_id={id}` | Upload a PDF or DOCX resume |
| `POST` | `/analyze-resume/{resume_id}` | Analyze an uploaded resume |
| `GET` | `/match-jobs/{resume_id}` | Get the top matching jobs |
| `GET` | `/career-advice/{resume_id}` | Get career advice |
| `POST` | `/jobs` | Add a job |
| `GET` | `/jobs?search={keyword}` | List jobs, or search by title or skill |
| `GET` | `/jobs/{job_id}` | Get one job |
| `PUT` | `/jobs/{job_id}` | Update a job |
| `DELETE` | `/jobs/{job_id}` | Delete a job |

Run the analysis step before requesting job matches or career advice.

**Example response from `/match-jobs/{resume_id}`** (illustrative values):

```json
{
  "candidate_profile_preview": "Summary: AI engineer with experience in...",
  "ai_recommendations": {
    "matches": [
      {
        "job_id": 1,
        "job_title": "AI Engineer",
        "matching_score": "90%",
        "explanation": "Strong overlap in Python, FastAPI and RAG."
      }
    ]
  }
}
```

## Project Structure

```text
AI_Resume_Analyzer/
├── main.py                  # FastAPI backend, LLM calls and RAG pipeline
├── index.html               # Web interface
├── app.js                   # Frontend logic and API calls
├── style.css                # Styling
├── resume_analyzer.db       # SQLite database (users, jobs, resumes)
└── resume_analyzer.sqbpro   # DB Browser for SQLite project file
```

## Current Limitations

- The API issues JWT tokens at login but does not yet require them on other endpoints, so it is intended for local use and demos.
- Scanned resumes without a text layer are not supported, because the app does not use OCR.
- Match scores are generated by the LLM and should be treated as guidance.

## Roadmap

- [ ] Load keys from environment variables
- [ ] Enforce JWT authentication and an admin role for job management
- [ ] Add OCR for scanned resumes
- [ ] Store job embeddings instead of recomputing them for every request

## Author

**Ganna Eslam Yousry**

[GitHub](https://github.com/Ganna-Eslam) · [LinkedIn](https://www.linkedin.com/in/ganna-eslam)
