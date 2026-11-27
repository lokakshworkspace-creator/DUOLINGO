<div align="center">

<img src="assets/banner.svg" alt="Duolingo Clone: learn a language, one tiny win at a time" width="100%"/>

<br/>

[![Live Demo](https://img.shields.io/badge/▶_Live_Demo-58CC02?style=for-the-badge&labelColor=46A302)](https://duolingo-gold.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js_14-131f24?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-131f24?style=for-the-badge&logo=fastapi&logoColor=58CC02)](https://fastapi.tiangolo.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-131f24?style=for-the-badge&logo=typescript&logoColor=1CB0F6)](https://www.typescriptlang.org)
[![Tailwind](https://img.shields.io/badge/Tailwind-131f24?style=for-the-badge&logo=tailwindcss&logoColor=1CB0F6)](https://tailwindcss.com)
[![SQLite](https://img.shields.io/badge/SQLite-131f24?style=for-the-badge&logo=sqlite&logoColor=FFD900)](https://sqlite.org)

**A full-stack take on the Duolingo learning loop: a winding skill path, five exercise types, and the gamification that keeps you coming back.**

[Features](#-features) · [Architecture](#-architecture) · [Quick start](#-quick-start) · [API](#-api-map) · [Project layout](#-project-layout)

</div>

---

## 🎮 The loop

```
   pick a skill ──▶ 5 exercise types ──▶ lose a ❤️ on a miss ──▶ finish the lesson
        ▲                                                              │
        │                                                              ▼
   new skills unlock  ◀──  crowns & units  ◀──  XP + 🔥 streak + 🏆 achievements
```

Every lesson feeds the next one. XP builds your level, streaks reward showing up daily, and crowns track how well you know each skill.

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🗺️ Learning path
- A winding path of units and skills
- Skills unlock as you progress
- Per-skill **crown levels**
- **Legendary** mode: a timed, high-stakes run at a skill you already know
- Unit **guidebooks** with grammar notes and examples

</td>
<td width="50%" valign="top">

### 🧠 Five exercise types
| | |
|---|---|
| 🔘 | Multiple choice |
| 🧩 | Translate (word bank) |
| 🔗 | Match pairs |
| ✏️ | Fill in the blank |
| ⌨️ | Type the answer |

Answers are checked server-side, and spoken aloud with text-to-speech.

</td>
</tr>
<tr>
<td valign="top">

### 🎯 Gamification
- ❤️ **Hearts**: lose one per mistake, refill with gems (350 💎)
- ⚡ **XP** and level-ups
- 🔥 **Daily streaks**
- 💎 **Gems** and a **shop**
- 📜 **Daily quests** with claimable rewards
- 🏆 **Achievements** that pay out rewards

</td>
<td valign="top">

### 🎨 Feel
- Dark theme in Duolingo's palette, set in Nunito
- Chunky 3D buttons that press down when clicked
- Confetti on lesson complete
- Framer Motion transitions, modals, and toasts
- Responsive layout: sidebar on desktop, bottom nav on mobile

</td>
</tr>
<tr>
<td valign="top">

### 👥 Social
- **Leaderboard** to compare XP with other learners
- **Profile** with stats and unlocked achievements

</td>
<td valign="top">

### 🔐 Accounts
- Register and login with **JWT** auth
- bcrypt-hashed passwords
- Protected routes on the client, and a per-user **settings** page

</td>
</tr>
</table>

## 🧱 Architecture

```mermaid
flowchart LR
    subgraph Client["🖥️ Next.js 14 · App Router"]
        P["Pages<br/>path · lesson · quests<br/>shop · leaderboard · profile"]
        C["Context + hooks<br/>UserContext · useLessonSession"]
        P --- C
    end

    subgraph API["⚙️ FastAPI · /api/v1"]
        R["Routers<br/>auth · path · lesson · exercise<br/>quests · shop · legendary · …"]
        S["Services<br/>xp · hearts · streak<br/>achievements · unlock · quests"]
        R --> S
    end

    DB[("🗄️ SQLite<br/>SQLAlchemy ORM<br/>Alembic migrations")]

    C -- "fetch + JWT" --> R
    S --> DB
```

Game rules live in `backend/app/services/` (XP, hearts, streaks, unlocks, quests, achievements), so the routers stay thin and the logic can be tested on its own.

## 🚀 Quick start

You need **Node 18+** and **Python 3.10+**. Run the API and the frontend in two terminals.

### 1 · Backend

```bash
cd backend
python -m venv venv

# Windows
.\venv\Scripts\activate
# macOS / Linux
# source venv/bin/activate

pip install -r requirements.txt

# Seed data and tables are created on first start
uvicorn app.main:app --reload --port 8000
```

API: `http://localhost:8000` · Interactive docs: `http://localhost:8000/docs`

> The Next.js dev server proxies `/api/v1/*` to `http://127.0.0.1:8000`. `python run.py` serves on port **8080** instead. If you use it, set `API_REWRITE_DEST=http://127.0.0.1:8080/api/v1/:path*` for the frontend.

### 2 · Frontend

```bash
cd frontend
npm install
npm run dev
```

App: `http://localhost:3000`

### ⚙️ Environment variables

Copy [`.env.example`](.env.example) and fill in what you need. Everything has a development default.

| Variable | Used by | Purpose |
|---|---|---|
| `JWT_SECRET` | backend | Signs auth tokens. **Set this in production.** |
| `DATABASE_URL` | backend | Defaults to `sqlite:///./duolingo.db` |
| `CORS_ORIGINS` | backend | Comma-separated list of allowed frontend origins |
| `NEXT_PUBLIC_API_BASE` | frontend | API base URL. Defaults to the `/api/v1` proxy |
| `API_REWRITE_DEST` | frontend | Where Next.js proxies `/api/v1/*` |

## 🔌 API map

All routes are under `/api/v1`. Full schemas are in the Swagger UI at `/docs`.

| Area | Endpoints |
|---|---|
| 🔐 **Auth** | `POST /auth/register` · `POST /auth/login` · `GET /auth/me` |
| 🗺️ **Path** | `GET /path` · `GET /skills/{id}` · `POST /skills/{id}/jump` |
| 📘 **Lessons** | `POST /lesson/start` · `POST /lesson/complete` · `POST /practice/start` |
| ✅ **Exercises** | `POST /exercise/check` |
| 👑 **Legendary** | `POST /legendary/start` · `/check` · `/complete` |
| 📖 **Guidebooks** | `GET /guidebooks/{unit_id}` · `GET /units/{unit_id}/guidebook` |
| ❤️ **Hearts** | `POST /hearts/refill` · `POST /hearts/refill-gems` |
| 📜 **Quests** | `GET /quests` · `POST /quests/{id}/claim` |
| 🛍️ **Shop** | `GET /shop/items` · `POST /shop/purchase` |
| 🏆 **Social** | `GET /profile` · `GET /achievements` · `GET /leaderboard` |
| ⚙️ **Settings** | `GET /settings` · `PUT /settings` |

## 🗂️ Project layout

```
DUOLINGO/
├── assets/                  # README banner
├── backend/
│   ├── app/
│   │   ├── core/            # config, database, JWT security, dependencies
│   │   ├── models/          # SQLAlchemy models (user, course, lesson, progress, guidebook)
│   │   ├── routers/         # one file per API area
│   │   ├── schemas/         # Pydantic request/response models
│   │   ├── services/        # XP, hearts, streaks, unlocks, quests, achievements
│   │   └── seed/            # course content and achievements
│   ├── alembic/             # database migrations
│   └── run.py
└── frontend/
    ├── app/                 # App Router pages
    ├── components/          # lesson/ · path/ · overlay/ · ui/
    ├── context/             # global user state
    ├── hooks/               # useLessonSession
    └── lib/                 # typed API client and shared types
```

## 🛠️ Built with

| Layer | Tools |
|---|---|
| Frontend | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, Framer Motion, React Confetti, Lucide icons |
| Backend | FastAPI, SQLAlchemy 2, Alembic, Pydantic v2, python-jose (JWT), passlib + bcrypt |
| Data | SQLite, seeded with a Spanish course |
| Deploy | Vercel (frontend) |

---

<div align="center">

Built as a learning project and not affiliated with Duolingo. Made with 💚 and a lot of 🔥 streaks.

</div>
