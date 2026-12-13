# DocGen: Word templates + LLM + RAG

Generate Word documents with an LLM that is grounded in your own source
material. A FastAPI backend handles retrieval (ChromaDB locally, Upstash
Vector on Vercel), generation (Gemini, OpenAI or any OpenAI-compatible API)
and `.docx` template filling; a Word add-in puts it all in a task pane.

```
Word add-in (task pane)  ──►  FastAPI backend
                               ├─ RAG service      chunk → embed → ChromaDB / Upstash
                               ├─ LLM service      chat + embeddings, model fallback
                               └─ Template engine  {{PLACEHOLDER}} → .docx
```

## Quick start

Requires Python 3.10+ and an API key from Google Gemini or OpenAI.

```bash
python3 -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
pip install -r backend/requirements.txt

cp .env.example .env                # then add your key (see "Choosing a model provider")
python run.py                       # or, on a Mac, double-click start_server.command
```

`RELOAD=1 python run.py` restarts the server automatically when the code or
`.env` changes.

- API docs (Swagger): http://localhost:8000/docs
- Task pane in a browser: http://localhost:8000/addin/taskpane.html

Seven example templates are in `templates/`. Regenerate them with
`python create_templates.py` and `python create_sample_template.py`.

## How it works

1. **Knowledge base.** Text, `.txt`, `.md`, `.docx` or `.pdf` files are split
   into overlapping passages, embedded with the configured embedding model
   and stored in a local ChromaDB collection (`./chroma_data`), or in Upstash
   Vector when it is configured.
2. **Generation.** A prompt is embedded, the closest passages are retrieved
   and passed to the chat model as context.
3. **Templates.** Any `.docx` containing `{{PLACEHOLDER}}` tokens is a
   template. The model returns one value per placeholder as JSON, and the
   engine writes the values into the document, keeping the formatting of the
   text around (and of) each token. Tokens in tables, text boxes, headers and
   footers are handled, as are tokens Word has split across runs.

## Choosing a model provider

The backend talks to the model through the OpenAI SDK, so any provider with an
OpenAI-compatible API works. The setting names keep the `OPENAI_` prefix
whichever provider you use.

**Google Gemini** (via Gemini's
[OpenAI-compatible endpoint](https://ai.google.dev/gemini-api/docs/openai)).
Get a key from [Google AI Studio](https://aistudio.google.com/apikey), then
in `.env`:

```bash
OPENAI_API_KEY=your-gemini-key
OPENAI_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai/
OPENAI_MODEL=gemini-3.8-flash
OPENAI_FALLBACK_MODELS=gemini-3.1-flash-lite,gemini-flash-latest
OPENAI_EMBEDDING_MODEL=gemini-embedding-001
MAX_OUTPUT_TOKENS=8000
```

**OpenAI.** Leave `OPENAI_BASE_URL` unset and use an OpenAI key and models
(`OPENAI_MODEL=gpt-5.6-terra`, `OPENAI_EMBEDDING_MODEL=text-embedding-3-small`).

`GET /models` lists the model names your key can use, and
`GET /status?check_llm=true` makes one test call. The embedding model decides
the vectors stored in the knowledge base, so if you switch provider or
embedding model, reset the knowledge base and ingest your documents again.

### Model fallback

`OPENAI_FALLBACK_MODELS` is a comma-separated list of chat models to try, in
order, after `OPENAI_MODEL`. The next model is tried when the current one:

- is unknown or not available to your key (404),
- is rate-limited or out of quota (429),
- is overloaded or failing on the provider's side (5xx),
- times out (`OPENAI_TIMEOUT`, default 60 s) or cannot be reached.

Any other error (a bad request, an invalid key) is reported straight away.
If every model fails, the API returns "All configured models failed" with
each model and the reason it failed. Fallback applies to chat models only;
the embedding model has no fallback.

## API

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Liveness; reports a missing API key. No model call. |
| GET | `/status` | Counts and config. `?check_llm=true` tests the API key. |
| GET | `/models` | Model names available to your API key |
| POST | `/ingest-document` | Add raw text to the knowledge base |
| POST | `/ingest-document-file` | Add a `.txt` / `.md` / `.docx` / `.pdf` file (multipart) |
| GET | `/documents` | List ingested documents |
| DELETE | `/documents/{id}` | Remove a document |
| POST | `/generate-content` | Free-form content with RAG context |
| POST | `/fill-placeholders` | One generated value per placeholder name |
| GET | `/templates` | Server templates and their placeholders |
| POST | `/templates` | Upload a `.docx` template (multipart) |
| POST | `/find-placeholders?template_path=…` | Placeholders in one template |
| POST | `/populate-template` | Fill a template with values you supply |
| POST | `/end-to-end-generation` | Prompt + template → finished document |
| GET | `/download/{filename}` | Download a generated document |

Examples:

```bash
# 1. Add source material
curl -X POST localhost:8000/ingest-document -H 'Content-Type: application/json' \
  -d '{"content": "Q1 revenue grew 18% to ₹4.2M…", "document_name": "Q1 finance"}'

curl -X POST localhost:8000/ingest-document-file -F file=@report.pdf

# 2. Prompt + template -> document
curl -X POST localhost:8000/end-to-end-generation -H 'Content-Type: application/json' \
  -d '{"prompt": "Write the Q1 business report",
       "template_path": "report_template.docx",
       "known_values": {"AUTHOR": "Satyam", "DATE": "14 Nov 2026"}}'

# 3. Download the result (name comes from the previous response)
curl -OJ localhost:8000/download/report_template_20261114_120000.docx
```

Templates are addressed by file name inside `TEMPLATES_DIR`; generated files
are written to `OUTPUT_DIR`. Paths outside those folders are not accepted.

## Word add-in

The backend serves the task pane itself at `/addin/`, so there is no second
server to run. Word only loads add-ins over HTTPS, so create a trusted local
certificate once (needs Node.js):

```bash
npx office-addin-dev-certs install
python run.py          # now starts on https://localhost:8000
```

Then sideload `frontend/word-plugin/manifest.xml`:

- **Word on the web:** Home → Add-ins → More Add-ins → My Add-ins → Upload My
  Add-in → choose `manifest.xml`.
- **Windows:** put `manifest.xml` in a shared folder, add that folder under
  File → Options → Trust Center → Trust Center Settings → Trusted Add-in
  Catalogs, restart Word, then Home → Add-ins → Shared Folder.
- **Mac:** copy `manifest.xml` to
  `~/Library/Containers/com.microsoft.Word/Data/Documents/wef/` and restart
  Word.

An **AI Generator** button appears on the Home tab. The pane has four tabs:

- **Knowledge**: paste text, upload a file, or add the open document.
- **Generate**: write content from a prompt and insert it at the cursor.
- **Template**: find `{{PLACEHOLDER}}` tokens in the open document, fill them
  by hand or with AI, and apply; or generate a whole document from a server
  template and open it in Word.
- **⚙**: backend URL and API key.

To host it elsewhere, replace `https://localhost:8000` in `manifest.xml` with
your server's HTTPS URL.

## Deploy to Vercel

The app runs on Vercel as a single Python function. Vercel's disk is wiped
between requests, so the knowledge base lives in **Upstash Vector** there
(free tier available), and generated documents are returned directly in the
API response.

1. **Import the repository** in Vercel (Add New → Project → pick this repo)
   and deploy the `main` branch. (The Vercel support was developed on the
   `vercel-deploy` branch and is merged into `main`.) `pyproject.toml` and
   `vercel.json` already configure it; no build settings need changing. Each
   request may run for up to 300 seconds (`maxDuration` in `vercel.json`).
2. **Add Upstash Vector**: in the Vercel project open *Storage* (or the
   Marketplace), add **Upstash → Vector**, and create an index with
   **dimension 1536** and metric **COSINE**. Connecting it to the project
   adds `UPSTASH_VECTOR_REST_URL` and `UPSTASH_VECTOR_REST_TOKEN`. If you
   create the index on upstash.com instead, add those two variables yourself.
3. **Add environment variables** (Settings → Environment Variables), the same
   values as your `.env`:

   | Variable | Example |
   |---|---|
   | `OPENAI_API_KEY` | your Gemini or OpenAI key |
   | `OPENAI_BASE_URL` | `https://generativelanguage.googleapis.com/v1beta/openai/` (Gemini) |
   | `OPENAI_MODEL` | `gemini-3.8-flash` |
   | `OPENAI_FALLBACK_MODELS` | `gemini-3.1-flash-lite,gemini-flash-latest` |
   | `OPENAI_EMBEDDING_MODEL` | `gemini-embedding-001` |
   | `MAX_OUTPUT_TOKENS` | `8000` |
   | `API_KEY` | any long random string (strongly recommended, see below) |

4. **Redeploy** so the variables take effect, then open
   `https://<your-app>.vercel.app/status?check_llm=true`.

**Protect it.** A public deployment spends your API quota for anyone who finds
the URL. Set `API_KEY`, then enter the same value in the add-in's ⚙ tab (or
send it as the `X-API-Key` header).

**Word add-in from Vercel.** Vercel serves HTTPS, so no certificates are
needed: download `https://<your-app>.vercel.app/addin/manifest.xml` (it is
generated with your deployment's address) and sideload it as described above.

**On Vercel:**
- Templates uploaded through the API or the add-in are temporary. To keep a
  template, add it to the `templates/` folder in the repository.
- The embedding size is matched to the Upstash index automatically. If you
  change the embedding model later, create a new index (or reset it) and
  re-ingest your documents.

## Configuration

All settings live in `.env` (see `.env.example`).

| Variable | Default | Notes |
|---|---|---|
| `OPENAI_API_KEY` | none | Gemini or OpenAI key. Required for generation and ingestion |
| `OPENAI_BASE_URL` | none | Set to Gemini's endpoint, or another OpenAI-compatible API. Unset means OpenAI |
| `OPENAI_MODEL` | `gpt-5.6-terra` | Main chat model |
| `OPENAI_FALLBACK_MODELS` | none | Comma-separated chat models tried in order when the main one fails (see "Model fallback") |
| `OPENAI_TIMEOUT` | `60` | Seconds to wait for one API response before moving to the next model |
| `OPENAI_EMBEDDING_MODEL` | `text-embedding-3-small` | Changing it later requires re-ingesting |
| `OPENAI_TEMPERATURE` | model default | |
| `MAX_OUTPUT_TOKENS` | `2000` | Raise it (e.g. `8000`) for long documents |
| `API_KEY` | none | If set, clients must send `X-API-Key` |
| `CORS_ORIGINS` | `*` | Restrict in production |
| `MAX_UPLOAD_MB` | `20` | Largest file accepted for ingestion or templates |
| `CHUNK_SIZE` / `CHUNK_OVERLAP` | `1200` / `200` | Characters per passage |
| `TEMPLATES_DIR` / `OUTPUT_DIR` | `./templates` / `./output` | |
| `CHROMA_DB_PATH` | `./chroma_data` | Delete the folder to reset the knowledge base |
| `UPSTASH_VECTOR_REST_URL` / `_TOKEN` | none | If set, the knowledge base is stored in Upstash Vector instead of ChromaDB (required on Vercel) |

## Tests

```bash
pip install -r requirements-dev.txt
python -m pytest
```

The tests replace the model API and Upstash with fakes, so they need no key
and no network.

## Docker

```bash
docker compose up --build
```

Data (vector store and generated files) is kept in the `docgen-data` volume.

## Project layout

```
backend/
  main.py                  FastAPI app and routes
  config.py                Settings from .env
  models/schemas.py        Request/response models
  services/
    llm_service.py         Chat (with model fallback) + embeddings
    rag_service.py         Chunking, ChromaDB / Upstash storage, retrieval
    document_loader.py     Text extraction (.txt/.md/.docx/.pdf)
    template_engine.py     Placeholder search and replacement
frontend/word-plugin/      Task pane (HTML/CSS/JS), manifest, icons
templates/                 Example .docx templates
tests/                     pytest suite
run.py                     Starts the server (HTTPS if certificates exist; RELOAD=1 to auto-restart)
start_server.command       Mac double-click launcher
vercel.json, pyproject.toml  Vercel deployment config
```

## Troubleshooting

- **"OPENAI_API_KEY is not set"**: add the key to `.env` and restart.
- **"The model '…' is not available for this API key"**: set `OPENAI_MODEL`
  (or `OPENAI_EMBEDDING_MODEL`) to a name from `GET /models`. With Gemini,
  check that `OPENAI_BASE_URL` is set; without it, requests go to OpenAI.
- **"All configured models failed"**: every model in `OPENAI_MODEL` and
  `OPENAI_FALLBACK_MODELS` was busy, rate-limited or out of quota. Wait and
  retry, or add another fallback model.
- **Add-in pane is blank in Word**: the server is not on HTTPS, or the
  certificate is not trusted. Re-run `npx office-addin-dev-certs install`.
- **Scanned PDF gives "No text could be extracted"**: it has no text layer;
  run OCR first.
- **Changed the embedding model**: delete `chroma_data/` and ingest again.
