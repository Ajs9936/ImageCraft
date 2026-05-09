# ImageCraft — Server

Backend for the ImageCraft application. Provides REST endpoints for user auth, image generation, and credit management.

## Prerequisites
- Node.js 16+ and npm
- MongoDB instance (local or cloud)

## Install
From the `server` folder run:

```bash
npm install
```

## Environment
Create a `.env` file in the `server` folder. Typical variables used by this project:

```
PORT=5000
MONGO_URI=mongodb://localhost:27017/imagecraft
JWT_SECRET=your_jwt_secret
# other keys (API keys, storage credentials) as needed
```

## Run (development)

```bash
# If a dev script exists (nodemon):
npm run dev

# Otherwise:
node server.js
```

## API
Routes are organized under `routes/`. Common endpoints include:
- `POST /api/users` — user registration/login endpoints (see `userRoutes.js`)
- `POST /api/images` — image generation/upload endpoints (see `imageRoutes.js`)

Adjust the endpoints and port to match your environment and the client `VITE_API_BASE_URL`.

## Notes
- Ensure `MONGO_URI` points to a running MongoDB instance before starting the server.
- Add any third-party API keys or storage credentials to `.env` (do not commit secrets).

## License
See project root for license information.
