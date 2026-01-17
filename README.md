# AI Samasya Backend

## Overview
This is the backend for the NeuroPlay Learning Pattern Analysis API. It is built with FastAPI and Pydantic v2, designed for privacy-safe learning analytics and report generation.

## Features
- FastAPI REST API for learning pattern analysis
- Supabase authentication for adults (parents/teachers)
- Privacy-first: No child identity or raw gameplay data stored
- Alias-based learner management
- Session and pattern snapshot storage
- Trend summaries and report generation
- LLM-powered explanations (Gemini)

## Project Structure
```
requirements.txt
backend/
  ├── __init__.py
  ├── config.py
  ├── dependencies.py
  ├── main.py
  ├── db/
  ├── routes/
  ├── schemas/
  ├── services/
  ├── tests/
  ├── utils/
```

## Setup Instructions
1. **Install Python 3.11** (recommended)
2. **Create a virtual environment:**
   ```
   py -3.11 -m venv venv
   venv\Scripts\activate
   ```
3. **Install dependencies:**
   ```
   pip install -r requirements.txt
   ```
4. **Configure environment variables:**
   - Copy `backend/env.example` to `.env` and fill in required values.
5. **Run the server:**
   ```
   uvicorn backend.main:app --reload
   ```

## API Endpoints
- `/learners` - Manage learners (alias-based)
- `/sessions` - Record and query sessions
- `/reports` - Generate insight reports
- `/trends` - View learning trends
- `/auth` - Authentication endpoints
- `/health` - Health check

## Testing
Run tests with:
```
pytest backend/tests
```

## Privacy Principles
- No child identity stored
- No raw gameplay data persisted
- Adults own access and history
- Only derived, non-diagnostic summaries stored

## License
MIT
