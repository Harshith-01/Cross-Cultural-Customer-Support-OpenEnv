---
title: Cross-Cultural Customer Support OpenEnv
emoji: "🚀"
colorFrom: blue
colorTo: green
sdk: docker
app_port: 7860
pinned: false
---

# Cross-Cultural Customer Support Escalation

This project is a FastAPI-powered OpenEnv environment for evaluating customer-support agents on realistic multilingual support workflows. It includes deterministic tasks, a mock customer/order database, a small semantic knowledge base, shaped scoring, an HTTP API, an inference baseline, Docker support, and a functional browser UI at `/ui`.

## What It Implements

The environment asks an agent to inspect a support ticket and choose structured actions:

- `categorize_ticket`: assign a category and support tags.
- `query_database`: look up mock customer/order records.
- `search_knowledge_base`: retrieve troubleshooting and escalation guidance.
- `reply_to_user`: send an English or Japanese customer reply.
- `escalate_ticket`: send structured engineering notes.
- `end_turn`: finish the episode.

The feature is not a dummy frontend wrapper. The UI calls the real API, resets scenarios, executes actions, renders ticket state, shows timeline events from the environment, tracks reward/steps/completion, and can prefill the next high-quality action for each scenario.

## Scenarios

| Task | Difficulty | Expected behavior |
| --- | --- | --- |
| `easy` | Easy | Categorize an English password reset ticket as `account` with the `password_reset` tag. |
| `medium` | Medium | Categorize a hardware issue, query the order database for the GPU serial, and reply with refund/replacement guidance. |
| `hard` | Hard | Search the KB for a Japanese API 500 incident, escalate using Kaizen-style engineering notes with `ERR-7782`, and reply in formal Japanese. |

## Tech Stack

- Python 3.10+
- FastAPI and Uvicorn for the HTTP server
- Pydantic for action, observation, and state models
- NumPy for lightweight TF-IDF/cosine retrieval
- OpenAI Python SDK for the optional inference baseline
- Plain HTML, CSS, and JavaScript for the frontend
- Docker for deployment/submission packaging

## Project Structure

```text
my_env/
  db.py                  # Mock customer DB and semantic KB
  env.py                 # Core OpenEnv-style environment and reward flow
  inference.py           # Optional model-driven baseline with fallbacks
  models.py              # Pydantic Action, Observation, and State schemas
  openenv.yaml           # Environment metadata
  server/app.py          # FastAPI API and static UI mount
  static/index.html      # Functional browser dashboard
  tasks/                 # Task definitions and deterministic graders
  scripts/               # Submission/check helper scripts
```

## Run Locally

Create and activate a virtual environment, then install dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Start the API and UI:

```powershell
uvicorn server.app:app --host 0.0.0.0 --port 7860
```

Open:

- API health: `http://127.0.0.1:7860/`
- Frontend: `http://127.0.0.1:7860/ui`
- OpenAPI docs: `http://127.0.0.1:7860/docs`

## API

Reset a scenario:

```bash
curl -X POST "http://127.0.0.1:7860/reset?task_name=medium"
```

Run an action:

```bash
curl -X POST "http://127.0.0.1:7860/step" \
  -H "Content-Type: application/json" \
  -d "{\"action_type\":\"query_database\",\"query\":\"Find latest order for user u100 GPU serial\"}"
```

Inspect state:

```bash
curl "http://127.0.0.1:7860/state"
```

## Scoring

Each task has a deterministic grader in `tasks/`. Rewards are shaped to give partial credit for useful progress and use strict open-interval values between `0.01` and `0.99`. The environment applies extra penalties for invalid actions, repeated actions, and suspicious payloads. Episodes finish when the agent ends the turn, reaches the step limit, or satisfies the task objective threshold.

## Inference Baseline

`inference.py` can call an OpenAI-compatible chat endpoint and asks the model to emit a JSON action. It also contains deterministic fallback actions so malformed model output still produces an evaluable trajectory.

Set environment variables before running:

```powershell
$env:HF_TOKEN = "your-token"
$env:API_BASE_URL = "https://router.huggingface.co/v1"
$env:MODEL_NAME = "Qwen/Qwen2.5-72B-Instruct"
python inference.py
```

## Docker

```bash
docker build -t openenv-support:local .
docker run -p 7860:7860 openenv-support:local
```

## Validation

Useful local checks:

```powershell
python -m compileall server tasks env.py db.py models.py inference.py
.\.venv\Scripts\python.exe -c "from fastapi.testclient import TestClient; from server.app import app; c=TestClient(app); assert c.post('/reset', params={'task_name':'easy'}).status_code==200; assert c.post('/step', json={'action_type':'categorize_ticket','category':'account','tags':['password_reset']}).json()['done'] is True; assert c.get('/ui/').status_code==200; print('ok')"
```

The helper scripts in `scripts/` also run OpenEnv validation, Docker build, and a local API smoke test when the relevant tools are available.
