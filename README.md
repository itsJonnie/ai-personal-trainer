# AI Personal Trainer

AI-powered personal trainer with conversational coaching and exercise form analysis.

This repo is the **web vertical slice** (React frontend + Node/Express backend) originally built as part of a CSUN senior design project. It is now being evolved independently with the clear goal of shipping a high-quality **cross-platform mobile app** (React Native + Expo) that reuses the same backend and AI capabilities.

## Current State (Web)

A working, self-contained web experience:

- Authentication: CSUN-only email (`@csun.edu` / `@my.csun.edu`) with password + JWT (15m access + 7d refresh cookie)
- Two-step signup: account → profile (height, weight, fitness goal, experience level)
- Protected chat interface driven by an AI coach (currently defaults to Groq `llama-3.3-70b-versatile`, mockable for offline)
- Persistent chat history (30-day retention, auto-pruned)
- Camera / photo library upload for exercise form feedback → `/api/analyze-form` (vision path is currently mocked; real vision coming)
- Profile editing and avatar URL
- Clean red/black CSUN/SRC-inspired UI, fully responsive + PWA manifest (can be installed)

The backend uses a single-file SQLite database (`trainer.db`) with WAL for chat history, users, and password resets.

## Tech Stack

**Frontend**
- React 19 + React Router 7
- Vite (Rolldown) + VitePWA plugin
- Modern vanilla CSS (no Tailwind in current slice)

**Backend**
- Node.js + Express
- better-sqlite3 (embedded DB)
- JWT (jsonwebtoken) + bcryptjs + httpOnly cookies
- Current AI: groq-sdk (pluggable design for OpenRouter + other providers planned)

## Goals for the Mobile Version

See the detailed implementation plan: [MOBILE_APP_PLAN.md](MOBILE_APP_PLAN.md)

Highlights:
- React Native + Expo (file-based routing, EAS builds)
- Same backend API (minimal mobile-friendly adjustments for refresh tokens, etc.)
- Primary AI path: Meta Llama models via **OpenRouter** (including vision-capable models for real form analysis)
- Native camera + photo library with sensible compression
- Secure token storage (`expo-secure-store`), TanStack Query, strong offline/mode behavior via `AI_MOCK`
- Beautiful native-feeling UX while keeping the signature CSUN red/black visual language
- Clear path to TestFlight + internal Google Play, then public stores

Non-goals for v1 mobile include social features, advanced volume logging, or multi-tenant admin dashboards (keep the focus tight).

## Quick Start (Local Development)

### 1. Backend (Express + SQLite)
```bash
cd server
cp .env.example .env
# Edit .env with real values (JWT_SECRET, GROQ_API_KEY, etc.)
npm install
npm start          # http://localhost:4000
```

### 2. Frontend (Vite)
```bash
# From project root
cp .env.example .env   # optional adjustments
npm install
npm run dev            # http://localhost:5173
```

### Environment Notes
- `.env.example` (root) and `server/.env.example` document every variable.
- Set `AI_MOCK=true` (or `VITE_AI_MOCK=true`) to run completely offline with canned responses.
- For local frontend ↔ backend dev without CORS pain, the Vite config proxies `/api` to the backend (configurable via `VITE_DEV_API_PROXY_TARGET`).

**Never commit real `.env` files or database files.** The `.gitignore` already excludes them.

## API Surface (Current)

- `POST /api/auth/signup`, `/api/auth/login`, `/api/auth/refresh`, `/api/auth/logout`
- `GET/PUT /api/user/profile`, `POST /api/user/avatar`
- `POST /api/chat`, `GET /api/chat/history`
- `POST /api/analyze-form` (image as base64)
- Health and diag endpoints

Auth uses `Authorization: Bearer <accessToken>` for protected routes (refresh can use cookie or body token).

## Project Structure (High Level)
```
ai-personal-trainer/
├── src/                 # React app (chat, auth, camera, profile, layout)
├── public/
├── server/              # Express API + SQLite
│   └── server.js
├── vite.config.js
├── package.json         # Frontend deps
└── MOBILE_APP_PLAN.md   # Detailed roadmap to production mobile app
```

## Next Steps (Current Focus)

1. Harden backend for mobile (pluggable LLM provider with OpenRouter first-class + real vision model, rate limiting, small refresh/logout updates).
2. Bootstrap the Expo/React Native client.
3. Wire end-to-end auth + chat + camera flows against a deployed or local backend.
4. Iterate on UX, polish, and EAS distribution.

See phases in MOBILE_APP_PLAN.md for the full breakdown.

## Origin & Ownership

This code was originally developed inside the `Csimmons117/senior-design-project-part01` repository as the AI trainer component of a CSUN CIT 480/481 senior capstone (ToroForgeAI / SRC revamp).

The web prototype has been separated here (`itsJonnie/ai-personal-trainer`) so it can be driven forward cleanly as a personal project with mobile as the primary deliverable. The original senior project contributors are no longer active on this slice.

## Contributing

This is currently a solo effort. Issues, discussions, and PRs are welcome once the foundation is more settled — especially around provider abstractions, prompt engineering for coaching + form feedback, and mobile UI polish.

## License

To be decided (likely MIT once a LICENSE file is added). For now, treat as personal project source.

---

**Status**: Web slice working and serving as the living spec for the mobile app. Backend prepared for pluggable real AI. Mobile kickoff in progress.
