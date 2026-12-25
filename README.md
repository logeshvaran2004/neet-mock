# NEET Mock Test
Needs Node 22.13+. `npm install && npm run dev`, then open http://localhost:3000.
AI questions: set `ANTHROPIC_API_KEY` (optional `AI_MODEL`) before starting.
The database (neet.db) starts empty. Add PDFs/JSON on the Bank page.
PDF format: numbered questions with options (1)-(4) and selectable text (no OCR; check two-column papers).
JSON: [{"subject","topic","chapter","difficulty","year","type","source","text","options":[4],"answer":0-3,"explanation"}]
seed.json: questions from the RankUp chapterwise PDF (third-party, not checked against NTA keys). Loaded at startup.
Phone/tablet/iPad: keep the app running on the laptop and open the Wi-Fi address it prints.
No login: anyone on your network can use it, so run it only on a trusted Wi-Fi.
