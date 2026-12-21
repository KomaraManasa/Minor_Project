# User Guide & Execution Manual
## Smart Career Recommendation using Data-Driven Intelligence

**Team:** Komara Manasa (`23R11A6223`), Yemma Shiva Shankar (`23R11A6247`), Karimangali Akshay (`23R11A6221`)  
**Project Guide:** Ms. Soujenya Voggu  
**Department:** CSE (Cyber Security), Geethanjali College of Engineering and Technology (Autonomous), Hyderabad

---

## 1. Softwares & Tools Used

| Category | Software / Library | Purpose |
| :--- | :--- | :--- |
| Operating System | Windows 10 / 11 (or macOS / Linux) | Runtime environment |
| Programming Language | Python 3.10 / 3.11+ | Core backend & ML logic |
| IDE | Visual Studio Code (VS Code) | Code editing & terminal execution |
| Web Framework | Streamlit | Multi-page interactive web interface |
| Document Processing | PyPDF2, Regular Expressions (`re`) | PDF text extraction & cleaning |
| NLP | spaCy (`en_core_web_sm`), NLTK | Skill extraction & text processing |
| Machine Learning | scikit-learn, Joblib | TF-IDF vectorization & model classification |
| Data Handling | Pandas, NumPy | Dataset & metrics handling |
| Live Job Search | RapidAPI JSearch API, Requests, python-dotenv | Real-time job listing retrieval |
| Database | SQLite3 | Local storage for resumes, skills, jobs & logs |
| Visualization | Plotly Express | Interactive analytics charts |
| Version Control | Git & GitHub | Source code & documentation management |

---

## 2. Step-by-Step Installation & Execution

### Step 1: Clone or Open the Project Folder
```bash
git clone https://github.com/KomaraManasa/Minor_Project.git
cd Minor_Project
```
*(Or open the `SmartCareerRecommendation` folder directly in VS Code.)*

### Step 2: Install Python Dependencies
Open the terminal inside VS Code and run:
```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

### Step 3: Configure API Key (Optional)
1. Copy `.env.example` and rename the copy to `.env`.
2. Replace `your_api_key_here` with your RapidAPI JSearch API key:
   ```env
   RAPIDAPI_KEY=your_actual_key_here
   ```
3. If you do not add a key, the app automatically falls back to built-in demonstration job listings so every screen works without errors.

### Step 4: Train / Re-train the ML Models (Optional)
Pre-trained models are already included inside `models/`. To retrain from `data/fake_job_postings.csv`:
```bash
python -m verification.trainer
```

### Step 5: Run the Streamlit Application
```bash
python -m streamlit run app.py
```
Your browser will open automatically at:
```text
http://localhost:8501
```

---

## 3. Step-by-Step Usage Guide

1. **Step 1 — Home / Upload Resume (`1_Upload_Resume.py`)**
   - Upload a resume in PDF format.
   - Click **Parse and Preprocess Resume** to extract and clean text.
   - The resume is stored in SQLite and assigned a Database ID.
2. **Step 2 — Extract Skills (`2_Extract_Skills.py`)**
   - Click **Run Skill Extraction Pipeline**.
   - Review the extracted skills list and proceed to Step 3.
3. **Step 3 — Live Match (`3_Live_Jobs.py`)**
   - Set preferred location and number of jobs, then click **Fetch Career Recommendations**.
   - Click **Apply Now** to visit a posting or select a job to verify its authenticity.
4. **Step 4 — Verify Job (`4_Verify_Job.py`)**
   - The selected job description loads automatically (or paste any job description manually).
   - Click **Run ML Verification Pipeline**.
   - View the **Authentic / Suspicious** classification, confidence score, and key decision explanations.
5. **Step 5 — Analytics Dashboard (`5_Dashboard.py`)**
   - Inspect saved resume count, verification count, model comparison bar chart, Authentic vs. Suspicious chart, and SQLite audit logs.

---

## 4. Troubleshooting
- **`ModuleNotFoundError`:** Run `pip install -r requirements.txt` using the same Python interpreter you run Streamlit with (`python -m pip install -r requirements.txt`).
- **Port 8501 already in use:** Run `python -m streamlit run app.py --server.port 8502`.
- **spaCy model missing:** Run `python -m spacy download en_core_web_sm`.
- **No skills extracted:** Ensure the PDF contains selectable text (scanned image-only PDFs are not supported without OCR).
