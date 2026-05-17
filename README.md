# Pairly

A swipe-based matchmaking platform — discover people, send connection requests, and chat in real time once you match.

**Live demo:** http://65.0.104.105/login

> Demo credentials:
> Email: `sachin@gmail.com`
> Password: `Sachin@123`

**Source code:**
- Frontend → [`pairly-web`](https://github.com/Shreyansh163/pairly-web)
- Backend → [`pairly-backend`](https://github.com/Shreyansh163/pairly-backend)

---

![Pairly feed](./docs/screenshots/feed.png)

## Highlights

- **Swipe-card deck** with physics-based drag, rotation, and LIKE/NOPE stamps. Right swipe = interested, left = ignore.
- **Real-time chat** between matched users — typing indicators, unread counts, per-message timestamps, message history persisted in MongoDB.
- **Full connection lifecycle** — request → accept/reject → chat. State machine across `interested`, `ignored`, `accepted`, `rejected`.
- **Live profile preview** — editing your profile updates the swipe card next to the form as you type.
- **Production deployment** — single AWS EC2 box, Nginx reverse proxy, PM2 process manager, MongoDB Atlas.

---

## Tech stack

**Frontend:** React 19, Redux Toolkit, React Router v7, Tailwind CSS v4, daisyUI, `@react-spring/web` + `@use-gesture/react` (swipe), Socket.IO client, Axios, Vite, Lucide icons.

**Backend:** Node.js, Express 5, MongoDB (Mongoose), Socket.IO, JWT auth in httpOnly cookies, bcrypt, cookie-parser, validator.

**Infrastructure:** AWS EC2 (Ubuntu), Nginx, PM2, MongoDB Atlas.

---

## Architecture

```
                ┌────────────────────────────────────────────────┐
                │              AWS EC2 instance                   │
                │                                                 │
   Browser ───► │  Nginx :80                                      │
                │   ├── /              → React build (static)     │
                │   ├── /api/*         → Node :7777 (HTTP)        │
                │   └── /socket.io/*   → Node :7777 (WebSocket)   │
                │                                                 │
                │  Node + Express + Socket.IO :7777  (PM2)        │
                └─────────────────────────┬───────────────────────┘
                                          │
                                          ▼
                                  MongoDB Atlas
```

The same Node process serves the REST API and the Socket.IO server; the auth cookie set by `/login` is reused to authenticate WebSocket handshakes, so there's a single source of truth for identity.

---

## Screenshots

| | |
|---|---|
| ![Login](./docs/screenshots/login.png) | ![Edit profile with live preview](./docs/screenshots/profile.png) |
| Split-screen login with gradient branding | Edit profile — live preview updates as you type |
| ![Connections](./docs/screenshots/connections.png) | ![Pending requests](./docs/screenshots/requests.png) |
| Your accepted connections | Pending requests with accept / reject |
| ![Messages inbox](./docs/screenshots/messages.png) | ![Chat with typing indicator](./docs/screenshots/chat.png) |
| Messages inbox with unread badges | Real-time chat with typing indicator |

---

## Features in detail

### Auth
JWT issued on login, stored in an httpOnly cookie. `userAuth` middleware verifies the token on every protected REST route, and a Socket.IO `io.use` middleware verifies the same cookie on every WebSocket connection.

### Swipe feed
- Cards rendered in a stack of three; the next two peek behind with subtle scale.
- Drag with rotation tied to horizontal delta; LIKE / NOPE stamps fade in proportionally.
- Threshold + velocity check decides commit-on-release.
- Action buttons (Heart / X) fire the same animation programmatically.
- On commit, posts `POST /request/send/:status/:userId` and removes the user from the local feed.

### Real-time chat
- Each conversation has a deterministic room id (sorted pair of user ids).
- Authorization on every event: server checks for an accepted `ConnectionRequest` between the two users before joining a room, sending, or marking read.
- Messages persisted as an embedded array on a single `Chat` document per pair.
- `lastRead: Map<userId, Date>` per chat — drives per-conversation unread counts on the Messages inbox.
- Typing indicator: debounced (1.5s idle) `typing` event broadcast to the room (excluding the sender).

### State management
Redux Toolkit slices for `user`, `feed`, `connections`, `requests`.

---

## Repository layout

This project is split across two repositories that share the same parent folder:

```
pairly/                       # umbrella (this folder, not a repo itself)
├── pairly-backend/           # Express + Socket.IO API (separate repo)
│   └── src/
│       ├── app.js
│       ├── config/database.js
│       ├── middleware/auth.js
│       ├── models/           # user, connectionRequest, chat
│       ├── routes/           # auth, profile, request, user, chat
│       └── utils/
│           ├── validator.js
│           └── socket.js     # Socket.IO server + handlers
└── pairly-web/               # React + Vite frontend (separate repo)
    └── src/
        ├── components/       # Login, Feed, UserCard, ChatWindow, Messages, …
        ├── utils/            # Redux store, slices, socket client
        └── App.jsx
```

---

## API overview

| Router       | Endpoints |
|--------------|-----------|
| `auth`       | `POST /signup`, `POST /login`, `POST /logout` |
| `profile`    | `GET /profile/view`, `PATCH /profile/edit`, `PATCH /profile/password` |
| `request`    | `POST /request/send/:status/:userId`, `POST /request/review/:status/:requestId` |
| `user`       | `GET /user/requests/received`, `GET /user/connections`, `GET /feed` |
| `chat`       | `GET /user/chats` (inbox with unread counts) |

### Socket.IO events

| Direction | Event | Payload | Purpose |
|-----------|-------|---------|---------|
| C → S | `joinChat`     | `{ targetUserId }` | Authorize + join room, return history (ack) |
| C → S | `sendMessage`  | `{ targetUserId, text }` | Persist + broadcast (ack) |
| C → S | `typing`       | `{ targetUserId, isTyping }` | Broadcast `peerTyping` to the other side |
| C → S | `markRead`     | `{ targetUserId }` | Stamp `lastRead[me]` |
| C → S | `leaveChat`    | `{ targetUserId }` | Leave the room |
| S → C | `messageReceived` | message payload | Real-time delivery |
| S → C | `peerTyping`   | `{ userId, isTyping }` | Typing indicator |

---

## Local setup

### Prerequisites
Node.js 18+, MongoDB running locally (or an Atlas connection string).

### Backend
```bash
cd pairly-backend
npm install
cp .env.example .env       # fill in values
npm run dev                # http://localhost:7777
```

### Frontend
```bash
cd pairly-web
npm install
npm run dev                # http://localhost:5173
```

Vite proxies `/api` and `/socket.io` to the backend in dev — no CORS gymnastics.

### Environment variables (`pairly-backend/.env`)
```
PORT=7777
DB_CONNECTION_STRING=mongodb://localhost:27017/pairly
JWT_SECRET=<your-secret>
```

---

## Deployment

Deployed on a single AWS EC2 instance. See [`DEPLOYMENT.md`](./DEPLOYMENT.md) for the full setup (Nginx config including WebSocket upgrade headers, PM2, security groups, deploy steps).

---

## Roadmap

- [ ] Image upload to S3 / Cloudinary (currently photo URL only)
- [ ] Email-based password reset
- [ ] Rate limiting + Helmet
- [ ] Backend test suite (Jest + supertest)
- [ ] CI/CD via GitHub Actions
- [ ] HTTPS via Certbot + custom domain
- [ ] Read receipts and "delivered" ticks on individual messages
