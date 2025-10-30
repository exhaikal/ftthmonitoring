
# FTTH Monitor — Local Setup (No Docker)

## Prereqs
- Node.js 20+
- PNPM or NPM
- A PostgreSQL URL (Neon.dev or local). Example env var:
  ```bash
  export DATABASE_URL="postgresql://user:pass@localhost:5432/ftth"
  ```

## Install
```bash
pnpm i   # or npm i
```

## Database
- This project uses **Drizzle ORM** (pg) and expects the following tables: users, devices, metrics, alerts.
- We've added **ports** and **device_links** tables for topology.
- Run a migration (if you use drizzle-kit):
  ```bash
  pnpm drizzle-kit push   # or npx drizzle-kit push
  ```
  If you prefer raw SQL, run the file in `./drizzle/*_ports_links.sql` on your DB.

## Seed
```bash
pnpm tsx server/seed.ts
```
This creates an admin user (admin/password), demo devices, and basic topology links.

## Develop
```bash
pnpm dev
```
- Backend Express runs and also serves the Vite frontend.
- WebSocket endpoint: `/ws`
- REST endpoints: `/api/*`

## New Endpoints (Topology)
- `GET /api/links` — list device links
- `POST /api/links` — body: `{ fromId, toId, linkType }`
- `DELETE /api/links/:id`

## Ports Endpoints
- `GET /api/devices/:id/ports` — list ports of a device

## Map Links
- Frontend now draws **polylines** between linked devices on the Map page.
- Toggle logic can be added via a simple state, but by default links are always shown when present.
