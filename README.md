<div align="center">

# 🎲 On the Gamble Street

**A ranked online board game for 2–4 players.**
Buy plots on a round street, run Mints, Exchanges and Casinos, draw Wish cards, and stay away from the cop.
Play with friends on your own devices — or pass-and-play on one screen.

[![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Django Channels](https://img.shields.io/badge/Django%20Channels-WebSockets-2f9e44?style=for-the-badge&logo=socketdotio&logoColor=white)](https://channels.readthedocs.io/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

<sub><strong>CSCI 565 · Server-Side Development · Final Project</strong></sub>

**Akash Singh Bhatia** · **Ivan Miziuk**

</div>

---

## 📑 Contents

- [Features](#-features)
- [How online play works](#-how-online-play-works)
- [Models](#-models)
- [Run it on a laptop](#-run-it-on-a-laptop)
- [Docker](#-docker)
- [Deploy (Google Cloud Run)](#-deploy-google-cloud-run-minimal-deployment)
- [Known limits](#-known-limits)
- [Docs](#-docs)

## ✨ Features

| Area | What you get |
|---|---|
| **Accounts** | Join / Login / Logout with Django auth. Every player gets a **Profile** with rating, games, wins and match history. |
| **Lobby** | Open a room with a 5-character code, choose when the game ends and how many bots play. Join by code, pick from the list of open rooms, or watch a game in progress. |
| **Waiting room** | Updates live: see who sits and who is online. The host changes settings and presses **Start**. |
| **Real-time play** | Games run over WebSockets (Django Channels). A refresh or dropped connection picks the game back up where it left off. If someone leaves, the host can hand their player to a bot. |
| **Ranking** | After each online game: first place **+20**, last place **−20**, everyone else in between. Shown on the **Leaderboard** and profile pages. |
| **Pass-and-play** | Humans and bots on one screen — no account needed. |
| **Gambling for property** | Bet one of your plots for a rival's casino (win it or lose yours), or buy a rival's Mint/Exchange out at twice its value. |
| **Navigation** | A Bootstrap navbar on every page: Home, Lobby, Play, Leaderboard, About, Join/Login — or your profile + Logout. |

## 🔄 How online play works

Every browser in a room runs the same game rules (`web/js/rules/`) with the same random seed, so dice, cards and bots come out the same for everyone. Only the human choices differ — so only those go through the server.

```mermaid
sequenceDiagram
    participant P as Player browser
    participant S as Django Channels
    participant R as Everyone in the room

    P->>S: {"type": "move", "player": i, "id": "buy", "n": 3}
    S->>S: verify user is player i, number & save the move
    S-->>R: broadcast the move, in order
    Note over R: each browser applies the same move
    P->>S: {"type": "hello", "since": k} (after a reload)
    S-->>P: replay the missed moves
```

1. A player clicks an answer; the browser sends a move such as `{"type": "move", "player": i, "id": "buy", "n": 3}` over the room's WebSocket (`/ws/room/<CODE>/`).
2. The server (`game/consumers.py`) checks that this user really is player `i`, numbers the move, saves it in `GameSave.moves`, and sends it to every open tab of the room, in order.
3. Each browser applies the moves in that order — including its own, since it waits for the echo — so every screen stays in sync. An invalid choice is replaced by the same default everywhere.
4. A reloaded page asks for the moves it has not seen (`{"type": "hello", "since": k}`) and replays them at full speed.
5. When the game ends, a player's browser reports the final standings to `/room/<CODE>/result/`; the server saves one `MatchResult` per human and updates the ratings once.

## 🗃️ Models

| Model | Fields | Links |
|---|---|---|
| `accounts.Profile` | rating, games, wins | one-to-one `User` |
| `game.Room` | code, status, rounds, bots, times | FK `User` (host) |
| `game.Seat` | seat number | FK `Room`, FK `User` |
| `game.GameSave` | seed, moves (JSON) | one-to-one `Room` |
| `game.MatchResult` | place, worth, rating before / change | FK `Room`, FK `User` |

## 🚀 Run it on a laptop

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser   # optional, for /admin/
python manage.py runserver
```

Then open <http://127.0.0.1:8000/>.

> [!TIP]
> `runserver` uses daphne, so WebSockets work out of the box. To try a room with two players, log in as two users in two different browsers (or one normal window and one private window).

## 🐳 Docker

One container: nginx on port 80 serves `/static/` and forwards pages and `/ws/` to gunicorn (one uvicorn worker, ASGI). See `Dockerfile`, `nginx.conf` and `docker_run_server.sh`.

```bash
docker build -t gamble-street .
docker run -p 80:80 gamble-street
```

## ☁️ Deploy (Google Cloud Run, Minimal Deployment)

```bash
gcloud auth configure-docker us-west1-docker.pkg.dev
docker build -t us-west1-docker.pkg.dev/<PROJECT_ID>/<REPO>/gamble-street:v1 .
docker push us-west1-docker.pkg.dev/<PROJECT_ID>/<REPO>/gamble-street:v1

gcloud run deploy gamble-street \
    --image us-west1-docker.pkg.dev/<PROJECT_ID>/<REPO>/gamble-street:v1 \
    --region us-west1 --port 80 --min-instances 1 --max-instances 1 \
    --timeout 3600 --no-cpu-throttling --allow-unauthenticated \
    --set-env-vars DJANGO_SECRET_KEY=<a long random string>
```

- `min = max = 1` instance is required: the SQLite database and the WebSocket groups live in that one container.
- `--no-cpu-throttling` keeps the CPU on between requests; without it the background server and open WebSockets stall (nginx answers 502).
- `--timeout 3600` keeps WebSockets open for up to an hour; after that the page reconnects by itself.
- Forms work on `*.run.app` without extra settings (Django trusts the https origin of its own host). For another domain, set `DJANGO_CSRF_ORIGINS=https://your.domain`.

## ⚠️ Known limits

> [!WARNING]
> Read these before relying on a public deployment.

- **SQLite inside the container:** accounts, rooms and ratings reset when the service is redeployed or restarted.
- **Rules run in the browser:** a modified browser could make its own player play badly or report a wrong result. It cannot move for other players (the server checks who sends each move), and only the first result report counts.
- **Players who leave:** if a player leaves mid-game, the game waits for them until the host hands their player to a bot.

## 📚 Docs

- [Project wiki](https://github.com/imiziuk/Monopoly_Gamble/wiki) — proposal features, UI flow and architecture.
