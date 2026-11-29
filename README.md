# QR Inn — Guest Menu

The guest-facing app of **QR Inn**, a hotel management system built around QR codes. A guest
scans the QR code in their room and this mobile-first web app opens: they browse the hotel's
menu and order food and drinks to the room.

Part of the QR Inn system:
[`hotel-backend`](https://github.com/aligulmaliyev/hotel-backend) (API) ·
[`hotel-fe`](https://github.com/aligulmaliyev/hotel-fe) (hotel panel) ·
**`menu-fe`** (guest menu) ·
[`admin-fe`](https://github.com/aligulmaliyev/admin-fe) (platform admin).

## Features

- **Room-aware** – opened from a room QR code (`?id=<qr-code-id>`), so orders go to the right room.
- **Menu** – categories and products with images and prices.
- **Cart and ordering** – add items and send the order to hotel staff.
- **Services and feedback** – screens for requesting hotel services and rating the stay (UI only;
  not yet connected to the API).
- Mobile-first layout.

The interface is in Azerbaijani.

## Tech stack

- React 19, TypeScript, Vite
- Tailwind CSS 4 and [shadcn/ui](https://ui.shadcn.com/) components
- React Router 7, Zustand, React Hook Form + Zod, Axios

## Getting started

Requirements: Node.js 20+, Yarn 1, and a running [`hotel-backend`](https://github.com/aligulmaliyev/hotel-backend)
(its `docker compose up` starts the API on port 8080).

```bash
cp .env.example .env
yarn install
yarn dev          # http://localhost:3002
```

Open the app through a room's QR code from the hotel panel, or directly at
`http://localhost:3002/?id=<qr-code-id>`.

| Variable | Description |
|----------|-------------|
| `VITE_BASE_URL` | Base URL of the API, e.g. `http://localhost:8080/v1/api` |

### Production build

```bash
yarn build        # outputs dist/
docker build -t qr-inn-menu-fe .    # serves dist/ with nginx on port 80
```

`VITE_*` variables are read at build time, so set them before `yarn build`.

## Scripts

| Command | Description |
|---------|-------------|
| `yarn dev` | Development server |
| `yarn build` | Type-check and build to `dist/` |
| `yarn lint` | ESLint |
| `yarn preview` | Serve the production build locally |

## License

[MIT](LICENSE)
