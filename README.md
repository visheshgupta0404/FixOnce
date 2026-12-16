# FixOnce

**Every incident, fixed only once.** FixOnce is an AI on-call teammate that remembers. When something breaks, it recalls what worked last time (and what made it worse), proposes the fix, and waits for a human to approve it.

[![CI](https://github.com/visheshgupta0404/FixOnce/actions/workflows/ci.yml/badge.svg)](https://github.com/visheshgupta0404/FixOnce/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)

Built at **hackCBS 9.0** (Meko challenge, Track A) by Vedansh Mathur, Vishal Verma and Vishesh Gupta.

![FixOnce dashboard: service health, team memory, recalled evidence and an Apply fix button](docs/ui/laptop-dark.png)

## The problem

At 3 AM, the engineer on call shouldn't have to rediscover yesterday's fix. The answer usually lives in someone's head or an old chat thread, so people start from zero and repeat steps that made things worse.

## The result

Same simulated outage (database connections exhausted), with and without team memory:

| | Memory OFF | Memory ON |
|---|---|---|
| What the agent knew | No history | Recalled last incident's lesson |
| Tries | 3 wrong fixes | 1 correct fix |
| Outcome | Handed to a senior | Fixed |

With real Meko and Gemini over 5 runs, memory ON fixed it on the first try every time. This is a reproducible demo scenario, not a production benchmark.

![Memory OFF vs ON comparison](docs/ui/comparison.png)

## How it works

```mermaid
flowchart LR
    Service[Your service] --> Triage[Triage agent<br/>what broke?]
    Triage --> Recall[Recall agent<br/>past lessons]
    Recall --> Fixer[Fixer agent<br/>propose allowed fix]
    Fixer --> Human{Human approves?}
    Human -->|Apply| Check[Run and verify recovery]
    Human -->|Escalate| Senior[Hand to a senior]
    Check --> Scribe[Scribe agent<br/>save the lesson]
    Senior --> Scribe
    Scribe --> Meko[(Team memory)]
    Meko --> Recall
```

Five agents (Triage, Recall, Fixer, Recurrence, Scribe) share one orchestrator. When the same incident keeps coming back, the Recurrence agent flags it and suggests a permanent fix.

## Engineering highlights

- **Human in control.** The fixer can only propose actions from an allowed catalog, and nothing runs without approval. Team rules can block actions.
- **Memory that improves over time.** Lessons are saved after each incident, can be corrected or forgotten, and promoted to shared team knowledge once verified.
- **Privacy built in.** Emails, IPs, secrets, card and phone numbers are masked in logs before any agent reads them. A "What left this machine" panel shows every outgoing request.
- **Works offline.** Without API keys, built-in rules and an offline memory stand-in run the full demo.
- **Usable as a package.** Install with pip and point it at your own service with four HTTP routes or a Python adapter.

## Tech stack

Python, FastAPI, Uvicorn, Pydantic, httpx, Google Gemini, Meko (memory API), Docker Compose, pytest

## Run it

Offline demo, no keys needed:

```bash
git clone https://github.com/visheshgupta0404/FixOnce.git
cd FixOnce
cp .env.example .env
docker compose up --build -d
```

Open http://localhost:8000.

Without Docker (Python 3.11+):

```bash
python -m pip install "./backend[gemini]"
fixonce demo --env-file none
```

## Tests

```bash
cd backend
python -m pip install -e ".[dev]"
python -m pytest -q   # 35 tests
```

CI runs the test suite on every push.

## More detail

- [Full guide: real Meko setup, 5-minute demo, privacy, troubleshooting, limits](docs/GUIDE.md)
- [Use FixOnce with your own service](docs/package.md)
- [Design decisions](docs/DECISIONS.md)
- [Meko feature proposal](docs/feature-proposal.md)
