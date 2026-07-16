# Resume Parser

A Python tool that reads resumes from PDF or DOCX files, extracts structured candidate information with Groq, compares each candidate against a job description, and ranks candidates by match score.

## What it does

- Extracts text from `.pdf` and `.docx` resumes.
- Parses candidate details such as contact information, skills, experience, education, projects, and certifications.
- Extracts role requirements from the job description in `main.py`.
- Generates a 0–100 match score and concise matching details for each candidate.
- Prints the top two candidates after each resume is processed.

## Requirements

- Python 3.10 or later
- A Groq API key

Install the required packages:

```bash
pip install groq python-dotenv pydantic pypdf python-docx
```

## Setup

1. Create a `.env` file in the project root (`AI-Engineer/.env`).
2. Add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key_here
```

3. Put the resumes you want to evaluate in the `resumes/` directory. Supported formats are PDF and DOCX.
4. Update the `job_description` variable in `main.py` for the position you want to match against.

## Run

From this directory, run:

```bash
python main.py
```

The script processes every supported file in `resumes/`, prints each candidate's score and match details, and displays the current top two candidates.

## Project structure

```text
Resume_Parser/
├── main.py          # Parsing and candidate-matching workflow
├── resumes/         # Input PDF and DOCX resume files
└── README.md
```

## Notes

- The script uses Groq's `llama-3.3-70b-versatile` model.
- Resume parsing and candidate scoring each make an API request. The built-in pauses between requests help avoid rate limits.
- Do not commit `.env` or expose your API key.
