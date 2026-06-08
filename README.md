# LEDGER.AI

AI-powered expense tracker with:
- React + Vite frontend
- Express + MongoDB backend
- JWT authentication
- Gemini-based receipt parsing
- Vercel frontend with Render backend routing

## Project Structure

```text
.
|-- backend
|-- frontend
|-- vercel.json
|-- .env.example
`-- .env.production.example
```

## Prerequisites

- Node.js 18+
- MongoDB Atlas or local MongoDB
- Google Gemini API key

## Local Setup

1. Create env files:
```powershell
Copy-Item .env.example .env
Copy-Item frontend\.env.development.example frontend\.env.development
```

2. Fill `.env`:
```env
PORT=5000
NODE_ENV=development
CLIENT_ORIGIN=http://localhost:5173
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/ledger_ai
JWT_SECRET=replace-with-a-long-random-secret
GEMINI_API_KEY=replace-with-your-google-gemini-api-key
GEMINI_MODEL=gemini-2.5-flash
```

3. Fill `frontend/.env.development`:
```env
VITE_BACKEND_URL=http://localhost:5000
```

4. Install dependencies:
```powershell
npm run install:all
```

5. Start backend:
```powershell
npm run dev:backend
```

6. Start frontend in a second terminal:
```powershell
npm run dev:frontend
```

## Local URLs

- Frontend: `http://localhost:5173`
- Backend health: `http://localhost:5000/api/health`

## Upload Behavior

Receipt files are processed in memory and sent to Gemini for extraction. This keeps the deployment simple and avoids external file-storage setup, but uploaded files are not persisted after request processing.

## Render Backend Deployment

Deploy the backend on Render and set these environment variables:

```env
NODE_ENV=production
CLIENT_ORIGIN=https://genai-app-ten.vercel.app
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/ledger_ai
JWT_SECRET=replace-with-a-long-random-secret
GEMINI_API_KEY=replace-with-your-google-gemini-api-key
GEMINI_MODEL=gemini-2.5-flash
```

Notes:
- Do not set `PORT` manually on Render; Render injects it.
- Add any Vercel preview or custom domains to `CLIENT_ORIGIN` as a comma-separated list.
- Verify the backend at `https://genai-app-un3j.onrender.com/api/health`.

## Vercel Frontend Deployment

Deploy the frontend from either the repository root or the `frontend` directory. The included Vercel configs route `/api/*` to the Render backend and everything else to the built frontend.

Notes:
- Remove any Vercel `VITE_BACKEND_URL` value that points to `localhost`.
- `VITE_BACKEND_URL` can be left unset when the Vercel `/api` rewrite is used.
- If `VITE_BACKEND_URL` is set, use `https://genai-app-un3j.onrender.com`.

## Production Checklist

- Use a strong `JWT_SECRET`
- Restrict `CLIENT_ORIGIN` to your real frontend domain
- Ensure MongoDB network access allows Render
- Verify Render `/api/health` after deploy
- Local development falls back to an in-memory store when MongoDB is unavailable. Set `DEV_MEMORY_STORE=false` if you want local auth and CRUD routes to fail instead of using that fallback.

More environment details are in [ENVIRONMENT_CONFIG.md](./ENVIRONMENT_CONFIG.md).
