# Smart Career Recommendation using Data-Driven Intelligence

An integrated Machine Learning and Natural Language Processing web application built with **Python** and **Streamlit**. The system parses PDF resumes, extracts technical and multi-domain skills, fetches live job openings using the JSearch API, and verifies job posting authenticity using machine learning classification models trained on a fake job postings dataset.

## Team Members
- **Komara Manasa** (`23R11A6223`)
- **Yemma Shiva Shankar** (`23R11A6247`)
- **Karimangali Akshay** (`23R11A6221`)

**Project Guide:** Ms. Soujenya Voggu  
**Department:** Computer Science & Engineering (Cyber Security)  
**Institution:** Geethanjali College of Engineering and Technology (Autonomous), Hyderabad

---

## Abstract

![Project Abstract](1_Abstract/Abstract.png)

---

## Key Features
1. **Resume PDF Processing:** Extracts and cleans raw text from uploaded PDF resumes using `PyPDF2` and regular expressions.
2. **NLP Skill Extraction:** Identifies relevant skills from resumes across multiple domains using `spaCy` and boundary-aware pattern matching.
3. **Live Job Matching:** Queries the RapidAPI JSearch REST API using extracted skills (with fallback demonstration data when no API key is set).
4. **Job Authenticity Verification:** Compares **Random Forest**, **Support Vector Machine (SVM)**, **Logistic Regression**, and **Multinomial Naive Bayes** models on TF-IDF features to classify postings as **Authentic** or **Suspicious**.
5. **Explainable Output:** Displays confidence scores and supporting verification indicators from the job description.
6. **SQLite Storage:** Logs uploaded resumes, extracted skills, job searches, and verification history locally.
7. **Analytics Dashboard:** Visualizes model evaluation metrics (from `models/training_stats.json`) and historical verification records using Plotly.

---

## Repository Structure

```text
Minor_Project/
├── app.py                                   # Main Streamlit entry point (Home + Step 1)
├── requirements.txt                         # Python dependencies
├── .env.example                             # Environment variable template (no secrets)
├── .gitignore                               # Ignores .env, __pycache__, *.db, logs
├── README.md
├── SmartCareer_Project_Presentation.pptx    # Generated editable presentation deck
│
├── 1_Abstract/
│   └── Abstract.png                         # Official project abstract image (title, team, guide, abstract)
├── 2_Documentation/
│   ├── Mini_Project_Final_Report.pdf        # Complete mini project final report (72 pages)
│   └── SmartCareer_Research_Paper.pdf       # Project research paper / documentation
├── 3_PPTs/
│   ├── Design_Review_Presentation.pdf       # Review 1 / Design presentation (14 slides)
│   └── Minor_Project_Final_Presentation.pdf # Final review presentation (16 slides)
├── 4_User_Guide/
│   ├── User_Guide_and_Execution_Manual.docx # Software requirements & execution guide (Word)
│   └── User_Guide_and_Execution_Manual.pdf  # Previewable PDF version for GitHub
├── 5_Video_Recording/
│   ├── SmartCareer_Demo_Video.mp4           # Project demo video recording (6.26 MB)
│   └── README.md                            # Demo video description
│
├── .streamlit/config.toml
├── assets/custom.css
├── data/fake_job_postings.csv
├── database/db_handler.py
├── jobs/recommender.py
├── models/
│   ├── best_job_verifier.joblib
│   ├── tfidf_vectorizer.joblib
│   └── training_stats.json
├── pages/
│   ├── 1_Upload_Resume.py
│   ├── 2_Extract_Skills.py
│   ├── 3_Live_Jobs.py
│   ├── 4_Verify_Job.py
│   └── 5_Dashboard.py
├── resume/
│   ├── parser.py
│   └── cleaner.py
├── utils/nlp_skills.py
└── verification/
    ├── model.py
    └── trainer.py
```

---

## Installation and Setup

### 1. Prerequisites
- Python 3.8 or later (Python 3.10 / 3.11 recommended)
- Visual Studio Code (or any IDE) and a modern web browser

### 2. Install Dependencies
```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

### 3. API Setup (Optional for Live Job Search)
Create a `.env` file in the project root based on `.env.example`:
```env
RAPIDAPI_KEY=your_api_key_here
```
> **Note:** Never commit `.env` to GitHub. When `RAPIDAPI_KEY` is not configured, the application automatically uses built-in sample job listings for demonstration.

### 4. Training the Model (Optional — Pre-trained Models Included)
```bash
python -m verification.trainer
```
This reads `data/fake_job_postings.csv`, extracts TF-IDF features, compares Random Forest, SVM, Logistic Regression, and Multinomial Naive Bayes using Accuracy, Precision, Recall, and F1-score, and saves the best model, vectorizer, and metrics inside `models/`.

### 5. Running the Application
```bash
python -m streamlit run app.py
```
Open `http://localhost:8501` in your browser.

---

## Application Workflow
1. **Upload Resume** — Upload a PDF resume to extract and clean text.
2. **Extract Skills** — Run the NLP skill extraction pipeline.
3. **Live Match** — Search job openings matching the extracted skills.
4. **Verify Job** — Paste or select a job description to classify it as **Authentic** or **Suspicious** with confidence score and indicators.
5. **Dashboard** — Review model comparison metrics and SQLite verification logs.

---

## Tech Stack
- **Language & UI:** Python, Streamlit, Custom CSS
- **Resume & NLP:** PyPDF2, spaCy, NLTK, Regular Expressions (`re`)
- **Machine Learning:** scikit-learn (TF-IDF, Random Forest, SVM, Logistic Regression, Multinomial Naive Bayes), Joblib
- **APIs & Data:** RapidAPI (JSearch), Requests, python-dotenv, Pandas, NumPy
- **Database & Visualization:** SQLite3, Plotly

---

## Notes
- This project was developed as an academic mini-project at Geethanjali College of Engineering and Technology (Autonomous), Hyderabad.
- Verification predictions depend on the dataset used for training (`data/fake_job_postings.csv`) and should be treated as decision-support guidance rather than a guaranteed determination of job authenticity.
