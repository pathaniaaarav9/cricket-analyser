## How to Run Locally

### Prerequisites
- Python 3.10 or higher (or Docker)

### Steps
1. Clone the repository and extract the project archive:
   git clone https://github.com/pathaniaaarav9/cricket-analyser
   cd cricket_analyst
   unzip cricket_analyst.zip
   cd cricket_analyst

2. Create and activate a virtual environment:
   python -m venv venv
   # On macOS/Linux:
   source venv/bin/activate
   # On Windows:
   venv\Scripts\activate

3. Install required Python packages:
   pip install -r requirements.txt

4. Set up environment variables:
   cp .env.example .env
   # Add your LLM API key inside .env if testing the AI agent chat features

5. Initialize sample match data and ingest it into the local database:
   python scripts/make_synthetic.py
   python scripts/ingest.py

6. Start the backend API and web dashboard (refer to the included README.md for exact flags):
   uvicorn api.main:app --reload
   # Then open http://localhost:8000 in your browser (or open web/index.html if served separately)
