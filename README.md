# Private Chat — Ephemeral Real-Time Chat

[![CI](https://github.com/helmipradita/realtime_chat/actions/workflows/ci.yml/badge.svg)](https://github.com/helmipradita/realtime_chat/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](tsconfig.json)

A **private, self-destructing real-time chat** application built with **Next.js 16 (App Router)**, **React 19**, **ElysiaJS** (`@elysiajs/eden`), and **Upstash Redis / Upstash Realtime** SSE streams.

---

## Key Features

- **Ephemeral TTL Rooms:** Rooms expire automatically in Redis after a configurable TTL between `300s` (5 minutes) and `21600s` (6 hours; default `600s`).
- **Optional Password Protection:** Room creators can require a password hashed with `bcrypt` (12 salt rounds).
- **Real-Time Messaging & Self-Destruct:** Live message delivery and instant room destruction (`chat.message`, `chat.destroy`) via `@upstash/realtime` SSE.
- **Participant Cap & Token Auth:** Each room allows up to **5 concurrent participants** (`MAX_PARTICIPANTS = 5`) authenticated with per-participant `nanoid` Bearer tokens.
- **Per-IP Rate Limiting:** Fixed-window rate limits backed by Upstash Redis (`10/min` room creation, `20/min` password verification, `60/min` messaging).

---

## Architecture

```mermaid
flowchart LR
    Client["Browser (React 19 + TanStack Query + Eden Client)"]
    Next["Next.js 16 App Router"]
    API["Elysia REST API (/api/*)"]
    SSE["Upstash Realtime SSE (/api/realtime)"]
    Redis[("Upstash Redis<br/>(Room metadata, TTL, messages, rate limits)")]

    Client --> Next
    Client -->|Typed HTTP + Bearer token| API
    Client -->|SSE stream| SSE
    API --> Redis
    SSE --> Redis
```

---

## Tech Stack

- **Framework:** Next.js `16.1.1` (App Router + React Compiler), React `19.2.3`, TypeScript `5`, Tailwind CSS `4`
- **API & Client:** Elysia `1.4.19`, `@elysiajs/eden`, Zod `4`
- **State & Realtime:** `@upstash/redis`, `@upstash/realtime`, `@tanstack/react-query`
- **Security:** `bcrypt`, `nanoid`, per-IP rate limiting

---

## API Routes

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/realtime` | Cookie/Query | Upstash Realtime SSE subscription handler |
| `POST` | `/api/room/create` | Public (10/min) | Create ephemeral room (`{ ttl?, password? }`) |
| `POST` | `/api/room/verify-password` | Public (20/min) | Verify room password (`{ roomId, password }`) |
| `GET` | `/api/room/info?roomId=...` | Public | Return `{ exists, hasPassword, participantCount }` |
| `POST` | `/api/room/join` | Public | Join room (up to 5 participants), returns `token` |
| `GET` | `/api/room/ttl?roomId=...` | Public | Remaining room TTL in seconds |
| `DELETE` | `/api/room/?roomId=...` | Bearer | Emit `chat.destroy` and delete room data |
| `POST` | `/api/messages/?roomId=...` | Bearer (60/min) | Send message (`{ text }`, 1–1000 chars) |
| `GET` | `/api/messages/?roomId=...` | Bearer | Retrieve room message history |
| `POST` | `/api/license/create` | Public | Generate 30-day demo/test license key (`PRIV-*`) |
| `POST` | `/api/license/validate` | Public | Validate demo/test license key |
| `POST` | `/api/license/check-email` | Public | Check email demo license status |

---

## Environment Variables

Configure via `.env` (see [`.env.example`](.env.example)):

| Variable | Required | Description |
| :--- | :---: | :--- |
| `UPSTASH_REDIS_REST_URL` | Yes | Upstash Redis REST endpoint URL |
| `UPSTASH_REDIS_REST_TOKEN` | Yes | Upstash Redis REST API token |

---

## Quick Start

### Option 1: Local Development

```bash
git clone https://github.com/helmipradita/realtime_chat.git
cd realtime_chat

cp .env.example .env
# Fill in UPSTASH_REDIS_REST_URL and UPSTASH_REDIS_REST_TOKEN in .env

npm ci
npm run dev
# Open http://localhost:3000
```

Available npm scripts: `npm run dev`, `npm run build`, `npm run start`, `npm run lint`.

### Option 2: Docker Compose

```bash
cp .env.example .env
# Fill in Upstash credentials in .env

docker compose up -d --build
# Bound to http://127.0.0.1:3000
```

---

## License

MIT — see [LICENSE](LICENSE).
