# ImageCraft — Client

Frontend for the ImageCraft application. Built with Vite and React.

## Prerequisites
- Node.js 16+ and npm installed

## Install
From the `client` folder run:

```bash
npm install
```

## Environment
Create a `.env` file in the `client` folder (a sample `.env` is included if present). Set the API base URL used by the frontend. Example:

```
VITE_API_BASE_URL=http://localhost:5000
```

The frontend uses Vite, so environment variables that start with `VITE_` are exposed to the client.

## Run (development)

```bash
npm run dev
```

This launches the Vite dev server and opens the app at `http://localhost:5173` (default). Adjust the port if your environment differs.

## Build (production)

```bash
npm run build
npm run preview
```

## Project structure
- `src/` — React source files
- `src/components/` — UI components
- `src/pages/` — Route pages (Home, Result, BuyCredit)
- `src/context/` — App context and state
- `public/` — Static assets

## Notes
- Point `VITE_API_BASE_URL` to your backend server (server README has backend setup).
- If you encounter CORS issues, ensure the backend allows requests from the frontend origin.

## License
See project root for license information.
