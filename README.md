ATS Resume Screening System

An NLP and Machine Learning-based Applicant Tracking System (ATS) designed to analyze resumes and compare them with Job Descriptions (JD) to identify suitable candidates.

📌 Project Overview

The ATS Resume Screening System automates the initial resume screening process by extracting relevant information from candidate resumes and matching it against job requirements.

The system aims to reduce manual screening efforts and help recruiters identify candidates whose qualifications and skills align with a given job description.

🎯 Project Objectives
Automate resume screening.
Extract relevant information from resumes.
Identify technical and professional skills.
Compare resumes with Job Descriptions.
Calculate resume matching scores.
Rank candidates based on job relevance.
🚀 Key Features
Resume text extraction from PDF and DOCX files.
Text preprocessing using NLP techniques.
Tokenization and stopword removal.
Stemming and Lemmatization.
Keyword and skill extraction.
Resume and JD similarity calculation.
Candidate ranking based on matching scores.
🛠️ Technologies Used
Technology	Purpose
Python	Core programming language
NLTK	NLP preprocessing
spaCy	Text processing and entity extraction
Scikit-learn	Machine Learning
Pandas	Data processing
NumPy	Numerical operations
PyMuPDF	PDF text extraction
TF-IDF	Text feature extraction
Cosine Similarity	Resume-JD matching
⚙️ Project Workflow
Upload a Job Description.
Upload candidate resumes.
Extract text from resumes.
Preprocess the extracted text.
Extract skills and relevant keywords.
Compare resume content with the Job Description.
Calculate matching scores.
Rank candidates based on relevance.
📂 Project Structure
text
ATS-Resume-Screening-System/
│
├── app.py
├── README.md
├── requirements.txt
│
├── resumes/
│
├── models/
│
└── utils/
    ├── preprocessing.py
    ├── resume_parser.py
    └── matching.py


Note: This is a suggested project structure and can be updated as development progresses.

💻 Installation and Setup
1. Clone the repository
bash
git clone https://github.com/ravindrasinghsongara/ATS-Resume-Screening-System.git

2. Navigate to the project folder
bash
cd ATS-Resume-Screening-System

3. Create a virtual environment
bash
python -m venv venv

4. Activate the virtual environment

For Windows:

bash
venv\Scripts\activate

5. Install dependencies
bash
pip install -r requirements.txt

6. Run the project
bash
python app.py

🔬 NLP Techniques

The project explores the following NLP techniques:

Tokenization
Stopword Removal
Stemming
Lemmatization
TF-IDF Vectorization
Cosine Similarity
Keyword Extraction.
