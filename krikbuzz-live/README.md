# Krikbuzz Live – Full Stack Developer Round 2

A mobile-first real-time cricket match centre built with React, Express, MongoDB and WebSocket.

## Features
- Signup/login with bcrypt password hashing and JWT bearer tokens; server-side fan/admin roles.
- Persistent demo match (`demo`) and a delivery simulator that emits a ball every 3 seconds.
- Monotonic delivery sequence numbers, REST replay (`?since=`), and WebSocket live fan-out.
- Live score, legal-ball overs, run rate, ball-by-ball commentary.
- One prediction per fan per over, over locking, bucket scoring (10 exact / 3 adjacent), leaderboard.
- Realtime fan chat, 5 messages / 10 seconds per account/IP, Groq moderation when configured.
- AI commentary and data-grounded Ask the Match answers. Without a Groq key, safe deterministic fallback answers are used.

## Prerequisites
- Node.js 20+
- MongoDB local or MongoDB Atlas
- Optional Groq API key for LLM-powered commentary, Q&A and moderation

## Run locally

### 1. Backend
```bash
cd server
npm install
copy .env.example .env   # Windows PowerShell: Copy-Item .env.example .env
```
Edit `.env`: set a long `JWT_SECRET`, `MONGO_URI`, and optionally `GROQ_API_KEY`. Set `ADMIN_EMAIL` to the email you will use for your admin signup. The matching email receives the admin role at signup; all other users are fans.

```bash
npm run dev
```
API: `http://localhost:5000`; health: `http://localhost:5000/api/health`.

### 2. Frontend (new terminal)
```bash
cd client
npm install
npm run dev
```
Open `http://localhost:5173`. Create an account. The admin account is the email configured in `ADMIN_EMAIL` before signup.

For a hosted API, create `client/.env`:
```env
VITE_API_URL=https://krikbuzz-backend-dahs.onrender.com
```
Then run `npm run build` and deploy `client/dist` to a static host. Deploy the backend to a Node host and use MongoDB Atlas. Set `CLIENT_ORIGIN` to the exact deployed frontend origin.

## API contract
- `GET /api/health`
- `POST /api/auth/signup` `{name,email,password}`
- `POST /api/auth/login` `{email,password}`
- `GET /api/matches`
- `GET /api/matches/:id/balls?since=0`
- WebSocket `/ws?matchId=demo&since=0` equivalent: WebSocket connection, then `join-match` `{matchId,since}`
- `POST /api/matches/:id/predictions` `{innings,over,bucket}` (Bearer token)
- `GET /api/matches/:id/leaderboard`
- `POST /api/matches/:id/chat` `{text}` (Bearer token)
- `POST /api/matches/:id/ask` `{question}` (Bearer token)
- `POST /api/matches/:id/simulate` admin only

## Admin simulator endpoint
The automatic simulator is always running for `demo`. To manually inject a delivery, log in as the configured admin and send:
```http
POST /api/matches/demo/simulate
Authorization: Bearer <admin-token>
Content-Type: application/json

{"runs":4,"wicket":false}
```

## Important engineering notes / walkthrough
1. **Reconnect:** the browser stores its last received `seq` in React state and sends it to `join-match`. The server queries all stored balls with `seq > since`, sorts ascending, and emits them. The client deduplicates by sequence number.
2. **AI grounding:** Ask the Match constructs a compact context from persisted match and batter/ball data. The system prompt explicitly forbids unsupported claims and tells the model to abstain when facts are absent. For a stronger production guarantee, validate any numeric answer against structured query results rather than relying on prompting alone.
3. **Non-blocking commentary:** the ball is persisted and broadcast first. Commentary generation runs asynchronously; a separate `commentary` event updates the feed when ready.
4. **100k fans:** a single Node process and MongoDB polling will become bottlenecks. Add Redis Pub/Sub (or WebSocket Redis adapter), horizontally scaled stateless API instances, a durable event stream/queue, indexes and read replicas, CDN/static caching, and load tests. The current project is a single-instance demo, not a 100k-fan production deployment.

## Known scope limitations to address before final submission
- Configure Groq to enable actual LLM moderation and commentary. The no-key moderation fallback is only a small local blocklist and is not production-grade.
- The live WebSocket hub is currently a single-instance in-memory fan-out. Add Redis Pub/Sub before deploying multiple API instances.
- Redis multi-instance fan-out and PWA offline caching are not included in this first version.
- For strict replay-before-live ordering under concurrent writes, use a per-match sequence cursor/lock and buffer live events during replay, then flush in sequence order.
