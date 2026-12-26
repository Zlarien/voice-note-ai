# Voice Note AI

A browser notebook with voice dictation: speak in French, and your words become blocks in pages you can tag and sort.

![Voice Note AI: page tree on the left, a note with tags, status, date and three text blocks, List, Table and Kanban views](docs/screenshot.png)

[Version française](README.fr.md)

🇫🇷 Un carnet de notes dans le navigateur, à dicter en français, avec pages, étiquettes et vues tableau et kanban.

## Try it

```bash
git clone https://github.com/Zlarien/voice-note-ai.git
cd voice-note-ai
python -m http.server 8000 --directory frontend     # python3 on Linux
# Serving HTTP on :: port 8000 (http://[::]:8000/) ...
```

Open `http://localhost:8000`. No key and no backend needed. Dictation needs a browser with the Web Speech API (Chrome or Edge).

## How it works

```mermaid
flowchart LR
  A[Microphone] --> B[Web Speech API]
  B --> C[3 s of silence]
  C --> D[Keyword rules]
  D --> E[Proposal to accept or reject]
  D --> F[New block]
  E --> G[localStorage]
  F --> G
  H[FastAPI backend, separate] --> I[OpenAI]
```

Read first:

- [frontend/simple-script.js](frontend/simple-script.js): the script the page loads
- [frontend/index.html](frontend/index.html): layout and styles
- [backend/main.py](backend/main.py): an API with 9 routes (notes, transcription, text to speech, five prompted "agents")

**The page does not call the backend.** Its "AI proposals" are built in JavaScript from keyword rules and fixed text, with no model.

## Backend (optional, needs an OpenAI key)

```bash
uv venv --python 3.12                 # Python 3.12: the pinned pydantic has no wheel for 3.13+
uv pip install -r backend/requirements.txt
source .venv/bin/activate             # PowerShell: .venv\Scripts\activate
export OPENAI_API_KEY=your_key        # PowerShell: $env:OPENAI_API_KEY="your_key"
cd backend && python -m uvicorn main:app --port 8000
# GET /health -> {"status":"healthy","service":"Voice Note AI API"}
```

Notes are kept in memory on the server. Without a key it stops with `OPENAI_API_KEY is not set`.

## Tests

There are no automated tests. The page was opened on a fresh copy; the backend was started with a placeholder key and `/health` answered. No OpenAI call was made, and dictation was not tested.

## Limits

- The backend calls OpenAI models with announced shutdown dates: `tts-1` on 2027-01-06, `gpt-4o-mini` on 2027-01-14, `whisper-1` on 2027-02-26 ([deprecations](https://developers.openai.com/api/docs/deprecations)).
- The interface and the speech recognition are in French only.
- Notes stay in one browser (`localStorage`), with no export or sync.
- The browser's speech service may send audio to its vendor.
- `frontend/script.js` and the `.backup` files are older versions that the page does not load.

## Context

Personal prototype, written in March 2026 to try a voice-first, block-based note editor.
