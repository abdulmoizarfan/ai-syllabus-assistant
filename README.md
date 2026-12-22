# AI Syllabus Assistant & Calendar Automator

**Try the web app:** https://abdulmoizarfan.github.io/ai-syllabus-assistant/ — drag and drop your syllabus, use your own Claude, ChatGPT or Gemini key (or no key), and get every deadline as Google Calendar events or one `.ics` file. Everything runs in your browser.

An AI-powered Python assistant that reads messy `.pdf` / `.docx` course syllabi, retrieves schedule and grading sections via RAG, extracts every exam, quiz, project, and assignment deadline using an LLM (with an NLP regex fallback), and exports them to `.ics` or syncs directly with the Google Calendar API.

## Features
- **Multi-Format Syllabus Parsing**: Reads `.pdf`, `.docx`, and `.txt` syllabi and splits documents into overlapping semantic chunks.
- **Local RAG Retriever**: Ranks and extracts the highest-signal schedule, exam, and deadline chunks before prompting the LLM to minimize noise and token cost.
- **LLM + NLP Extraction**: Uses the Google Gemini API (`google-genai`) with structured JSON output to pull course names, event titles, categories, dates, and weights—plus a built-in `dateutil` NLP fallback for offline use.
- **`.ics` & Google Calendar Sync**: Generates RFC 5545 `.ics` files (with 24-hour reminders) and optionally syncs straight into Google Calendar via OAuth2 with duplicate prevention.

## Project Structure
```
ai-syllabus-assistant/
├── sync_syllabuses.py     # Main CLI entry point
├── src/
│   ├── pdf_loader.py      # PDF/DOCX text extractor & chunker
│   ├── rag_retriever.py   # TF-IDF cosine-similarity chunk retriever
│   ├── extractor.py       # Gemini LLM + NLP date extractor
│   ├── ics_exporter.py    # RFC 5545 .ics calendar generator
│   └── gcal_sync.py       # Google Calendar API OAuth2 sync
├── requirements.txt
└── .env.example
```

## Quick Start
```bash
pip install -r requirements.txt
cp .env.example .env

# Parse a folder of syllabus PDFs and output all_classes.ics
python sync_syllabuses.py --input ./syllabi --output all_classes.ics

# Also sync directly to Google Calendar
python sync_syllabuses.py --input ./syllabi --output all_classes.ics --sync-gcal
```

## Notes
- Without a `GEMINI_API_KEY`, the assistant falls back to built-in date parsing, so it still works offline.
- Google Calendar sync needs your own OAuth `credentials.json`; it's never committed.

## Tests
Run `pytest` (they also run on GitHub Actions on every push).

## License
MIT © Abdulmoiz Arfan

## Web app (`docs/`)
A free, single-page version anyone can use, hosted on GitHub Pages:
- Drag and drop PDF, Word or text syllabi (read in the browser with pdf.js and mammoth).
- Pick Claude, ChatGPT or Gemini and paste your own API key. It's sent only from your browser to that AI company.
- A built-in "no key" date finder for simple syllabi.
- One-click "Add to Google Calendar" links per deadline, or download all of them as an `.ics` file with 1-day reminders.
- The exact prompt sent to the AI is shown on the page.
