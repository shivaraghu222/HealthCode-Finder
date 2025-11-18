
# Clinical Codes Finder (LangChain + Clinical Tables API)

A tiny service that takes a plain-English clinical phrase (e.g., "blood sugar test", "tuberculosis", "metformin 500 mg")
and returns the most relevant codes across ICD‑10‑CM, LOINC, RxTerms, HCPCS, UCUM, and HPO. It also generates a short
plain‑English explanation of what was found and why.

## Quickstart

⚙️ Backend Setup (FastAPI)
1. Go to backend directory
cd backend

2. Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate    # macOS & Linux

3. Install dependencies
pip install -r requirements.txt

4. Start the FastAPI server
uvicorn app.main:app --reload


The API runs at:

 http://127.0.0.1:8000

http://127.0.0.1:8000/docs
 (Swagger)

🌐 Frontend Setup
1. Go to the web directory
cd web

2. Start a simple static web server
python3 -m http.server 3000


Open in browser:

👉 http://localhost:3000
```

## API

`POST /search`

Request:
```json
{ "query": "blood sugar test" }
```

Response:
```json
{
  "results": [
    { "system": "LOINC", "code": "2345-7", "display": "Glucose [Mass/volume] in Blood", "extras": {"unit":"mg/dL"} }
  ],
  "summary": "Short natural‑language summary"
}
```

## Notes

- Each coding system is queried via NLM Clinical Tables; responses are normalized into a unified schema.
- A hybrid ranker orders the most relevant results; if `OPENAI_API_KEY` is set, an LLM generates a friendly summary.
- This project intentionally avoids storing secrets in code. Use `.env` for local dev.

## Run tests

```bash
pytest -q
```
