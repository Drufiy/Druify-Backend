# Prash by Drufiy — Backend

**Your CI never breaks twice.**

Prash is an autonomous CI/CD repair agent for GitHub Actions. It receives failed workflow events, retrieves and analyses logs, classifies repair risk, creates corrective pull requests when appropriate, and verifies the result against subsequent CI runs.

This repository contains the backend services and agent workflow.

## How it works

1. A connected repository sends a signed `workflow_run` webhook.
2. Prash retrieves the relevant GitHub Actions logs.
3. The diagnosis agent identifies the failure, root cause, repair category, confidence, and proposed file changes.
4. Safety checks compare proposed changes with known-good workflow files.
5. Eligible repairs are committed to a dedicated branch and opened as pull requests.
6. Prash watches every workflow associated with the repair commit.
7. A passing result is marked verified; a failed attempt can trigger a second diagnosis using the new evidence.

## Architecture

- **API:** FastAPI and Python
- **Database:** Supabase/PostgreSQL
- **Realtime events:** Supabase Realtime
- **Authentication:** GitHub OAuth with JWT sessions
- **Repository integration:** GitHub REST API and signed webhooks
- **AI workflow:** Structured model output with fallback handling
- **Deployment target:** Containerised cloud runtime

## Repository structure

```text
app/
├── agent/       # diagnosis, log retrieval, repair creation and verification
├── routes/      # authentication, repositories and CI-run APIs
├── auth.py      # JWT and authenticated-user handling
├── db.py        # Supabase client and health checks
├── webhook.py   # GitHub event verification and routing
└── main.py      # FastAPI application
evals/           # agent evaluation assets
tests/           # automated backend tests
```

## Local development

```bash
python -m venv .venv
# Activate the environment for your operating system
pip install -r requirements.txt
pytest
uvicorn app.main:app --reload
```

Configure the required GitHub, Supabase, authentication, and model-provider environment variables before starting the service. Never commit production credentials.

## Documentation

- [Complete product document](./PRODUCT.md)
- [Architecture and implementation roadmap](./ROADMAP.md)
- [Sprint plan](./SPRINT_PLAN.md)
- [Public frontend](https://github.com/ManeeshAwasthi/Prash-frontend)

## Status

Prash is in early access and is being developed with design-partner feedback. Automated repairs should be tested in controlled repositories before production adoption.

## Founders

Prash is being built at Drufiy by Aradhya Mishra and Maneesh Awasthi.
