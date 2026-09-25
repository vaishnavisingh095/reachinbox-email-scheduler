# Contributing to ReachInbox Email Scheduler

## Prerequisites
- Node.js 22+
- Docker & Docker Compose (PostgreSQL, Redis, Elasticsearch)

## Local Setup
1. Install workspace dependencies:
   ```bash
   npm install
   ```
2. Start backing services:
   ```bash
   npm run infra:up
   ```
3. Configure `.env` from `.env.example` and `frontend/.env.local` from `frontend/.env.example`.
4. Run database migrations and seed data:
   ```bash
   npm run db:generate
   npm run db:migrate
   npm run db:seed
   ```
5. Start API, worker, and frontend in separate terminals:
   ```bash
   npm run dev:backend
   npm run dev:worker
   npm run dev:frontend
   ```

## Before Opening a Pull Request
- Run `npm run typecheck:backend` and `npm run typecheck:frontend`
- Run `npm run build:frontend`
- Ensure no `.env` files or secrets are staged.
