# Momentum Demo (Tetris + Moment Ads)

Playable Tetris demo that serves a fixed-length ad on death (a transition moment), with Vault controls and session metrics.

## Run locally

```bash
pip install -r requirements.txt
uvicorn server:app --host 0.0.0.0 --port 8080
```

Open `http://localhost:8080/`.
Health check: `http://localhost:8080/api/health`.

## Deploy on Railway

This repo includes `Dockerfile` and `railway.toml`. On Railway, create a new project and deploy from this GitHub repository.
