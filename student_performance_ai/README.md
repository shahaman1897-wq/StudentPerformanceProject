# StudentIQ — Student Performance AI Dashboard

A modern student analytics dashboard built with FastAPI, Pandas, Chart.js, and an optional Groq-powered AI assistant.

## Features
- Interactive filters for gender, race/ethnicity, lunch type, and test preparation.
- KPI cards and charts for subject averages and performance distribution.
- Searchable student records and CSV export.
- AI chat grounded in aggregate statistics from the currently filtered dataset.
- Works without an AI key using a simple data-analysis fallback.

## Project structure
```text
student_performance_ai/
├── app/
│   ├── main.py
│   └── static/
│       ├── index.html
│       ├── css/style.css
│       └── js/script.js
├── data/
│   └── data.csv
├── .env.example
├── requirements.txt
└── README.md
```

## Run on Windows (PowerShell)
```powershell
cd student_performance_ai
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```
Open http://127.0.0.1:8000

## Enable the GenAI assistant
1. Copy `.env.example` to `.env`.
2. Add your Groq API key to `GROQ_API_KEY`.
3. Optionally change `GROQ_MODEL`.
4. Restart the FastAPI server.

Never upload `.env` or commit your API key to GitHub.

## Dataset
Put your CSV at `data/data.csv`. The app expects these columns:
`gender`, `race_ethnicity`, `parental_level_of_education`, `lunch`,
`test_preparation_course`, `math_score`, `reading_score`, `writing_score`.

## API endpoints
- `GET /api/options` — filter dropdown values
- `GET /api/dashboard` — filtered aggregate metrics and chart data
- `GET /api/students` — filtered student records
- `POST /api/chat` — AI/data-analysis question endpoint

## Notes
The dataset does not contain student names or unique IDs. The table therefore uses row numbers for display, not real student identities. Performance bands are dashboard labels created from the mean of the three subject scores; they are not official academic classifications.
