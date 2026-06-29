# AI Agents

An intelligent multi-agent platform for academic project management and automated literature review generation, built with Streamlit, MongoDB, and AI/ML technologies.

## Features

### TeamCollab - Academic Project Management

- **Role-Based Dashboards** – Separate interfaces for Project Leads, Mentors, and Team Members
- **AI-Powered Project Suggestions** – Generate project ideas using LLaMA 3.2 via Ollama
- **Team Collaboration** – Invite members, manage roles, track contributions
- **Task Management** – Create, assign, and track task progress with status updates
- **File Submission** – Upload and manage project resources with GridFS storage
- **Skill Tracking** – Record and monitor team member skills and proficiency levels
- **Email Notifications** – Automated invitations and credential delivery via SMTP

### LitReview AI Agent

- **Multi-Source Search** – Query OpenAlex, arXiv, and Semantic Scholar simultaneously
- **Hybrid Ranking** – BM25 + semantic similarity ranking using sentence-transformers
- **PDF Processing** – Fetch and extract text from open-access papers (PyMuPDF/pdfminer)
- **Ontology Mapping** – Classify papers by CCS topics (ML, NLP, Computer Vision)
- **LLM Synthesis** – Generate literature reviews with GPT-4o-mini or TextRank fallback
- **Export Options** – Download as Markdown, BibTeX, or CSV corpus

## Tech Stack

| Component | Technology |
|-----------|------------|
| Frontend | Streamlit |
| Database | MongoDB (PyMongo, GridFS) |
| AI/LLM | Ollama (LLaMA 3.2), OpenAI GPT-4o-mini |
| NLP | sentence-transformers, NLTK, YAKE, TextRank |
| Search | OpenAlex API, arXiv API, Semantic Scholar API |
| PDF | PyMuPDF, pdfminer.six |
| Ranking | rank-bm25, rapidfuzz |

## Project Structure

```
AI-Agents/
├── project_root/              # TeamCollab Application
│   ├── app1.py                # Main entry point
│   └── pages/
│       ├── lead_dashboard.py
│       ├── member_dashboard.py
│       ├── mentor_dashboard.py
│       ├── scrum_task_planner.py
│       ├── report_generator.py
│       ├── literature_review.py
│       └── objectives_generator.py
├── AGENTNEW/                  # LitReview AI Agent
│   ├── app.py                 # Streamlit UI
│   ├── requirements.txt
│   └── backend/
│       ├── agent.py           # Core agent orchestration
│       ├── search.py          # Multi-source paper search
│       ├── rank.py            # Hybrid ranking (BM25 + embeddings)
│       ├── summarize.py       # LLM/TextRank summarization
│       ├── pdf_utils.py       # PDF fetch and extraction
│       ├── ontology.py        # Topic classification
│       ├── text_utils.py      # Keyword extraction
│       └── refs.py            # Reference formatting
└── README.md
```

## Prerequisites

- Python 3.10+
- MongoDB running on `localhost:27017`
- Ollama with LLaMA 3.2 model (for project suggestions)
- OpenAI API key (optional, for enhanced literature synthesis)

## Installation

```bash
# Clone the repository
git clone https://github.com/POOJASD24/AI---Agents.git
cd AI---Agents
```

### TeamCollab Setup

```bash
cd project_root
pip install streamlit pymongo requests
streamlit run app1.py
```

### LitReview Agent Setup

```bash
cd AGENTNEW
pip install -r requirements.txt

# Optional: Set OpenAI key for better synthesis
set OPENAI_API_KEY=your_key_here

streamlit run app.py
```

## Usage

### TeamCollab

1. Open `http://localhost:8501`
2. Register as a Team Lead and select your project domain
3. Generate AI project ideas or enter your own
4. Invite team members and mentors via email
5. Assign tasks, track progress, and submit work

### LitReview Agent

1. Open the LitReview app
2. Enter your research topic or project title
3. Click **Generate Literature Review**
4. Review synthesized output with citations
5. Download as Markdown, BibTeX, or CSV

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `MONGO_URI` | MongoDB connection string | `mongodb://localhost:27017/` |
| `EMAIL_USER` | SMTP email address | - |
| `EMAIL_PASS` | SMTP app password | - |
| `OPENAI_API_KEY` | OpenAI API key (optional) | - |

## License

This project is for academic use.
