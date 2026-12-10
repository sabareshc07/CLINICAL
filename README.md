# Clinical Prior-Authorization Support

This project is a prior-authorization support application for healthcare teams. It helps organize clinical documentation, evaluate cases against payer policies, and prepare evidence-backed decisions for human review.

This application provides decision support, not a substitute for clinical judgment or payer review. Verify all generated content before using it in a real authorization workflow.

## Features

- Upload and parse clinical documents, including PDF and DOCX files.
- Create and manage prior-authorization cases.
- Evaluate cases using a multi-step agent workflow and payer policy information.
- Present decision rationale, supporting citations, and appeal-drafting support.
- Stream case progress to the web application.
- Maintain case evidence and audit information.
- Provide FHIR-oriented APIs and optional external integrations.

## Technology

- **Frontend:** React, TypeScript, and Vite
- **Backend:** Python 3.11+, FastAPI, and Pydantic
- **Database:** PostgreSQL with pgvector
- **Optional services:** Redis and AWS integrations
- **AI providers:** Anthropic, OpenRouter, or AWS Bedrock

## Getting started

### Prerequisites

- Python 3.11 or newer
- Node.js and npm
- Docker Desktop (for the local PostgreSQL and Redis services)
- An API key for the configured AI provider if you want to run AI-powered workflows

### 1. Configure the environment

From the repository root, copy the example environment file:

```powershell
Copy-Item .env.example .env
```

For a local development setup, set `DATABASE_URL` to use the PostgreSQL host port configured in `docker-compose.yml`. Replace the placeholders with the credentials and database name configured for the `postgres` service:

```text
DATABASE_URL=postgresql://user:password@localhost:15432/database
```

Set `OPENROUTER_API_KEY`, `ANTHROPIC_API_KEY`, or the appropriate AWS credentials for the provider selected by `LLM_PROVIDER`. Keep `.env` private and do not commit it.

### 2. Start the supporting services

```powershell
docker compose up -d postgres redis
```

### 3. Start the backend

In a new terminal from the repository root:

```powershell
Set-Location backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The API is available at `http://localhost:8000`; interactive API documentation is at `http://localhost:8000/docs`.

### 4. Start the frontend

In another terminal:

```powershell
Set-Location frontend
npm install
npm run dev
```

Open the local address printed by Vite (by default, `http://localhost:5173`).

## Docker Compose

The default Compose configuration starts PostgreSQL and Redis. To start the backend and frontend containers as well, configure `.env` and run:

```powershell
docker compose --profile full up --build
```

## Tests and checks

Run backend tests:

```powershell
Set-Location backend
pytest
```

Build and type-check the frontend:

```powershell
Set-Location frontend
npm run build
```

The repository also includes Makefile shortcuts such as `make backend.test`, `make backend.lint`, and `make frontend.build`.

## Documentation

- [Architecture overview](ARCHITECTURE.md)
- [Architecture diagrams](docs/ARCHITECTURE_DIAGRAM.md)
- [Documentation index](docs/INDEX.md)
- [Roadmap](ROADMAP.md)
- [Changelog](CHANGELOG.md)
- [Contributing guide](CONTRIBUTING.md)
- [Security policy](SECURITY.md)

## Repository structure

```text
backend/       FastAPI application, database schema, and tests
frontend/      React web application
data/          Policy and reference data
demo_pdfs/     Sample documents for local evaluation
docs/          Project documentation and diagrams
ops/           Deployment and operations resources
charts/        Kubernetes Helm charts
```

## License

See [LICENSE](LICENSE) for the terms that apply to this project.
