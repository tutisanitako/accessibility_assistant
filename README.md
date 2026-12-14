# Tbilisi Assistant (თბილისის ასისტენტი)

A Georgian-language voice assistant prototype for **Tbilisi public transport** and **cultural events**, built as a Progressive Web App (PWA).

> Bachelor's thesis, Informatics, School of Informatics and Engineering, Georgian American University (GAU), 2026.
> **Thesis title:** *Development of a Georgian-language Voice Assistant for Tbilisi Public Transport and Cultural Events*

Georgian is a low-resource language and mainstream assistants (Google Assistant, Alexa) do not support local services well. This project lets users ask, by voice or text, about concerts, theatre and opera, bus routes, nearby stops and how to get somewhere, and answers in natural spoken Georgian.

---

## Features

- **Voice input and output** in Georgian (speech-to-text and text-to-speech)
- **Event search** (concerts, theatre, opera) by day, date, venue or category, with event details and session schedules from TKT.ge
- **Public transport**: nearest stops and upcoming buses, buses at a named place, journey planning to any destination
- **Arrival planning**: "When should I leave to be at X by 22:00?"
- **Saved home address** and one-phrase "take me home" routing
- **Conversation context**: follow-ups like "where is it held?" resolve against the previous answer
- **Repeat** the last answer on request
- **Conversation history** stored locally in the browser
- **Accessibility-minded UI**: large mic button, high contrast, ARIA labels, quick-action buttons, text input fallback

## Architecture

```
┌─────────────────────┐     HTTPS      ┌──────────────────────────────┐
│  PWA Frontend       │ ─────────────► │  FastAPI Backend             │
│  (vanilla JS, ES    │                │                              │
│  modules, SW)       │ ◄───────────── │  /transcribe  → Google STT   │
└─────────────────────┘   JSON / MP3   │  /query       → intent + data│
                                       │  /synthesize  → Edge TTS     │
                                       └──────┬───────────┬───────────┘
                                              │           │
                              SQLite cache ◄──┘           └──► Google Maps APIs
                              (events, TTC CSV)                  TKT.ge (Playwright + API)
```

**Request pipeline:** audio → Google Cloud STT (Chirp 3) → hybrid intent parser → data lookup → response builder (Georgian grammar + TTS normalisation) → Edge TTS → MP3 played in the browser.

**Hybrid intent recognition** (`backend/nlp/intent_parser.py`):
1. Ultra-fast keyword pre-checks (nearest stop, home route, save home)
2. Gemini 2.5 Flash for complex natural language and Georgian inflection
3. Rule-based fallback if Gemini fails or is unavailable

Simple transport answers are generated entirely by rules (no LLM call), which keeps latency and cost low. Gemini is used mainly for event descriptions and ambiguous queries.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, vanilla JavaScript (ES modules), Service Worker, `manifest.json` |
| Backend | Python, FastAPI, Pydantic, SQLite |
| STT | Google Cloud Speech-to-Text V2 (Chirp 3), faster-whisper as an alternative engine |
| TTS | Microsoft Edge TTS (`ka-GE-EkaNeural`) |
| NLU / generation | Google Gemini 2.5 Flash + rule-based logic |
| Maps / transit | Google Maps Directions, Places and Geocoding APIs (Nominatim fallback) |
| Event data | TKT.ge (Playwright for listings, gateway API for session dates) |
| Bus schedules | TTC static CSV (routes 299–320) |

## Project Structure

```
accessibility_assistant/
├── backend/
│   ├── main.py              # FastAPI app and endpoints
│   ├── config.py            # Paths, env vars, cache settings
│   ├── database.py          # SQLite caching layer
│   ├── models.py            # Pydantic models
│   ├── maps.py              # Google Maps / Nominatim integration
│   ├── nlp/                 # intent_parser.py, response_builder.py
│   ├── services/            # query orchestration, concert and bus services
│   ├── scrapers/            # TKT.ge scraper, TTC data loader
│   ├── voice/               # stt.py, tts.py
│   └── ttc_final.csv        # TTC bus schedule data
├── frontend/
│   ├── index.html
│   ├── manifest.json, sw.js
│   └── js/                  # app, api, chat, context, gps, history, home, ...
├── requirements.txt
└── .gitignore
```

## Getting Started

### Prerequisites

- Python 3.10+
- A Google Cloud project with Speech-to-Text V2 enabled, plus a service account key
- A Gemini API key
- A Google Maps API key (Directions, Places, Geocoding)
- [ngrok](https://ngrok.com/) (or any HTTPS host). Browsers only allow microphone access over HTTPS.

### Installation

```bash
git clone https://github.com/tutisanitako/accessibility_assistant.git
cd accessibility_assistant

python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate

pip install -r requirements.txt
playwright install chromium
```

### Configuration

Create `backend/.env`:

```env
GOOGLE_APPLICATION_CREDENTIALS=path/to/service-account.json
GOOGLE_CLOUD_PROJECT=your-gcp-project-id
GEMINI_API_KEY=your-gemini-key
GOOGLE_MAPS_API_KEY=your-maps-key
```

Never commit `.env` or credential files.

### Run

```bash
cd backend
python main.py          # serves on http://127.0.0.1:8001
```

In a second terminal, expose it over HTTPS:

```bash
ngrok http 8001
```

Then set `API_BASE` in `frontend/js/api.js` to your ngrok URL and open `https://<your-ngrok-url>/app` in a browser.

On first start the backend loads the TTC CSV into SQLite and starts a background TKT.ge scrape. Event results appear once the first scrape finishes (about 2–3 minutes).

## Example Queries

| Intent | Example (Georgian) |
|---|---|
| Event search | „ხვალ რა სპექტაკლებია" |
| Event details | „მაკბეტი როდის ტარდება" |
| Nearest stop | „ახლო გაჩერება მითხარი" |
| Bus lookup | „305 ავტობუსი" |
| Journey | „წამიყვანე ნუცუბიძის პლატოზე" |
| Home route | „სახლში წამიყვანე" |
| Arrival planning | „როდის გავიდე სახლიდან რომ 22:00-ზე ვიყო ოპერაში" |
| Save home | „ახლა სადაც ვარ შეინახე სახლის მისამართად" |

## Evaluation

- **Usability (SUS):** 89.17 average across 6 participants in three age groups (18–30, 30–45, 45–65), in the "Excellent" range
- **Latency:** rule-based path ≈ 3.5–6.5 s; Gemini-based event-detail path ≈ 8.5–17.5 s (Wi-Fi). Over 3G, complex queries can reach about 21 s
- **STT:** Chirp 3 replaced faster-whisper (5–15 s on CPU) and the standard Google model, which handled conversational Georgian poorly
- **Cost:** Gemini API was the only billed service (about $1.43 over three months of development)

## Known Limitations

- Requires a stable internet connection (STT, TTS and Gemini are cloud services)
- The PWA depends on HTTPS for microphone access; `iOS Safari` is less stable for audio capture
- Bus schedules for routes 299/300/301 use a fallback every-10-minutes pattern (no real schedule data available)
- Small usability study (n = 6), so results are indicative rather than statistically generalisable
- TKT.ge scraping relies on page structure and may break if the site changes

## Future Work

- Native Android/iOS app
- More natural Georgian neural TTS
- Integration with official APIs (Tbilisi City Hall, theatres) and further public services

## Author

**Tamar Tutisani**, Georgian American University
Supervisor: **Nino Topuria**, Candidate of Technical Sciences, Invited Lecturer

## License

This project was developed for academic purposes. Add a license of your choice (e.g. MIT) if you want others to reuse the code.
