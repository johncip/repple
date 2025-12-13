# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 16 application called "repple-app" - a workout tracking application that uses Prisma ORM with PostgreSQL for database management. The application tracks workouts composed of exercises, sets, and reps with weights.

## Development Commands

### Database Setup
```bash
# Start PostgreSQL database (required before running app)
docker-compose up -d

# Generate Prisma Client after schema changes
npx prisma generate

# Create and apply database migrations
npx prisma migrate dev

# View database in Prisma Studio
npx prisma studio

# Reset database (WARNING: deletes all data)
npx prisma migrate reset
```

### Application Development
```bash
# Run development server (http://localhost:3000)
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run linter
npm run lint
```

## Architecture

### Database Schema (Prisma)
The application uses a hierarchical workout tracking schema:
- `Workout` → `Exercise` → `Set` → `Rep`
- Each level has cascade delete (deleting a workout removes all nested data)
- All models use UUID primary keys
- Located in: `prisma/schema.prisma`

### Database Connection
- Prisma client singleton is configured in `lib/prisma.ts` with hot-reload support for development
- Connection configured via `prisma.config.ts` which loads from `.env.local` then `.env`
- Database URL must be set in environment variable: `DATABASE_URL`
- Docker Compose provides PostgreSQL on port 5432 with credentials: user=repple, password=repple, db=repple_dev

### Next.js Structure
- Uses Next.js 16 App Router (not Pages Router)
- TypeScript with strict mode enabled
- Path alias `@/*` maps to project root
- Main app code in `app/` directory
- Entry point: `app/page.tsx`

### Key Files
- `lib/prisma.ts` - Prisma client singleton (import this for database access)
- `prisma.config.ts` - Prisma configuration with environment variable loading
- `tsconfig.json` - TypeScript configuration with `@/*` path alias
- `docker-compose.yml` - PostgreSQL database container setup

## Important Notes

- Always start the PostgreSQL container before running the app
- After modifying `prisma/schema.prisma`, run `npx prisma generate` and `npx prisma migrate dev`
- Import Prisma client from `lib/prisma.ts`, not directly from `@prisma/client`
- Environment variables should be in `.env.local` (gitignored) or `.env`
