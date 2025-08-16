# Autopilot API (Minimal, Vercel-ready)

Pure serverless functions in `/api`. No build step. Deploy on Vercel:
- New Project → Import from Git or "Add New… → Project" and drag-drop this folder
- Framework Preset: **Other**
- No build command
- Root directory: repo root (where this README and `/api` live)

Endpoints:
- `/api/health` → `{ ok: true, text: "healthy" }`
- `/api/link_token_create` (POST) → `{ link_token: "sandbox-link-token-abc123" }`
- `/api/sandbox_link` (POST) → `{ ok: true }`
- `/api/subscriptions` (GET) → `{ subs, audits }`

CORS is enabled for all origins via `api/_cors.js`.
