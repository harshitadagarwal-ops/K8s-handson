# AGENTS.md

Guidance for coding agents (Droid) working in this repo. Keep changes small.

## What this is
A 3-tier teaching demo for Kubernetes: `frontend` (Flask, port 8080) calls
`backend` (Flask REST API, port 5000), which uses MySQL. See `README.md`.

- `backend/`: Flask API (`app.py`), tests in `test_app.py`
- `frontend/`: Flask web UI (`app.py`, `templates/`), tests in `test_app.py`
- `manifests/`: Kubernetes YAML, namespace `demo`, applied with `kubectl apply -f manifests/`
- `.github/workflows/`: CI, CD and Droid workflows

## Validate before proposing a change
```bash
cd backend && pip install -r requirements.txt && pytest
cd frontend && pip install -r requirements.txt && pytest
kubeconform -strict -ignore-missing-schemas manifests/
docker build ./backend && docker build ./frontend
```
Tests mock the database, so no MySQL is needed.

## Intentional choices (do not "fix")
- MySQL uses `emptyDir`. Data loss on pod restart is by design for the demo.
- Manifests use `backend:latest` / `frontend:latest` with `imagePullPolicy: IfNotPresent`
  so locally built images work in Minikube and kind.
- `manifests/01-config-and-secret.yaml` holds demo-only credentials. Do not replace
  them with real values, and never commit real secrets anywhere.
- The frontend Service is a NodePort (30080) on purpose.

## Conventions
- Python 3.12. Pin dependency versions in `requirements.txt`.
- Both services expose `GET /health`; Kubernetes readiness probes depend on it.
- Keep fixes minimal. Do not add dependencies or refactor unrelated code.
- Add or update a test when behavior changes.

## Off limits
- Do not edit anything under `.github/workflows/`.
- Do not change `ANTHROPIC_API_KEY` handling or any secret configuration.
- Never push to `main`; propose changes as a pull request.
