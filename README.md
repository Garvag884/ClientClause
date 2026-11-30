# ClientClause

**Describe a deal in plain English and get a structured contract draft. Paste or upload an existing agreement and get a clause-by-clause review.**

Built for freelancers, employees, tenants, and small businesses in India.

[**Live prototype**](https://clientclause.onrender.com/) · [Report an issue](https://github.com/Garvag884/ClientClause/issues)

> ⚠️ **ClientClause is a prototype and a drafting aid, not legal advice.** The templates have not been reviewed by a practising lawyer. Have a qualified lawyer review any important agreement before you sign it.

![ClientClause landing page](docs/images/clientclause-home.png)

## Contents

- [Features](#features)
- [Supported agreement types](#supported-agreement-types)
- [How it works](#how-it-works)
- [Privacy](#privacy)
- [Tech stack](#tech-stack)
- [Run locally](#run-locally)
- [Run with Docker](#run-with-docker)
- [Deploy on Render](#deploy-on-render)
- [Project layout](#project-layout)
- [Add an agreement template](#add-an-agreement-template)
- [Limitations](#limitations)
- [About the project](#about-the-project)

## Features

### Create a contract

- **Plain-English input.** Describe the deal and AI identifies the agreement type and extracts the names, dates, amounts, and terms you stated. You can also dictate it with voice input (English, Hindi, or auto-detect, with optional translation to English).
- **Guided intake.** Missing details open a short form. Confirm suggested values, fill in blanks, or clear a value to leave it undecided and marked in the draft.
- **Template-based drafting.** The contract is assembled from a structured clause library, not written from scratch by the model.
- **Balanced or party-favouring wording.** Compare the available clause options for each clause, then edit fields and rebuild the draft.
- **Draft checker.** Flags missing fields, unresolved placeholders, invalid dates or numbers, and selected one-sided wording.
- **Inline editing.** Change fields or clause wording without regenerating the whole document.
- **Improve wording.** Get a clearer, more consistent rewrite that preserves the stated terms and lists open questions. The rewrite is shown for review and never silently replaces your draft.
- **Version history.** Save versions in your browser, compare them clause by clause, restore an earlier one, or delete it.
- **Final checklist and export.** Confirm key items (parties, dates, payment terms, attachments, signatures) before downloading as **PDF** or **Word (DOCX)**.

### Review an existing agreement

- **Paste text or upload a file.** PDF (up to 30 pages), TXT, PNG, JPG/JPEG, WEBP, or TIFF, up to 12 MB. OCR handles scanned PDFs (up to 20 pages) and images, so check extracted text against the original.
- **Clause-level findings.** Each finding includes the quoted passage, a plain-language explanation of why it may matter, and a point to clarify.
- **Missing topics.** A summary of the agreement plus topics it may not cover.
- **Edit and re-run.** Correct the text and run the review again.
- **Convert to a structured draft.** Where a supported agreement type is recognised, create a structured draft from the source and see which quoted terms may not have carried over.
- **Optional rewrite.** Produce a clearer working draft that is designed to preserve the source terms. Review every change before using it.

### State and Union Territory checklist

Pick a state or Union Territory to get links to official legislation sources and a prompt to check stamp duty, registration, witnesses, notarisation, and execution method. This is a checklist only. ClientClause does not calculate fees or decide which requirements apply to your document.

## Supported agreement types

| | | |
|---|---|---|
| Consulting services | Employment | Event services |
| Freelance services | One-time goods sale | Influencer and content creation |
| IP assignment or licence | Loan | Maintenance and support |
| Mutual NDA | One-way NDA | Partnership |
| Rental | SaaS and software services | Subcontractor |
| Supply of goods | | |

That is 16 templates in total. Templates are starting points: confirm all commercial terms with the other party.

## How it works

```mermaid
flowchart LR
    U[User] -->|Deal details or agreement file| UI[Browser interface]
    UI -->|Draft, review, improve requests| API[FastAPI backend]
    API -->|Classify and extract details| AI[Configured AI provider]
    API -->|Review and wording suggestions| AI
    API -->|Load agreement fields and clauses| T[JSON contract templates]
    T --> D[Draft assembly and validation]
    AI --> API
    D --> API
    API -->|Draft, findings, PDF or DOCX| UI
    UI <-->|Recovery data and draft versions| LS[Browser local storage]
```

1. **Describe or upload.** The browser sends your description or file to the FastAPI backend.
2. **Classify and extract.** The backend asks the configured AI provider to identify the agreement type and pull out the stated facts.
3. **Assemble.** The backend loads the matching JSON template and builds the draft from its clauses, then runs deterministic validation.
4. **Review and export.** You edit, check, and export. AI is also used for contract review and optional wording improvement.

Deterministic checks cannot catch every legal or factual issue, and AI findings and rewrites are suggestions to verify against the source.

## Privacy

- No account is required, and the prototype has no server-side draft database.
- Text and files you submit for drafting, review, or improvement are processed by the backend and sent to the AI provider configured by the site operator. That provider's data-handling terms apply.
- Saved draft versions, recovery data, and review results stay in your browser's local storage. Review text and completed review results are kept for up to seven days.
- Avoid entering sensitive personal or business information in the public demo.

## Tech stack

| Area | Technology |
|---|---|
| Backend | Python 3.10+, FastAPI, Uvicorn |
| Frontend | HTML, CSS, and JavaScript (no build step) |
| AI providers | Groq, Google Gemini, NVIDIA NIM, OpenRouter |
| Documents | PDF and DOCX generation, PDF/text extraction, OCR |
| Templates | JSON files in `contract_types/` |
| Deployment | Docker, Render |

## Run locally

**Requirements:** Python 3.10 or newer and an API key for at least one supported AI provider.

```bash
git clone https://github.com/Garvag884/ClientClause.git
cd ClientClause
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
```

Create `backend/.env` with the credentials for the provider you want to use. For example:

```dotenv
LLM_PRIORITY=groq,nvidia,gemini,openrouter
GROQ_API_KEY=your_groq_key
GROQ_MODEL=your_groq_model_id
```

| Provider | Required environment variables |
|---|---|
| Groq | `GROQ_API_KEY`, `GROQ_MODEL` |
| Google Gemini | `GEMINI_API_KEY` |
| NVIDIA NIM | `NVIDIA_API_KEY`, `NVIDIA_MODEL` |
| OpenRouter | `OPENROUTER_API_KEY`, `OPENROUTER_MODEL` |

`LLM_PRIORITY` is a comma-separated provider order. Only providers with all their required variables are used, and the app falls back to the next provider if one is unavailable. Get current model IDs from each provider's dashboard.

> 🔒 Keep `backend/.env` private and never commit API keys.

Start the app:

```bash
cd backend
uvicorn main:app --reload
```

Open <http://127.0.0.1:8000>. Check that the server is healthy at <http://127.0.0.1:8000/api/health>, which should return `{"ok":true}`.

## Run with Docker

The root `Dockerfile` runs the frontend and API together and starts Uvicorn on the `PORT` environment variable.

```bash
docker build -t clientclause .
docker run --rm -p 8000:8000 -e PORT=8000 --env-file backend/.env clientclause
```

## Deploy on Render

The live prototype runs at [clientclause.onrender.com](https://clientclause.onrender.com/). To deploy your own instance:

1. Create a Render **Web Service** from this GitHub repository.
2. Choose **Docker** as the runtime and use the repository root as the build context.
3. Add your AI provider credentials, model IDs, and `LLM_PRIORITY` as environment variables in Render.
4. Deploy, then open `https://<your-service>.onrender.com/api/health` and look for `{"ok":true}`.

Keep API keys in Render's environment settings or secrets, never in the repository. Availability and response time depend on your Render plan and your AI provider's limits.

## Project layout

```text
backend/
  main.py              FastAPI routes, drafting, review, validation, and exports
  llm.py               AI provider setup and fallback handling
  pdfgen.py            PDF generation
  requirements.txt     Python dependencies
contract_types/        Agreement fields, rules, and clause variants (JSON)
frontend/
  index.html           Main application and landing page
  edit.js              Draft editing helpers
  recover.js           Local draft recovery helpers
  voice.js             Voice input
docs/images/           README screenshots
Dockerfile             Render and local Docker deployment
```

## Add an agreement template

1. Create a JSON file in `contract_types/` with a unique `id`.
2. Define the parties, fields, validation rules, preamble, signature roles, and clauses.
3. Give clauses variants where useful: `a`, `balanced`, and `b`.
4. Reference field values with `{{field_name}}`.
5. Restart the backend to load the new template.

## Limitations

- ClientClause does not replace advice from a qualified lawyer.
- The templates have not been reviewed by a practising lawyer. Laws and formalities vary by agreement and location.
- AI review, extraction, and rewriting can miss or misread details. Verify results against the original documents and confirm all terms before signing.
- OCR can misread scanned text. Check it against the original.
- Provider availability, response quality, and data handling depend on the configured AI service. Free provider tiers may impose rate limits or change their terms.

## About the project

Built by [Garv Agarwala](https://github.com/Garvag884) for the HackIndia **AI for Lawyers Hackathon** (Problem Statement 3: Smart Contract Creation; tracks: AI Contract Drafting and Access to Justice).
