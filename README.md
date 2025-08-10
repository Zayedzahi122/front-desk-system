# Clinic Backend (NestJS + TypeORM + MySQL)

This is a scaffold of the backend for the Clinic Front Desk system using NestJS and TypeORM (MySQL).

## Quickstart (local with Docker Compose)

1. Copy `.env.example` to `.env` and edit if needed.
2. Start services with Docker Compose:
   ```bash
   docker compose up --build
   ```
   This will start a MySQL database and run the app (app uses `start:dev` which runs with watch).

3. Seed the database (after app built):
   ```bash
   # Option A: run seed via node (requires built JS)
   npm run build
   npm run seed

   # Option B: run seed using ts-node (dev)
   npx ts-node src/seed.ts
   ```

4. API docs are available at: `http://localhost:4000/api/docs`

## Notes

- The TypeORM `synchronize: true` is enabled for convenience in development. For production, use migrations.
- WebSockets are exposed on namespace `/realtime` (Socket.io).
- Demo admin created by seed: `admin@clinic.test` / `admin123`
