# ImageCraft

Lightweight web app for generating images from text prompts.

## Features

- Text-to-image generation using the ClipDrop API
- User authentication with JWT
- Per-user credit balance and image generation flow
- Separate `client` (React + Vite) and `server` (Express) apps

## Repo structure

- `client/` — React frontend (Vite)
- `server/` — Express backend (MongoDB)

## Prerequisites

- Node.js (recommended v18+)
- npm or yarn
- A MongoDB connection string and ClipDrop API key

## Environment variables

Server (`server/.env`) — example:

```
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLIPDROP_API=your_clipdrop_api_key
PORT=5000
```

Client (`client/.env`) — example:

```
VITE_BACKEND_URL=http://localhost:5000
```

Note: The frontend reads the backend URL from `import.meta.env.VITE_BACKEND_URL`.

## Setup & Run

1. Install dependencies and run the client (Vite):

```bash
cd client
npm install
npm run dev
```

2. Install dependencies and run the server:

```bash
cd server
npm install
npm run dev
# If you don't have nodemon installed globally, either install it:
# npm i -D nodemon
# or run the server directly:
# node server.js
```

## Scripts (quick)

- Client: `dev` (vite), `build`, `preview`, `lint`
- Server: `dev` (nodemon server.js)

## Usage

- Register or log in via the frontend to obtain a token.
- The frontend sends the `token` header with requests to protected routes.

## Troubleshooting

- If the server fails to start, check `MONGODB_URI` and `JWT_SECRET` in `server/.env`.
- If image generation fails, ensure `CLIPDROP_API` is set and valid.

## Next steps (ideas)

- Add tests and CI
- Add deployment instructions (Heroku / Vercel / Docker)

---

If you'd like, I can also add a shorter `README` inside `client/` and `server/` with component-level details.
