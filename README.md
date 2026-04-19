# Bug repro: Vite virtual modules fail behind Traefik reverse proxy

This repository reproduces a bug where a TanStack Start app works directly through Vite, but fails when the same dev server is accessed through Traefik with TLS.

**Works**: `http://localhost:3000`  
**Fails**: `https://app.localhost`

## Project structure

```text
.
├── app/                  # TanStack Start app served by Vite on :3000
│   ├── package.json
│   ├── vite.config.ts
│   ├── public/
│   └── src/
│       ├── router.tsx
│       ├── routeTree.gen.ts
│       └── routes/
│           ├── __root.tsx
│           └── index.tsx
├── traefik/              # Traefik config and local certs
│   ├── certs/
│   ├── dynamic.yml
│   └── traefik.yml
├── docker-compose.yaml   # Runs Traefik on 80/443
└── README.md
```

## How it is wired

- `app/` runs the Vite dev server on `http://localhost:3000`
- `traefik/dynamic.yml` proxies `app.localhost` to `http://host.docker.internal:3000`

## The error

```text
Uncaught (in promise) TypeError: Failed to fetch dynamically imported module:
https://app.localhost/@id/virtual:tanstack-start-client-entry

The URL Vite redirects to:
https://app.localhost/@id/__x00__%23tanstack-start-plugin-adapters
```

## Setup

### Prerequisites

- Bun
- Docker
- [mkcert](https://github.com/FiloSottile/mkcert) only if you want to regenerate the local certs in `traefik/certs/`

### 1. Install app dependencies

Run this from `app/`:

```bash
bun install
```

### 2. Start the Vite app

Run this from `app/`:

```bash
bun run dev
```

The app is now available directly at:

```text
http://localhost:3000
```

### 3. Start Traefik

Run this from the repository root:

```bash
docker compose up
```

Traefik serves the proxied app at:

```text
https://app.localhost
```

## Reproduce

1. Open `http://localhost:3000` and confirm the app loads.
2. Open `https://app.localhost`.
3. Check the browser console for the virtual module fetch failure shown above.

## Optional: regenerate local certs

The repo already includes certs in `traefik/certs/`. If you need to replace them, run this from the repository root:

```bash
mkcert -install
mkcert \
  -cert-file traefik/certs/app.localhost.pem \
  -key-file traefik/certs/app.localhost-key.pem \
  app.localhost
```
