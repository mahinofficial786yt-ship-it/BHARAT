# Bharat Web

A responsive web application for finding **existing, source-backed public-benefit records** using Param 2 embeddings. Its interface includes animated ambient backgrounds, floating hero artwork, tactile button hover/ripple feedback, and reduced-motion support. The archive unpacks directly to the app files so VS Code opens the right folder. The embedding endpoint does not generate answers. Search results are ranked from the records you import; missing facts remain missing.

## Start in VS Code

Extract the ZIP, then use **File > Open Folder** and choose the extracted folder containing `main.py`. For a quick visual preview, open `Bharat-Preview.html` directly in a browser. To run the server, double-click `Start-Bharat.bat` or run it from the VS Code terminal:

```powershell
.\Start-Bharat.bat
```

The launcher creates a Python 3.11 environment, installs dependencies if needed, creates `.env`, starts the backend on port 8765, and opens the site. You can also start it manually after configuring the key with `python -m uvicorn main:app --host 127.0.0.1 --port 8765`.

Edit `.env` on the server only:

- `PARAM_API_KEY`: your authorized BharatGen credential.
- `BHARAT_ADMIN_KEY`: a separate long random secret for catalogue imports.
- `PARAM_API_URL`: defaults to the supplied endpoint.

The launcher opens `http://127.0.0.1:8765`. Keep its backend console window open while using the site. Health is at `/api/health`; API docs are at `/api/docs`.

**Never put either secret in browser code or commit `.env`.** The website sends searches to its own backend; only the backend sends the bearer token to BharatGen.

## Import records

Use the site footer's **Catalogue admin** control and submit a JSON file and `BHARAT_ADMIN_KEY`. The key is used only for that request and is not kept in browser storage. The backend validates each record, creates a Param 2 document embedding, and stores it in local SQLite. Reimporting the same ID updates the row. A record is searchable only when its `verification_status` is `verified`.

Record fields:

```json
{
  "records": [
    {
      "id": "stable-source-id",
      "title": "Verified title from source",
      "department": "Verified responsible department",
      "category": "education",
      "scope": "state",
      "state": "Maharashtra",
      "description": "A concise description copied or carefully transcribed from the linked source.",
      "benefits": [],
      "eligibility": [],
      "required_documents": [],
      "application_steps": [],
      "official_url": "https://official.example/apply",
      "source_url": "https://official.example/scheme-details",
      "source_org": "Source organization",
      "source_language": "en",
      "verification_status": "verified",
      "last_verified_at": "2026-12-17"
    }
  ]
}
```

The example values above are schema placeholders, **not real scheme information**. Replace them with facts checked at the official source. `official_url` may be `null`. `benefits`, `eligibility`, `required_documents`, and `application_steps` may be empty when the source does not provide them. Do not infer missing facts. The admin import action is a trusted operator action; do not expose its key to public users.

## API and retrieval

- `GET /api/health`
- `GET /api/v1/categories`
- `GET /api/v1/states`
- `POST /api/v1/search`
- `GET /api/v1/schemes/{scheme_id}`
- `POST /api/v1/schemes/by-ids`
- `POST /api/v1/admin/schemes` (Bearer `BHARAT_ADMIN_KEY`)

Query and document vectors both use `param2-embedding`. The query uses BharatGen's documented retrieval instruction. The server verifies finite values and matching dimensions, then ranks by dot product, as BharatGen documents for normalized vectors. Search limit is bounded; arbitrary client uploads are not enabled except through the protected admin route.

## Important live-integration blocker

The supplied project materials did not include an actual API key or verified catalogue. The server returns a clear 503 when the key is absent; it never silently uses mock results. The provider's live response from the supplied hosted endpoint has **not** been observed here. The parser currently expects the OpenAI-style `data[0].embedding` shape described for Param 2's documented vLLM server; verify the hosted endpoint response with an authorized key before relying on or deploying this parser. Do not log or paste the key into chat.

The official model notes document a 2048-token maximum, normalized embeddings, query instruction `Retrieve text based on user query.`, and dot-product similarity. Endpoint-specific behavior can differ and still needs a live check.

## Privacy and deployment

Search text is forwarded to the configured embedding provider and is not intentionally persisted or written to application logs. Saved IDs and recent search terms are stored in the visitor's browser local storage. Production deployment still needs HTTPS, secret management, rate limiting, backups, and an operator-reviewed official catalogue. Local SQLite is for development; move to managed persistent storage before public deployment.

## Local checks already run

- `python -m py_compile main.py`
- `node --check static/app.js`
- Static page checks for the animated background styles and reduced-motion rules
- FastAPI smoke checks for homepage, health, empty categories/states, empty saved records, missing-key search response, and unknown scheme response.

These checks used no API key and no real scheme records. They do not verify the live provider or on-device/browser rendering.

