# Architecture

## Process layout

One Node.js process serves the static client and JSON API, owns the SQLite database, runs the demo simulator, and hosts the WebSocket hub. SQLite WAL mode keeps reads available while the simulator writes. `balls.seq` is an autoincrement primary key and therefore the durable cursor for replay.

## Live delivery and recovery

The simulator inserts a delivery before publishing it. The hub broadcasts a JSON `ball` event to every open socket subscribed to that match. On connect the server first queries `seq > since` in ascending order, sends the missed rows, then leaves the socket subscribed for live events. The browser also fetches HTTP history on startup and ignores duplicate or stale sequence numbers. The durable database is the source of truth; sockets are only the low-latency notification path.

## Scorecard

Each row records innings, over, ball, batter, bowler, runs, extras, wickets, and whether the delivery is legal. The score is derived from stored deliveries. Legal balls increment the over count; wides and other modeled extras do not. Commentary is computed from that delivery alone and written alongside it, without an external model call on the publish path.

## Predictions

The API checks the current innings and legal-ball position before inserting. A unique constraint on `(user_id, match_id, innings, over_no)` prevents duplicates even under concurrent requests. At over end, one SQL update scores all predictions: 10 for the exact bucket, 3 for an adjacent bucket, zero otherwise. Leaderboard totals are read from scored predictions.

## Auth, chat, and questions

Passwords use salted scrypt hashes and login compares hashes in constant time. Signed bearer tokens carry the user identity and role; the simulation route checks the admin role on the server. `ADMIN_EMAIL` grants admin on signup for a configured address. Chat enforces a per-user in-memory sliding window and runs moderation before persistence or broadcast. Match answers use SQL aggregates and a small set of explicit supported intents; unsupported questions receive a refusal instead of fabricated facts.

## Scaling path

At higher fan counts, put Postgres behind the API and Redis pub/sub between API instances. Each instance can subscribe to match channels and fan out events locally. Keep the sequence cursor in Postgres and replay from it after reconnect; Redis is an acceleration layer, not the replay store. Add a shared Redis-backed rate limiter for chat, and move simulation to a single elected worker so horizontally scaled APIs do not create duplicate balls. A CDN can serve static client assets.

## Demo limits

The demo uses one process, one innings state, synthetic deliveries, and a basic local chat filter. Commentary is a deterministic template rather than generated prose. A production system should use an explicit match lifecycle, transactional score snapshots, robust moderation, provider timeouts and review for model features, deployment secrets, and multi-instance load tests.
