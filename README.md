# PageChat

Chat with any webpage. Open a page, click the extension, ask questions — answers come from the page itself, with automatic web search fallback when the page doesn't have the answer.

Lightweight by design: no torch, no FAISS, no model downloads. Long pages are handled by built-in lite retrieval (keyword-scored chunks), so the backend starts in ~2 seconds and runs on free hosting tiers.

## Project structure

```
pagechat/
├── backend/
│   ├── main.py            # FastAPI app — /models, /chat, /reset
│   ├── requirements.txt
│   └── .env.example       # copy to .env and add your key
├── extension/
│   ├── manifest.json
│   ├── popup.html / popup.css / popup.js
│   └── icons/
├── render.yaml            # one-click Render deploy (free plan)
└── .gitignore
```

## Run locally

1. Backend:
   ```bash
   cd backend
   pip install -r requirements.txt
   copy .env.example .env        # (Windows)  — then edit .env, paste your MESH_API key
   uvicorn main:app --reload
   ```
   Check http://127.0.0.1:8000/models — you should see JSON with 3 models.

2. Extension:
   - Open chrome://extensions
   - Enable Developer mode → Load unpacked → select the `extension/` folder
   - Open any normal webpage, click the PageChat icon, ask a question.
   - The dot in the header shows backend status (green = connected).

## Deploy (free)

1. Push this folder to a GitHub repo (`.env` is gitignored — never commit it).
2. On https://render.com → New → Web Service → connect the repo.
   Render reads `render.yaml` automatically (free plan, backend folder).
3. In the service's Environment tab, add `MESH_API` = your key. Deploy.
4. Open `https://YOUR-APP.onrender.com/models` to confirm it's live.
5. Point the extension at it:
   - `extension/popup.js` line 4: set `API` to your Render URL.
   - Reload the extension at chrome://extensions.

Free tier note: the service sleeps after ~15 min idle; the first question after that takes ~30–50 s to wake. Everything after is fast.

## Cost controls (backend/main.py, CONFIG block)

- `MAX_OUTPUT_TOKENS` — caps answer length (biggest cost lever)
- `DAILY_GLOBAL_LIMIT` / `PER_IP_DAILY_LIMIT` — daily request ceilings
- `ALLOWED_MODELS` — only cheap models exposed by default
- `ENABLE_WEB_SEARCH` — set False to disable the second LLM call

## Rename / retheme

- Name: `extension/manifest.json` ("name"), `popup.html` (header), `README.md`
- Colors: `extension/popup.css` `:root` block — change `--mark` (accent) and `--ink` (background)
