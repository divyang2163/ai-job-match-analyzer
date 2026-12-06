
# 🤖 AI Job Match Analyzer

A Python-based job analysis tool that helps students and job seekers compare their technical skills with job descriptions, identify skill gaps, and discover what to learn next.

The application supports resume uploads, calculates technical skill match percentages, generates personalized learning roadmaps, and allows users to download their analysis as a Word document.

Built using **Python and Streamlit**, the project includes both an interactive web application and a command-line version.

## 🌐 Live Application

**Try the application here:**

https://divyang-ai-job-match-analyzer.streamlit.app/

No installation is required to use the online version.

## 🚀 Features

- Compare technical skills with job descriptions
- Upload resumes in PDF or DOCX format
- Automatically extract text from uploaded resumes
- Combine manually entered skills with resume content
- Recognize 28 technical skill categories
- Calculate a technical skill match percentage
- Display matched and missing skills
- Generate score-based recommendations
- Create personalized skills learning roadmaps
- Suggest learning topics and practical projects
- Download personalized job match reports in Word format
- Recognize common skill aliases such as ML, JS, AWS, and GCP
- Interactive web interface built with Streamlit
- Command-line version for local use

## 📌 Version History

| Version | Major Features |
|---|---|
| V1 | Skill matching, match scores, recommendations, Streamlit interface, and learning roadmap |
| V2 | PDF and DOCX resume uploads and automatic text extraction |
| V3 | Downloadable Word analysis reports with personalized learning roadmaps |

## 📄 Resume Analysis

Users can upload their resumes directly instead of manually entering all their technical skills.

Supported file formats:

- PDF (.pdf)
- Microsoft Word (.docx)

The application extracts resume text and identifies recognized technical skills using its predefined skill database.

Users can also manually enter additional skills alongside their uploaded resume.

## 📥 Downloadable Job Match Report

Introduced in V3, this feature allows users to download their analysis as a Microsoft Word document.

Each report includes:

- Technical skill match percentage
- Matched skills
- Missing skills
- Score-based recommendations
- Personalized learning roadmap
- Suggested hands-on projects
- Disclaimer explaining scoring limitations

Reports can be saved for future reference and used to plan technical skill development.

## 📚 Personalized Skills Learning Roadmap

For each missing skill, the application provides:

1. A recommended learning topic
2. A suggested hands-on practice project

### Example

**Your Skills:**

Python, SQL, GitHub, Excel, Pandas

**Job Requirements:**

Python, SQL, Docker, AWS, Pandas, Machine Learning, GitHub, TensorFlow

**Match Results:**

- Match Score: 50%
- Matched Skills: Python, SQL, GitHub, Pandas
- Missing Skills: Docker, AWS, Machine Learning, TensorFlow

**Suggested Learning Roadmap:**

| Missing Skill | What to Learn | Practice Project |
|---|---|---|
| Docker | Containers, images, Dockerfiles | Containerize a Python application |
| AWS | IAM, S3, EC2, cloud fundamentals | Deploy a small application |
| Machine Learning | Supervised learning and evaluation | Build a prediction model |
| TensorFlow | Tensors, Keras, neural networks | Build a neural network |

The roadmap uses predefined recommendations and is intended as a learning guide rather than a verified assessment of job eligibility.

## 🛠️ Technologies Used

- Python
- Streamlit
- pypdf
- python-docx
- Regular Expressions (Regex)
- Python Dictionaries and Lists
- Functions and Conditional Logic
- String Processing
- In-Memory File Processing (BytesIO)
- Git and GitHub

## 📁 Project Structure

```text
ai-job-match-analyzer/
│
├── app.py
├── main.py
├── requirements.txt
└── README.md
```

### app.py

Runs the interactive Streamlit application, including resume extraction, skill matching, learning roadmaps, and downloadable report generation.

### main.py

Runs the command-line version of the job analyzer.

### requirements.txt

Contains the dependencies required to run the web application.

## ▶️ Run the Web Application Locally

### 1. Clone the repository

```bash
git clone https://github.com/divyang2163/ai-job-match-analyzer.git
cd ai-job-match-analyzer
```

### 2. Install dependencies

```bash
python3 -m pip install -r requirements.txt
```

### 3. Start Streamlit

```bash
python3 -m streamlit run app.py
```

The application will open in your web browser.

## 💻 Run the Command-Line Version

```bash
python3 main.py
```

Enter your technical skills and paste a job description to receive the analysis.

Resume uploads, personalized learning roadmaps, and downloadable reports are currently available in the Streamlit application.

## 🧠 How It Works

### Step 1: Resume Text Extraction

The application extracts text from uploaded PDF or DOCX resumes and combines it with any manually entered skills.

### Step 2: Skill Detection

A predefined dictionary of technical skills and aliases is used alongside regular expressions to identify recognized skills.

### Step 3: Skill Comparison

Detected job skills are compared against the user's recognized skills and separated into matched and missing skills.

### Step 4: Match Score Calculation

```text
Match Score = (Matched Skills / Detected Job Skills) × 100
```

All recognized job skills currently have equal weight.

### Step 5: Recommendation

The application generates a recommendation based on the calculated match score.

### Step 6: Personalized Learning Roadmap

For each missing skill, the application retrieves a predefined learning topic and suggested practice project.

### Step 7: Report Generation

The application uses python-docx to generate a structured Word document. The document is created in memory using BytesIO and made available through a download button.

## 🧪 Testing and Validation

The application has been locally tested for:

- Technical skill detection
- Match score calculations
- Matched and missing skill identification
- Personalized learning roadmap generation
- Word report generation and download

A V3 test containing eight recognized job skills and four matching skills successfully produced a 50% match score and a downloadable Word report containing the expected analysis.

## ⚠️ Current Limitations

- Uses rule-based skill detection rather than a trained machine-learning model
- Recognizes skills included in its predefined database
- Does not evaluate actual technical proficiency
- Does not evaluate years of experience, education, or certifications
- Does not distinguish required skills from preferred skills
- Scanned or image-only PDF resumes may not be readable
- Learning recommendations are predefined
- Match scores indicate detected skill overlap, not hiring predictions

## 🔮 Future Improvements

- Add NLP-based skill extraction
- Introduce AI-generated job-fit explanations
- Add weighted scoring for required and preferred skills
- Detect education and experience requirements
- Provide personalized resume improvement suggestions
- Add relevant learning resources to the roadmap
- Expand the technical skills database
- Support scanned resumes using OCR
- Introduce PDF report downloads
- Support comparison against multiple job descriptions

## 🎯 Project Purpose

I built this project to strengthen my Python programming skills and apply what I have learned about data processing, conditional logic, dictionaries, document processing, and application development.

The goal is to create a practical tool that helps students and job seekers understand technical skill requirements and identify opportunities for improvement.

This project continues to evolve as I develop my knowledge of machine learning, natural language processing, and AI application development.

## 👤 Author

**Divyang Parikh**

Computer Science & Information Systems Student | AI Concentration

[GitHub](https://github.com/divyang2163) | [LinkedIn](https://www.linkedin.com/in/divyang-parikh-2ba4411b7/)
