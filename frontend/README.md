# School Clinic System — Frontend

The frontend is the web application for the School Clinic System. It is built
with React, TypeScript, and Vite, and communicates with the backend through the
`/api` path.

## Repository layout

The frontend is included in the main School Clinic System repository under
`frontend/`. Clone the project from its root and follow the setup guide in the
root [`README.md`](../README.md). There are no submodules to initialize.

## Requirements

- Node.js 22 or newer and npm
- The School Clinic backend running locally for login and application data

Follow the backend's [`README.md`](../backend/README.md) to connect MongoDB,
configure the backend, and create the initial administrator account.

## Install and start the frontend

From the frontend directory, install the locked dependencies:

```bash
npm ci
```

Start the Vite development server:

```bash
npm run dev
```

Open <http://localhost:5173>. During local development, Vite forwards requests
to `/api` to the backend at `http://127.0.0.1:5000`; no frontend environment
file is needed for the default setup.

### Start the complete system locally

Configure and start the backend in one terminal, then start this frontend in a
second terminal from the project root:

```bash
cd frontend
npm ci
npm run dev
```

See the root [`README.md`](../README.md) for the full two-terminal setup.

## Configuration

Local development uses the `/api` route and the proxy in `vite.config.ts`. If
the backend listens on a port other than 5000, update that proxy target to
match.

For the Vercel deployment, the API proxy in `api/proxy.ts` requires these
environment variables:

| Variable | Vercel environment | Purpose |
| --- | --- | --- |
| `LOGIN_PROXY_SECRET` | All Environments | Private random secret shared with the backend's `LOGIN_PROXY_SECRET`. Keep it server-side; never expose it through a `VITE_*` variable. |
| `BACKEND_API_URL` | All Environments | Backend API base URL ending in `/api`, such as `https://api.example.com/api`. Read by the server-side proxy in `api/proxy.ts`. |
| `VITE_API_URL` | Production and Preview | Optional frontend API base URL, expected to end in `/api`. It is declared in `src/vite-env.d.ts`, but the current app code does not read it; requests use the relative `/api` path and the Vercel proxy instead. |

Set these in the Vercel project settings. `VITE_API_URL` is exposed to browser
builds when used, so never put secrets in it. The proxy secret must stay
server-side and must never be committed. Add the deployed frontend URL to the
backend's `CLIENT_ORIGIN` setting. See the backend README for production
requirements.

## Available commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local Vite development server |
| `npm run build` | Type-check and create the production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
| `npm test` | Run the frontend test suite once |

## Troubleshooting

- **The page loads, but login or data requests fail:** make sure the backend
  is running at `http://127.0.0.1:5000` and its `.env` has
  `CLIENT_ORIGIN=http://localhost:5173`.
- **The API proxy returns an error:** check the backend port in
  `vite.config.ts`, then restart the frontend development server.
- **A Vercel deployment cannot reach the API:** verify `BACKEND_API_URL`, the
  matching `LOGIN_PROXY_SECRET` on both services, and the backend's
  `CLIENT_ORIGIN` setting.
- **Dependencies do not install:** confirm that Node.js 22 or newer is active,
  then run `npm ci` again from the frontend directory.
