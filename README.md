# Krikbuzz Live

A mobile-first, always-live cricket match centre. The `demo` match is driven by a server-side simulator; deliveries are stored with monotonic sequence numbers and sent to connected clients over WebSockets.

## Run locally

Requires Node.js 20 or newer.

```sh
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000). The simulator publishes a delivery every two seconds. SQLite data is stored in `data/krikbuzz.sqlite` and survives restarts. Set `JWT_SECRET` to a private random value before deploying. Set `ADMIN_EMAIL` before the first signup to grant that exact email the admin role. The simulator runs independently; the admin-only simulate endpoint is available at `POST /api/matches/demo/simulate`.

## API

- `GET /api/health`
- `POST /api/auth/signup` `{email,password,name}`; `POST /api/auth/login` `{email,password}`
- `GET /api/matches`; `GET /api/matches/:id/balls?since=0`
- `GET /api/matches/:id/leaderboard`; `POST /api/matches/:id/predictions` `{innings,over,bucket}`
- `GET /api/matches/:id/chat`; `POST /api/matches/:id/chat` `{text}`
- `POST /api/matches/:id/ask` `{question}`
- `POST /api/matches/:id/simulate` (admin bearer token)
- WebSocket `/ws?matchId=demo&since=0`; each delivery is `{type:"ball",seq,ball,score}`

All protected calls use `Authorization: Bearer <token>`. Prediction `over` is one-based and bucket is `0-5`, `6-10`, or `11+`.

## Notes

Match commentary is deterministic and derived only from each delivery. “Ask the match” answers from SQL aggregates over stored balls and declines unsupported questions. Chat uses a lightweight built-in abusive-language filter and enforces five messages per user per ten-second window. Replace these local demo components with an external moderation model and an LLM if you want model-generated commentary, richer natural-language answers, and stronger moderation.
