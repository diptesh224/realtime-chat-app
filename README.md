# Vedaz Chat — Real-Time Messaging App

A full-stack WhatsApp-style 1:1 real-time chat application built with **React, TypeScript, Node.js, Express, Socket.IO, and MongoDB**. Originally extracted from the open-source [Vedaz](https://vedaz.io) chat base and extended with full end-to-end **Message Reactions** (database schema, atomic updates, REST & Socket.IO APIs, optimistic UI with rollback, and integration tests).

## Key Features

- **Real-Time Messaging & Optimistic UI**
  - Instant text delivery over Socket.IO with client-generated IDs for deduplication, optimistic rendering, failure detection, and retry support.
  - Monotonic message status progression (**sending → sent → delivered → read**) synchronized across all connected devices/tabs via user rooms (`user:<id>`).
- **Live Emoji Message Reactions**
  - React with `👍`, `❤️`, `😂`, `😮`, `😢`, or `🙏` (one reaction per user per message — add, switch, or toggle off).
  - Atomic MongoDB aggregation-pipeline updates (`findOneAndUpdate`) prevent duplicate reactions under rapid concurrent clicks across tabs.
  - Real-time `reactMessage` / `messageReaction` Socket.IO events plus REST endpoints (`PUT` / `DELETE /api/messages/:messageId/reactions`).
  - Accessible React UI (`ReactionPicker` & `ReactionBadges`) with keyboard navigation (`ArrowLeft` / `ArrowRight` / `Escape`), grouped counts, active-user highlighting, and optimistic updates with rollback on error.
- **Rich Media & Conversations**
  - File attachments (images, videos, documents via file picker or clipboard paste) and in-browser voice note recording/playback.
  - Live chat inbox with newest-first sorting, unread counters, search, typing indicators, online status, day separators, and clickable links.
  - Responsive layout: split inbox + conversation view on desktop and single-pane navigation on mobile.
- **Security & Testing**
  - JWT authentication, `helmet` security headers, rate-limited auth routes, validated uploads, and strict participant ownership checks on every chat and message.
  - Integration test suite covering auth, messaging, read receipts, reaction concurrency, and access control (`server/tests`).

## Tech Stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, TanStack Query, React Router, Socket.IO Client, Radix UI, Lucide Icons
- **Backend:** Node.js (`>=20`), Express, Socket.IO, MongoDB / Mongoose, JWT (`jsonwebtoken`), `bcryptjs`, Multer
- **Testing & Tooling:** Node built-in test runner (`node --test`), `mongodb-memory-server`, GitHub Actions CI

## Quick Start

### Option 1: Zero-setup In-Memory Mode (Recommended for Demo)

Requires **Node.js 20+**. No external MongoDB installation needed — launches an in-memory MongoDB pre-seeded with demo users and conversations:

```bash
npm install
npm run dev:memory
```

Open **<http://localhost:5173>** in two browser windows (e.g. normal + incognito) and sign in with any seeded demo account (password for all: `password123`):
- `asha@example.com`
- `ben@example.com`
- `chitra@example.com`
- `dev@example.com`

### Option 2: Persistent MongoDB Setup

Start MongoDB locally (or via Docker Compose), configure environment variables, seed demo data, and launch both servers:

```bash
docker compose up -d
cp server/.env.example server/.env   # on Windows PowerShell: copy server/.env.example server/.env
npm install
npm run seed                         # optional demo data
npm run dev                          # server on :5050, client on :5173
```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev:memory` | Start server + client backed by a seeded in-memory MongoDB |
| `npm run dev` | Start server (`:5050`) + client (`:5173`) using `server/.env` |
| `npm run seed` | Seed demo users and sample conversations into MongoDB |
| `npm test` | Run server integration tests against an isolated in-memory MongoDB |
| `npm run typecheck` | Run TypeScript type checking (`tsc --noEmit`) for the client |
| `npm run build` | Build the production client bundle |

## Project Structure

```text
server/
  src/
    config/        # Environment and MongoDB connection setup
    controllers/   # REST controllers (auth, users, chats, messages)
    middleware/    # JWT auth, safe attachment uploads, error handler
    models/        # User, Chat (1:1 pairKey), and Message (+ reactions) schemas
    routes/        # Express /api routes
    services/      # Message creation, status progression, atomic reactions
    socket/        # Socket.IO handlers and user:<id> room emitter
    utils/         # DTOs, chat access guards, HTTP errors
  tests/           # Integration tests (chat-flow.test.js, reactions.test.js)
client/
  src/
    components/    # ChatList, ConversationView, MessageReactions, composer, media renderers
    context/       # AuthContext, SocketContext
    hooks/         # useChatInbox, useConversation (optimistic UI & live events)
    pages/         # Auth screens and ChatsPage
    utils/         # Message merging, linkification, formatting
docs/
  ARCHITECTURE.md  # Detailed data flow, socket events, and REST endpoint reference
```

For full API routes, socket event contracts, and data-flow diagrams, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## License & Attribution

Licensed under the [MIT License](LICENSE). Built on top of the open-source [Vedaz](https://vedaz.io) chat base, with message reactions and related integration tests implemented by Diptesh Narendra.
