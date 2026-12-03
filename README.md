# DevConnect — Frontend

React single-page application for the DevConnect developer-community platform. The Django API is maintained in the companion repository: [devconnect-backend](https://github.com/Ugo2001/devconnect-backend).

## Technology

- React 19
- Vite 7
- React Router
- Zustand
- TanStack Query
- Tailwind CSS

## Local setup

Install dependencies:

```bash
npm install
```

Copy `.env.example` to `.env` and set `VITE_API_URL` to the Django API base URL, including the `/api` suffix:

```env
VITE_API_URL=http://localhost:8000/api
```

Start the development server:

```bash
npm run dev
```

Create a production build:

```bash
npm run build
```

## Portfolio deployment on Render

Create a Static Site from this repository.

| Setting | Value |
|---|---|
| Build command | `npm install && npm run build` |
| Publish directory | `dist` |
| Environment variable | `VITE_API_URL=https://YOUR-BACKEND-HOST/api` |

Add a rewrite in the static site's Redirects/Rewrites settings: source `/*`, destination `/index.html`, action `Rewrite` (HTTP status 200). This lets client-side routes load on direct navigation and refresh.

After the frontend URL is assigned, add that exact origin to the backend's `FRONTEND_URL`, `CORS_ALLOWED_ORIGINS`, and `CSRF_TRUSTED_ORIGINS` variables.

## Demo access

The main application routes require registration or login. A public portfolio demonstration therefore needs a clearly signposted registration route or a dedicated demo account with a planned credential-reset process. Do not publish a shared account until its credentials and reset process have been deliberately configured.

The frontend stores JWT tokens in browser local storage. Use synthetic data and do not enter sensitive personal information.

## Scripts

- `npm run dev` — local development server
- `npm run build` — production build
- `npm run lint` — ESLint
- `npm run preview` — preview the production build locally
