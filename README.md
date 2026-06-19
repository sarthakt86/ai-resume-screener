# 🤖 AI Resume Screening & Job Matching Platform

> An intelligent recruitment automation system that parses resumes, matches candidates to job descriptions using LLMs, generates ATS scores, and auto-creates interview questions — powered by NLP and Generative AI.

---

## 🚀 Demo
> _Coming soon — will be updated with screenshots and live demo link_

---

## 🧠 About The Project

Manual resume screening is slow, inconsistent, and biased toward keyword matching. This platform automates the entire process using **NLP and LLMs** to:

1. Parse resumes and extract structured information (skills, experience, education)
2. Semantically match candidates to job descriptions using embeddings
3. Generate ATS compatibility scores with skill-gap analysis
4. Auto-generate role-specific interview questions using Gemini API

---

## ⚙️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Python |
| AI Orchestration | LangChain |
| LLM | Gemini API (Google) |
| NLP | Scikit-Learn, SpaCy, NLTK |
| Embeddings | Sentence Transformers |
| Backend API | FastAPI |
| Database | MySQL |
| Frontend (planned) | Streamlit |

---

## ✨ Features

- 📄 Automated resume parsing with 85%+ field-level accuracy
- 🔗 LLM-based semantic job matching (beyond keyword search)
- 📊 ATS score generation with skill-gap feedback
- ❓ Auto-generated interview questions per candidate
- 🏆 Candidate ranking against JD requirements
- 📬 Recruiter dashboard (planned)

---

## 🏗️ Architecture

```
Resume (PDF/DOCX)
    ↓
NLP Parser → Extracted Fields (Skills, Exp, Education)
    ↓
Embedding Model → Candidate Vector
    ↓
JD Embedding → Similarity Score
    ↓
LLM (Gemini) → ATS Score + Skill Gap + Interview Questions
    ↓
FastAPI Response → Recruiter Dashboard
```

---

## 📁 Project Structure

```
ai-resume-screener/
├── app/
│   ├── main.py            # FastAPI entry point
│   ├── parser.py          # Resume parsing & NLP extraction
│   ├── matcher.py         # JD-candidate semantic matching
│   ├── scorer.py          # ATS score & skill gap analysis
│   └── question_gen.py    # Interview question generation
├── data/
│   └── resumes/           # Upload resumes here
├── requirements.txt
└── README.md
```

---

## 🛠️ Setup & Installation

```bash
# Clone the repo
git clone https://github.com/sarthakt86/sarthakt86.git
cd ai-resume-screener

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set environment variables
export GEMINI_API_KEY=your_gemini_api_key

# Run the app
uvicorn app.main:app --reload
```

---

## 📌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/upload/resume` | Upload candidate resume |
| POST | `/upload/jd` | Upload job description |
| GET | `/match` | Get ATS score & match result |
| GET | `/questions` | Get interview questions |

---

## 🗺️ Roadmap

- [x] Resume NLP parser
- [x] Semantic JD matching
- [x] ATS score generator
- [x] Interview question generation
- [ ] Streamlit recruiter dashboard
- [ ] Bulk resume processing
- [ ] Docker containerization
- [ ] Deploy on AWS

---

## 👨‍💻 Author

**Sarthak Tiwary**
- 📧 sarthaktiwary01@gmail.com
- 🔗 [LinkedIn](https://www.linkedin.com/in/sarthak-tiwary-4b7639237/)
- 🐙 [GitHub](https://github.com/sarthakt86/sarthakt86)
