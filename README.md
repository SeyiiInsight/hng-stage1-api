# Personal API

A minimal REST API built with Python/FastAPI, deployed on a VPS with Nginx reverse proxy.

## Tech Stack
- Python 3 + FastAPI
- Uvicorn (ASGI server)
- Nginx (reverse proxy)
- Systemd (process manager)
- Ubuntu 22.04 (VPS)

## Run Locally

```bash
git clone https://github.com/SeyiiInsight/hng-stage1-api.git
cd hng-stage1-api
python3 -m venv venv
venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

## Endpoints

| Endpoint  | Method | Response |
|-----------|--------|----------|
| `/`       | GET    | `{"message": "API is running"}` |
| `/health` | GET    | `{"message": "healthy"}` |
| `/me`     | GET    | `{"name": "...", "email": "...", "github": "..."}` |

## Live URL

http://16.171.1.111