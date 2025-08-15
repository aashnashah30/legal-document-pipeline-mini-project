# Legal Document Mini Pipeline

This project scrapes legal PDFs, extracts and translates text, stores metadata in SQLite, and exposes a search API.

## Setup

```bash
pip install requests beautifulsoup4 pdfplumber langdetect deep-translator
npm install express sqlite3
pip install -r requirements.txt
npm install
```
Usage
- Run run_pipeline.py to process PDFs and populate the database.
- Start the Express server with:
node server.js

Structure
- backend/ – Python modules for config, processing, database, and CLI
- api/ – Node.js API with Express and SQLite
- index.html – Basic frontend (if applicable)
- requirements.txt – Python dependencies
- package.json – Node.js dependencies

This version reflects my current understanding of the task and can be refined further.

