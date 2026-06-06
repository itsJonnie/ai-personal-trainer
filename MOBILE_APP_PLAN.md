# AI Personal Trainer — Full Mobile App Implementation Plan

**Project context**: This plan covers turning the existing `ai-personal-trainer` (React/Vite web frontend + Express/SQLite backend) inside the senior-design-project-part01 repo into a production-grade mobile application. Cloning the repo was done so the mobile work can be added cleanly. The other contributors are no longer active; you (jonathan-sher) are driving this forward.

**User intent reminder** (from your messages):
- Current state: Locally hosted web chat interface using a Meta Llama model via OpenRouter (in the original description) to coach on gym use.
- Goal: Full-fledged mobile app experience.
- You prefer the real Meta Llama experience via OpenRouter.

**Current code reality** (as of June 2026 clone):
- Backend (`server/server.js`): Uses `groq-sdk` with Groq’s `llama-3.3-70b-versatile` by default when `AI_MOCK=false`. Vision analysis is explicitly still mocked (`analyzeImage` always falls back to `mockImageAnalysis`). OpenRouter is **not** wired in the current codebase.
- Frontend: Modern React 19 + React Router 7 + Vite (with Rolldown), already configured as a PWA (VitePWA plugin, standalone display). Responsive breakpoints exist but are not a native mobile experience.
- Auth: CSUN email only (`@csun.edu` / `@my.csun.edu`). JWT access token (15 min) + httpOnly refresh cookie (7 days). The api client in the web app relies on `credentials: 'include'`.
- Core features delivered:
  - Signup/login with two-step profile capture (height/weight/goal/experience).
  - Protected chat with personalization context injected server-side.
  - Persistent chat history (last 30 days, auto-pruned).
  - Camera modal: take photo or pick from library → base64 → `/api/analyze-form` (mock today).
  - Profile editing + avatar URL storage.
  - Sidebar + topbar navigation, recent chats sidebar, nice red/black “SRC/CSUN” branding.
- Backend persistence: single-file SQLite (`trainer.db`) with WAL. Tables for users, chat_messages (with expiry), password_resets.
- Dev ergonomics: `AI_MOCK=true` flag for fully offline, `VITE_DEV_API_PROXY_TARGET`, CORS list driven by env.

The web app serves as an excellent vertical slice and living reference for UX copy, flows, and branding.

---

## Goals & Non-Goals

### Goals for v1 Mobile
- Native-first experience: excellent touch, keyboard handling, camera UX, gestures.
- Same (or better) AI coaching quality as the web chat, with real vision form analysis.
- Use a Meta Llama model accessible via OpenRouter (your stated preference). Support switching providers.
- Reuse the existing backend API with only minimal, mobile-friendly changes (no big rewrite).
- Production-ready auth that works across web + mobile.
- Fast iteration with Expo (OTA updates, easy builds via EAS).
- Clear path to App Store + Google Play, TestFlight/internal distribution.
- Beautiful, consistent CSUN/SRC red-black visual language.

### Non-Goals for v1 (defer)
- Social features, leaderboards, community feeds.
- Advanced workout logging with sets/reps/volume tracking (can start simple).
- Real-time streaming chat unless provider + infra is ready (post-MVP).
- Multi-tenancy or school-wide admin dashboards (keep single-app focus).

---

## Recommended Tech Stack

**Mobile Client**
- React Native + Expo SDK (latest stable at start of project — Expo 52+ range in 2026 ecosystem).
- Expo Router (file-based routing) or React Navigation 7 + TypeScript.
- State: TanStack Query (data fetching + caching) + Zustand (client-only UI state) or Jotai. Avoid heavy Redux.
- Forms: React Hook Form + Zod validation.
- Camera / Media: `expo-camera` + `expo-image-picker` + `expo-image-manipulator`.
- Storage: `expo-secure-store` for refresh tokens + sensitive values; AsyncStorage for non-sensitive cache.
- Notifications (future): `expo-notifications` for workout reminders or “time to train” nudges.
- Build & deploy: EAS Build, EAS Submit. Expo Go for rapid dev on devices.
- TypeScript from day one (new mobile project). Share zod schemas / types with backend where practical.

**Backend (Enhance, Don’t Replace)**
- Keep the Express + better-sqlite3 server.
- Make LLM provider pluggable (primary: OpenRouter with compatible OpenAI client; fallback/alt: direct Groq or Anthropic or OpenAI).
- For vision/form analysis: route through a vision-capable model. Good candidates via OpenRouter: Llama-3.2 vision variants, GPT-4o, Claude 3.5/Opus, Qwen2-VL, etc.
- Small API changes:
  - `/api/auth/refresh` should accept either cookie **or** `{ refreshToken }` body (for mobile).
  - `/api/auth/logout` should also accept refresh token in body to clear it.
  - Future: add `?platform=mobile` or `User-Agent` hinting, or simply a header `X-Client: mobile` for analytics/rate limits.
  - Image upload size limits + compression guidance on both sides.
- Add rate limiting and basic usage metrics around `/api/chat` and `/api/analyze-form` before going public.
- Consider moving to managed Postgres + migrations (Prisma or Kysely) once user count or chat volume grows; SQLite is fine for solo MVP and early users.

**Shared Concerns**
- OpenAPI spec (or at least a typed client generated from routes) — big win for mobile + future web.
- Consistent error shape: `{ error: string, detail?: any, code?: string }`.
- Environment-driven config for everything (never hard-coded keys).

**Deployment Targets**
- Backend: Railway, Render, Fly.io, or Vercel Edge (if you refactor some handlers). Plain Node works great on most PaaS.
- Mobile: EAS to TestFlight + Google Play internal testing first. Production later.
- Web (optional): You can keep the PWA version alive and served from the same backend (or a static host + same API origin).

---

## Current API Surface (Copy This Into An OpenAPI Spec Later)

**Auth**
- POST /api/auth/signup — creates CSUN user + immediate login
- POST /api/auth/login — returns {user, accessToken}; sets refresh cookie
- POST /api/auth/refresh — uses cookie or body; rotates refresh cookie
- POST /api/auth/logout — clears refresh cookie
- POST /api/auth/forgot-password
- POST /api/auth/reset-password

**User**
- GET /api/user/profile (auth)
- PUT /api/user/profile (auth)
- POST /api/user/avatar (auth, accepts avatar_url)

**Chat / Coaching**
- POST /api/chat (optionalAuth) — main conversational endpoint + saves history for logged-in users
- GET /api/chat/history (auth)
- POST /api/trainer (optionalAuth) — legacy-ish single-turn

**Vision / Form**
- POST /api/analyze-form (optionalAuth) — expects { image: "data:image/...;base64...", prompt? }

**Ops**
- GET /api/health
- GET /api/diag

Every protected route uses Bearer `Authorization: Bearer <accessToken>`.

---

## Key Gaps & Mobile-Specific Changes

1. **Auth for Native Clients**
   - Web flow relies on cookies for refresh token. Mobile will use SecureStore.
   - Modify refresh and logout endpoints (or add a small mobile variant) so the client can send the refresh token in JSON body when cookies aren’t available.
   - Store accessToken in memory; refresh proactively ~1 min before expiry (same strategy as web).

2. **LLM Provider Switch (OpenRouter First Class)**
   - Add new env vars on backend: `OPENROUTER_API_KEY`, `OPENROUTER_MODEL` (or `LLM_PROVIDER=openrouter`, `LLM_MODEL=meta-llama/llama-3.2-...`).
   - Create a tiny abstraction layer:
     ```js
     if (provider === 'openrouter') {
       const openai = new OpenAI({ baseURL: 'https://openrouter.ai/api/v1', apiKey: ... });
       // call openai.chat.completions.create
     } else if (provider === 'groq') {
       // existing groq-sdk path
     }
     ```
   - For vision, pick a model that supports images (most OpenRouter vision listings do). Pass the image as a proper content part (`{type: "image_url", image_url: {url: dataUrl}}`).
   - Add a system prompt version specific to form analysis that emphasizes safety (no medical advice, refer to pros for pain/injury).

3. **CSUN Restriction vs General Use**
   - Keep it as a feature flag or env toggle (`ALLOW_ANY_EMAIL=true`).
   - For true “full-fledged” (beyond CSUN students) you’ll probably want to relax or gate it behind university-affiliation check or open the floodgates with a note.

4. **Vision Quality & Safety**
   - Make very clear in UI (and maybe a disclaimer modal) that form feedback is AI-generated, not a substitute for a coach or physical therapist.
   - Consider watermarking or logging every analyzed image (store the image hash or metadata, not necessarily the raw file, for abuse moderation).

5. **Rate Limiting & Cost Control**
   - Add simple in-memory or Redis-backed rate limiters keyed by user id for chat and analyze endpoints.
   - Log token usage (if provider returns usage metadata) so you can see spend.

6. **Mobile UX/Performance**
   - Chat history can get long; implement pagination or virtualized list + “load earlier”.
   - Composer should be resilient to slow keyboards; support voice input later.
   - Image compression before upload (expo-image-manipulator) to keep payloads reasonable.
   - Optimistic UI on chat send with rollback on failure.
   - Dark theme is already the primary; keep it and make sure it looks native.

---

## Proposed App Structure (RN + Expo + TS)

```
ai-personal-trainer-mobile/
├── app/                        # Expo Router (or src/app)
│   ├── _layout.tsx
│   ├── (auth)/
│   │   ├── login.tsx
│   │   ├── signup.tsx
│   │   ├── forgot.tsx
│   │   └── reset.tsx
│   ├── (app)/
│   │   ├── _layout.tsx
│   │   ├── index.tsx          # Chat / main feed
│   │   ├── profile.tsx
│   │   └── analyze.tsx        # dedicated form camera flow
│   └── +not-found.tsx
├── components/
│   ├── ChatMessage.tsx
│   ├── Composer.tsx
│   ├── CameraFab.tsx
│   ├── HistoryList.tsx
│   └── ...
├── lib/
│   ├── api.ts                 # same request/response logic, token refresh
│   ├── auth.store.ts          # secure token storage + refresh loop
│   ├── queryClient.ts
│   └── formatters.ts          # highlightExercises + helpers, copy from web
├── hooks/
├── types/
├── assets/
├── eas.json
├── app.json
├── tsconfig.json
└── package.json
```

Reuse or lightly fork:
- `highlightExercises` logic (very portable).
- Error handling patterns from web api client.
- Exact copy from ProfilePage, signup steps, goal/experience enums.

---

## Feature Phases

### Phase 0 — Foundations (1–2 weeks)
- Add OpenAPI doc or high-quality type definition file for all routes.
- Refactor backend LLM layer to support OpenRouter + vision (end-to-end test with a vision model).
- Make refresh/logout accept body token for mobile clients.
- Add basic rate limiting + request logging.
- Decide: Allow non-CSUN emails? Add a flag.
- Create `MOBILE_APP_PLAN.md` (this file) and an ADR for provider choice.
- Bootstrap Expo project + TypeScript + ESLint + Prettier + TanStack Query.

### Phase 1 — Auth Surfaces (1 week)
- Login, Signup (two-step), Forgot, Reset.
- Persist tokens with SecureStore.
- Auto-refresh loop.
- Protected route layout.
- Connect to real backend (or your deployed instance).

### Phase 2 — Core Chat (1.5–2 weeks)
- Chat feed + Composer (Enter to send, Shift+Enter equivalent on mobile is just multiline).
- Recent chats sidebar (or bottom sheet / history screen).
- Personalization visible (show what profile data was sent).
- Optimistic messages + error states.
- Load history on login; background refresh option.
- Copy the nice red exercise name highlighting.

### Phase 3 — Form Analysis + Camera (1 week)
- Native camera + photo library permissions flow.
- Capture or pick → compress → send base64 to `/api/analyze-form`.
- Show result in chat thread (as assistant message) or in a dedicated analysis result card.
- Replace current mock behavior when real vision is live.
- Nice loading / analyzing state (matches web).

### Phase 4 — Profile & Polish (1 week)
- Profile screen (read + update).
- Avatar (later: allow photo upload as avatar if desired).
- Logout everywhere.
- Empty states, loading skeletons, error toasts.
- Settings: theme toggle (if you want light), model/provider info (read-only), legal disclaimer.

### Phase 5 — Polish + Mobile-Native Wins (1–2 weeks)
- Haptics on send, long-press to copy message.
- Pull-to-refresh on history.
- Infinite scroll or “load more” for chat history.
- Keyboard avoiding view handling that doesn’t suck.
- Android navigation bar / safe area tweaks.
- Splash + app icon (use existing red SRC branding).
- First-run onboarding hint: “This is an AI coach — for serious pain/injury see a professional.”

### Phase 6 — Deployment & Hardening
- EAS dev builds → internal testing group.
- Backend deployment (prod env vars: real keys, strong JWT secret, allowed origins tightened).
- Add proper logging / observability (even just Pino + console to platform logs).
- Create store listings copy, privacy policy (especially if you store images or health-adjacent data).
- Crash reporting (Sentry for Expo is easy).
- Optional: push notification scaffolding for “train today” reminders.

### Phase 7 — Post-v1 Enhancements
- Save generated workout plans as structured objects (client or server) and let user mark completion.
- Progress photos over time (store image urls on user or separate table).
- Voice dictation for chat input (`expo-speech` + STT via provider).
- Offline queue: allow writing messages while offline, flush when reconnected.
- Exercise library seeded from successful AI suggestions over time.
- Export chat history (PDF or markdown).
- Apple Watch / Wear OS companion (later).

---

## Timeline (Best-Case Solo With Good Focus)

- Phase 0: 10–14 days
- Phase 1–3: 4–6 weeks
- Phase 4–5: 2–3 weeks
- Phase 6: 1–2 weeks (depends on store review + EAS build tuning)
- Total first shippable v1 on device: ~8–12 weeks part-time.

Add buffer for:
- Real vision tuning (prompt engineering + fallback behavior).
- Provider outages or rate limits during dev (keep mock mode forever).
- iOS/Android review cycles.

---

## Risks & Mitigations

- **Provider cost or deprecation**: Abstract all LLM calls. Add usage telemetry. Have a fallback model.
- **Vision accuracy**: Strong disclaimers everywhere. Consider second model or human review path (future).
- **CSUN-only vs open**: You can keep it restricted during school year and open after graduation, or fork the sign-up for “alumni / public” list.
- **Refresh token security**: Use SecureStore with access control on mobile. Rotate often. Consider short-lived access + refresh rotation (already doing rotation).
- **SQLite single file scaling**: Monitor size early. At ~hundreds of active users, migrate to Postgres + proper migrations. The schema is simple.
- **Keeping web working**: Any cookie change on server must remain backward compatible. Test both clients.
- **Form factor breakage**: Don’t over-index on the current web responsive breakpoints. Design the mobile app as a separate native product that happens to share the API and brand voice.

---

## Immediate Next Steps (After This Plan Is Reviewed)

1. Confirm preferences:
   - Open AI provider priority (OpenRouter + specific Llama model you want first).
   - CSUN email restriction relaxation?
   - Keep web PWA running in parallel or migrate everyone to mobile over time?

2. Backend prep (can happen in parallel with mobile bootstrap):
   - Create the pluggable LLM service.
   - Wire a real vision model through OpenRouter.
   - Update refresh + logout to support body token.
   - Add minimal rate limiting.

3. Create the mobile repo structure:
   - Either inside this repo (`ai-personal-trainer-mobile/`) or a fresh sibling git repo.
   - Add a README pointing back to this plan and the server.

4. Stand up a staging backend URL:
   - Deploy current server (with your real keys) behind HTTPS.
   - Use that target for the mobile app during development (`VITE_API_BASE` equivalent on RN side).

5. Start with auth + chat loop end-to-end (the highest value vertical slice).

---

## Appendix: Files Worth Forking / Copying

From `ai-personal-trainer/` (web source, for reference):
- `src/utils/formatters.js` (exercise highlighter)
- `src/services/api.js` (request wrapper + auto-refresh logic — adapt)
- `src/contexts/AuthContext.jsx` + `UserContext.jsx` (state machine ideas)
- Chat, Composer, CameraModal, ProfilePage JSX as interaction model reference
- Tailwind-less CSS patterns (the index.css in the web app) for color tokens

From `ai-personal-trainer/server/`:
- Entire `server.js` (routes + db schema + buildUserContext)
- `.env.example` + production example (document all required keys)

Branding assets:
- The red `#ff3b3b` + `#1a1b20`/#0f0f10 darks.
- “SRC” badge treatment in `<div class="gpt-badge">`.
- Logo ideas can be recreated in React Native with SVG or simple image asset.

---

**End of plan.**

This document is intentionally long because the gap between a cute localhost prototype and a real mobile product is mostly in auth, providers, ops polish, and mobile-native details — not in reinventing the coach logic.

Start executing Phase 0 on the backend while spinning the Expo shell. Come back and tick off phases here.

If you want, I can immediately:
- Generate the OpenRouter-capable backend diff / abstraction patch.
- Bootstrap the Expo project skeleton with the right screens wired to a placeholder API client.
- Create a shared Types package.

Just say the word and the next concrete artifact appears. Let's ship a real coach in your pocket.
