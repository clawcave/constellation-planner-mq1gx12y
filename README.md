# Constellation Planner

A playful task-and-habit planner where each task becomes a “star” you place on a night-sky canvas and connect into constellations that represent projects or routines. Users can drag stars, draw/erase connections, and mark stars complete to make them glow, with weekly views and simple stats (streaks, completion rate) stored in localStorage. The app is split cleanly into components: sky canvas (stars + connections), sidebar editor (create/edit tasks, tags, due dates), and analytics panel (filters, progress charts) with shadcn/ui dialogs and Tailwind styling.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
