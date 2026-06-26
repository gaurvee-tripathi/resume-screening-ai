# resume-screening-ai
An AI-powered system that analyzes resumes and automatically classifies them into job roles using Natural Language Processing (NLP) and Machine Learning.  
resume-screening-ai/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── routes/
│   │   │   │   ├── resumes.py        # Upload and retrieve resumes
│   │   │   │   ├── classify.py       # Classification endpoints
│   │   │   │   └── candidates.py     # Candidate management
│   │   │   └── deps.py               # Dependency injection
│   │   ├── core/
│   │   │   ├── config.py             # App settings
│   │   │   └── security.py           # Auth (API key)
│   │   ├── models/
│   │   │   ├── resume.py             # SQLAlchemy ORM models
│   │   │   └── candidate.py
│   │   ├── services/
│   │   │   ├── parser.py             # Resume text extraction
│   │   │   ├── nlp.py                # spaCy entity extraction
│   │   │   ├── classifier.py         # Role classification logic
│   │   │   └── scorer.py             # Match scoring
│   │   ├── tasks/
│   │   │   └── process_resume.py     # Celery async tasks
│   │   └── main.py                   # FastAPI app entry point
│   ├── ml/
│   │   ├── train.py                  # Model training script
│   │   ├── evaluate.py               # Evaluation metrics
│   │   ├── data/                     # Labeled training data
│   │   └── models/                   # Saved model artifacts
│   ├── tests/
│   │   ├── test_parser.py
│   │   ├── test_classifier.py
│   │   └── test_api.py
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── App.jsx
│   ├── public/
│   └── package.json
├── docker-compose.yml
├── .env.example
└── README.md
