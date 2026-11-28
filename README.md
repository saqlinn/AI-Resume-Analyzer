# AI Resume Analyzer

An AI-powered resume analysis application that helps candidates evaluate their resumes, identify skill gaps, and understand how well their profiles align with target job roles.

## Live Application

- **Frontend:** https://ai-resume-analyzer-steel-theta.vercel.app/
- **Backend API (Render):** https://backend-for-ats-model.onrender.com

## Screenshots

### Resume Analyzer Dashboard
<img width="947" height="453" alt="Screenshot 2026-11-28 215014" src="https://github.com/user-attachments/assets/bb5841c0-79c6-4fcb-850b-ba778ef3affc" />

### Resume Analysis Results
<img width="943" height="461" alt="image" src="https://github.com/user-attachments/assets/afbd3c7f-6c93-45a5-a84b-01e6523823a2" />

## Overview

The application analyzes uploaded resumes and presents insights that can help candidates improve their profiles. It extracts relevant information, evaluates skills, highlights areas for improvement, and provides job-role matching insights through a web interface.

## Key Features

- Resume upload and analysis.
- Resume information and skill extraction.
- ATS-oriented resume evaluation.
- Identification of missing or relevant skills.
- Resume improvement suggestions.
- Job-role relevance and matching insights.

## Technology Stack

| Area | Technology |
|---|---|
| Frontend | React, TypeScript |
| Build Tool | Vite |
| UI | Tailwind CSS, shadcn/ui |
| Backend API | Python, FastAPI |
| Machine Learning | scikit-learn |
| Data Services | Supabase |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |

## Requirements

- Python 3.10+
- Node.js (LTS recommended)
- npm
- Git

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/saqlinn/AI-Resume-Analyzer.git
cd AI-Resume-Analyzer
```

### 2. Set up the frontend

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL printed in your terminal.

### 3. Set up the backend

Create and activate a Python virtual environment:

**Windows PowerShell**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python -m venv .venv
source .venv/bin/activate
```

Install backend dependencies using the backend's requirements file:

```bash
pip install -r requirements.txt
```

Configure the environment variables required by the backend in a `.env` file. Do not commit API keys, credentials, or other secrets.

Start the API using the backend entry point configured in your project. For example, if the FastAPI application instance is `app` in `main.py`:

```bash
uvicorn main:app --reload
```

If the entry point is inside a package or subdirectory, adjust the module path accordingly.

## How It Works

1. The user uploads a resume.
2. The backend extracts relevant resume information.
3. The analysis pipeline identifies skills and evaluates role relevance.
4. The application highlights detected skills and potential gaps.
5. The results are returned to the frontend for the user to review.

## Project Structure

```text
AI-Resume-Analyzer/
├── public/             # Static assets
├── src/                # Frontend application
├── supabase/           # Supabase configuration and resources
├── package.json        # Frontend dependencies and scripts
├── vite.config.ts      # Vite configuration
└── README.md
```

The backend may be maintained in a separate directory or repository; follow its own project structure and requirements when setting it up locally.

## Deployment

- **Frontend deployment:** Vercel
  https://ai-resume-analyzer-steel-theta.vercel.app/
- **Backend deployment:** Render
  https://backend-for-ats-model.onrender.com

## Author

**Saqlin Mustaq M**

- GitHub: https://github.com/saqlinn
- LinkedIn: https://www.linkedin.com/in/saqlin-mustaq-94021129a/
