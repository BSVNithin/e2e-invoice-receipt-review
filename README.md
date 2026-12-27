# Invoice Review

Upload a supplier invoice or receipt, check what the AI read from it, fix anything that is wrong, then approve or reject it.

Built for a fictional company, Northstar Facilities B.V. The app combines Azure document extraction, an independent AI cross-check, fixed finance rules and a human decision. **AI suggests, rules check, a person decides.**

## The problem

Northstar buys cleaning, maintenance, electrical and plumbing services from suppliers across the EU. Maya, in finance, receives invoices and employee receipts as PDFs, scans and phone photos, in English, Dutch, German or French. For each one she has to identify it, confirm the key values, check VAT and totals, and choose an accounting code by hand.

The app prepares that review for her. It does not approve anything by itself.

## Features

- Reads PDF, PNG and JPEG invoices and receipts (up to 4 MB), including English, Dutch, German and French samples
- Tells invoices and receipts apart
- Cross-checks Azure Document Intelligence against a second, independent AI reading
- Applies finance rules: required fields, EU VAT number format, totals, dates and duplicates
- Suggests an accounting (general ledger) code, which you can override
- Lets you correct fields, then approve or reject
- Drafts a correction email to the supplier (it never sends anything)
- Keeps a review history, and lets you delete entries
- Protects the API with a shared password when one is configured

## How it works

```mermaid
flowchart TD
    U[Upload invoice or receipt] --> C[1. Classify: invoice or receipt]
    C --> E[2. Extract fields with Document Intelligence]
    E --> R[3. Second reading by Azure OpenAI]
    R --> V[4. Finance rules]
    V --> G[5. Suggest accounting code]
    G --> H{Person reviews}
    H -->|Approve or reject| D[(Saved decision)]
    H -->|Correct fields| V
    H -->|Supplier must fix| M[Draft correction email]
```

1. **Classify.** Azure OpenAI decides whether the file is an invoice or a receipt.
2. **Extract.** Azure Document Intelligence (`prebuilt-invoice` or `prebuilt-receipt`) reads the fields, each with a confidence score.
3. **Cross-check.** Azure OpenAI reads the original file on its own. Document Intelligence stays the primary source; the AI only fills fields that are missing, and the app records where each value came from.
4. **Validate.** Plain Python rules, not AI, produce errors and warnings.
5. **Code.** Azure OpenAI picks one account from a fixed list of ten.

A document ends up **ready** (no errors) or **needs review** (at least one error).

### Rules applied to invoices

| Errors (block approval) | Warnings |
|---|---|
| Missing supplier, customer, invoice number, date, total or currency | Missing purchase order |
| Supplier VAT number missing or failing the EU format check | A key field read with less than 80% confidence |
| Customer name or VAT number is not Northstar's | |
| Subtotal plus VAT does not equal the total | |
| Total is zero or negative, or due date is before invoice date | |
| Duplicate supplier and invoice number | |

Receipts have a shorter rule set: merchant, date, currency, total and VAT are required, and totals must add up.

The VAT check validates format and checksum only. It does not confirm that a business is registered.

## Design decisions

- **Models gather evidence, code decides policy, a person decides the outcome.** Rules are plain Python, so they can be read and give the same result every time.
- **Document Intelligence comes first.** It returns typed fields with confidence scores. The language model fills gaps and does not overrule it.
- **The pipeline is a chain of separate steps**, so one can be added, swapped or removed without rewriting the others.
- **Azure details stay at the edges.** Adapters translate provider responses before the business code sees them.

## Tech stack

| Part | Tools |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Backend | Python 3.12+, FastAPI, Pydantic, SQLAlchemy |
| Storage | SQLite, with uploaded files on disk |
| AI | Azure AI Document Intelligence, Azure OpenAI |
| Packaging | One Docker image serving both the API and the web app |

## Run it locally

You need Python 3.12+, [uv](https://docs.astral.sh/uv/), Node.js 22+, pnpm 11, an Azure Document Intelligence resource and an Azure OpenAI chat deployment.

```bash
cd backend && uv sync --locked
```

```bash
cd frontend && pnpm install --frozen-lockfile
```

Create `backend/.env`:

```ini
AZURE_DOCUMENT_INTELLIGENCE_ENDPOINT=https://<region>.api.cognitive.microsoft.com/
AZURE_DOCUMENT_INTELLIGENCE_KEY=<key>
AZURE_OPENAI_ENDPOINT=https://<resource>.openai.azure.com/openai/v1/
AZURE_OPENAI_API_KEY=<key>
AZURE_OPENAI_DEPLOYMENT=<your deployment name>
# Optional. Set both to require a password.
# APP_ACCESS_PASSWORD=<password>
# APP_SESSION_SECRET=<long random string>
```

Create `frontend/.env`:

```ini
VITE_API_BASE_URL=http://localhost:8000
```

Then start both from the repository root:

```bash
./scripts/dev.sh
```

Open http://localhost:5173. Interactive API docs are at http://localhost:8000/docs.

Try it with the fictional files in `samples/generated/`. Several are deliberately wrong, so you can see the rules fire.

## Run it as one container

```bash
docker build -t invoice-review .
```

```bash
docker run -p 8000:8000 --env-file backend/.env -v invoice-data:/app/data invoice-review
```

Open http://localhost:8000. For Azure Container Apps, see [the deployment guide](docs/azure-deploy.md).

## Project layout

```text
backend/app/
  pipeline/      ordered processing steps
  providers/     Azure OpenAI adapters
  services/      Azure service clients
  documents/     routes, business rules, storage
  accounting/    account list
frontend/src/    web app
samples/         fictional test documents and expected results
docs/            architecture, API, deployment and tutorial notes
```

More detail: [architecture](docs/architecture.md) and [API and pipeline](docs/api-and-pipeline.md).

## Limits

- One company's rules and account list are built in.
- SQLite suits a single running instance, not several.
- No user accounts, only one shared password.
- No email sending or accounting-system integration.
- AI output can be wrong, so every document needs a human decision.

## Going to production

This is a teaching project, not a finished accounts-payable product. The tutorial suggests these upgrades:

1. Host the frontend and backend separately.
2. Replace SQLite with PostgreSQL and add database migrations.
3. Give each user their own sign-in, with roles and an audit trail (for example Microsoft Entra ID).
4. Separate staging from production, with automated deployments and versioned images.

## Learn how it was built

This project follows the [Invoice Review tutorial](https://learn.datalumina.com/docs/invoice-review) by Dave Ebbelaar at Datalumina, which builds it in this order:

1. Client brief, sample documents and architecture
2. Azure setup: account, CLI, AI Foundry and Document Intelligence
3. Backend: extraction, data models and the language model service
4. Pipeline: classification, chaining the steps and accounting codes
5. Application: API, frontend and the review loop
6. Deployment: container, Azure Container Apps, operations and clean-up

The tutorial's starting code and finished version are in [daveebbelaar/e2e-invoice-review](https://github.com/daveebbelaar/e2e-invoice-review).
