# ClientClause

**AI-assisted contract drafting and review for freelancers, employees, tenants, and small businesses in India.**

[Open the live prototype](https://clientclause.onrender.com/)

## Screenshots

Current landing page from the live prototype:

![ClientClause landing page](docs/images/clientclause-home.png)

## Architecture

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

Contract text and uploaded files are processed by the backend and may be sent to the configured AI provider. Draft versions and browser recovery data are stored locally; there is no server-side draft database in the prototype.

ClientClause helps people prepare a clearer first draft from a plain-English description, review an existing agreement, and edit or export the result. It is a prototype and a drafting aid, not legal advice.

## What it can do

### Create a contract

- Describe the deal in plain English. AI identifies the agreement type and extracts stated names, dates, amounts, and terms.
- Complete guided fields for missing details. Suggested template values are shown for confirmation; clear a value to leave it undecided and marked in the draft.
- Assemble a structured draft from the agreement's clause library. The draft checker flags missing fields, unresolved placeholders, validation issues, and selected one-sided wording.
- Compare available balanced and party-favouring clause options, then edit fields and rebuild the draft.
- Save versions in the current browser, compare them with the draft, or restore an earlier version.
- Improve the wording while reviewing the proposed changes and open questions.
- Download the structured draft as PDF or Word (DOCX).

### Review an existing agreement

- Paste contract text or upload a PDF, TXT, or image. Scanned PDFs and images can be read with OCR; check extracted text against the original.
- Get clause-level findings with quoted passages, plain-language explanations, and suggested points to clarify.
- Ask for a clearer working draft that is designed to preserve terms stated in the source. Review every change before using it.
- Where a supported agreement type can be identified, create a structured draft and check which quoted terms from the source may not have carried over.

### Check local requirements

The draft includes a state and Union Territory checklist with links to official legislation sources. It prompts users to verify stamp duty, registration, and execution requirements; it does not calculate fees or decide which requirements apply.

## Supported agreement types

ClientClause currently includes 16 templates:

- Consulting services
- Employment
- Event services
- Freelance services
- One-time goods sale
- Influencer and content creation
- Intellectual property assignment or licence
- Loan
- Maintenance and support
- Mutual non-disclosure agreement
- One-way non-disclosure agreement
- Partnership
- Rental
- SaaS and software services
- Subcontractor
- Supply of goods

Templates provide structured starting points. Confirm all commercial terms with the other party and have important agreements reviewed by a qualified lawyer.

## How drafting and AI work

- For structured contract creation, AI classifies the request and extracts facts. The agreement wording is assembled from the project's JSON clause templates and is not composed from scratch by the model.
- AI is also used for contract review and optional wording improvement. Treat findings and rewrites as suggestions; verify them against the original agreement.
- Deterministic checks flag missing inputs, invalid dates or numbers, unresolved fields, and selected clause risks. These checks cannot identify every legal or factual issue.
- AI providers are configured on the server. The app can try multiple configured providers in a selected priority order if a provider is unavailable.

## Privacy notes

- No account is required. The app has no configured server-side contract-draft database.
- Contract text sent for drafting, review, or improvement is sent to the configured AI provider for processing. The provider's own data-handling terms apply.
- Review text and completed review results are kept in the browser for up to seven days. Saved draft versions are stored in the browser on that device.
- Avoid entering sensitive personal or business information when using the public demo.

## Tech stack

- **Backend:** Python 3.10+, FastAPI, Uvicorn
- **Frontend:** HTML, CSS, and JavaScript; no frontend build step
- **AI providers:** Groq, Google Gemini, NVIDIA NIM, and OpenRouter
- **Document support:** PDF and DOCX generation, PDF/text extraction, and OCR for images or scanned pages
- **Templates:** JSON files in `contract_types/`
- **Deployment:** Docker; the included root `Dockerfile` runs the frontend and API together

## Run locally

You need Python 3.10 or newer and a key for at least one supported AI provider.

```bash
git clone https://github.com/Garvag884/ClientClause.git
cd ClientClause
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
```

Create `backend/.env` and add the credentials for the provider you want to use. For example:

```dotenv
LLM_PRIORITY=groq,nvidia,gemini,openrouter
GROQ_API_KEY=your_groq_key
GROQ_MODEL=your_groq_model_id
```

Other supported settings are:

| Provider | Required environment variables |
|---|---|
| Groq | `GROQ_API_KEY`, `GROQ_MODEL` |
| Google Gemini | `GEMINI_API_KEY` |
| NVIDIA NIM | `NVIDIA_API_KEY`, `NVIDIA_MODEL` |
| OpenRouter | `OPENROUTER_API_KEY`, `OPENROUTER_MODEL` |

`LLM_PRIORITY` is a comma-separated provider order. Only providers with their required credentials and model settings are used. Get current model IDs from the provider's dashboard. Keep `backend/.env` private and never commit API keys.

Start the app from the backend directory:

```bash
cd backend
uvicorn main:app --reload
```

Open <http://127.0.0.1:8000>. The health endpoint is <http://127.0.0.1:8000/api/health>.

## Deploy on Render

The live prototype is deployed at [clientclause.onrender.com](https://clientclause.onrender.com/). To deploy your own instance:

1. Create a Render **Web Service** from the GitHub repository.
2. Choose **Docker** as the runtime and use the repository root as the Docker build context. The root `Dockerfile` installs dependencies, copies the backend, frontend, and contract templates, and starts Uvicorn on Render's `PORT`.
3. Add the required AI provider credentials and model ID as environment variables in Render. Set `LLM_PRIORITY` to the provider order you want.
4. Deploy and check `https://<your-service>.onrender.com/api/health` for `{"ok":true}`.

Keep API keys in Render environment settings or secrets, never in the repository. Availability and response time depend on the selected Render plan and AI provider limits; check their current terms for your deployment.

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
Dockerfile             Render and local Docker deployment
```

## Add an agreement template

Create a JSON file in `contract_types/` with a unique `id`, party definitions, fields, validation rules, preamble, signature roles, and clauses. Clause variants can include `a`, `balanced`, and `b` options. Use `{{field_name}}` for field values. Restart the backend to load the new template.

## Limitations

- ClientClause is a prototype and does not replace advice from a qualified lawyer.
- The templates have not been reviewed by a practising lawyer. Laws and formalities vary by agreement and location.
- AI review, extraction, and rewriting can miss or misread details. Verify results against the original documents and confirm all terms before signing.
- Provider availability, response quality, and data handling depend on the configured AI service. Free provider tiers may impose rate limits or change their terms.

## Project

Built by Garv Agarwala for the HackIndia **AI for Lawyers Hackathon** (Problem Statement 3: Smart Contract Creation; tracks: AI Contract Drafting and Access to Justice).
