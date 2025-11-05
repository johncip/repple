# Repple MVP Development Plan

## Overview
Build a workout tracking web application that enables low-friction data entry through a wizard UI, allowing users to track workouts, exercises, sets, and reps. The app will be built with Next.js App Router (using mostly client components), Vercel Postgres, and Prisma ORM.

## Architecture Summary
- **Frontend**: Next.js App Router (React + TypeScript) with mostly client components
- **Backend**: Next.js API Routes
- **Database**: Vercel Postgres (PostgreSQL)
- **ORM**: Prisma
- **Hosting**: Vercel (free tier)
- **Authentication**: TBD (can start without auth for MVP)

## Core Features (MVP Scope)
1. **Add Workout** - Create a new workout
2. **Add Exercise** - Add exercises to a workout
3. **Add Sets** - Add sets to an exercise
4. **Add Reps** - Add reps to a set
5. **View Past Workouts** - Display previously created workouts
6. **Aggregated Progress View** - Show progress across past workouts
7. **Data Export** - Export workout data

## Technical Implementation

### Setup & Configuration
- Initialize Next.js project with App Router
- Set up TypeScript
- Configure Prisma with Vercel Postgres
- Set up Vercel project and database
- Configure environment variables

### Data Model
Implement Prisma schema with:
- **Workout** model (id, name, date, createdAt, updatedAt)
- **Exercise** model (id, name, workoutId, createdAt, updatedAt)
- **Set** model (id, exerciseId, setNumber, createdAt, updatedAt)
- **Rep** model (id, setId, repNumber, weight (optional), createdAt, updatedAt)

### Frontend Components
- Wizard UI component for step-by-step workout creation
- Workout list component for viewing past workouts
- Progress view component for aggregated data
- Exercise, Set, and Rep input components

### API Routes
- `/api/workouts` - POST (create), GET (list)
- `/api/exercises` - POST (create), GET (list by workout)
- `/api/progress` - GET (aggregated progress data)
- `/api/export` - GET (export workout data)

### UI/UX
- Wizard-style interface (one question at a time) for low-friction data entry
- Simple, clean design focused on ease of use
- Responsive layout

## Key Files to Create/Modify
- `prisma/schema.prisma` - Database schema
- `app/page.tsx` - Main landing page
- `app/workouts/page.tsx` - Workout list view
- `app/workouts/new/page.tsx` - Wizard flow for creating workouts
- `app/workouts/[id]/page.tsx` - Individual workout view
- `app/progress/page.tsx` - Progress view
- `app/api/workouts/route.ts` - Workout API endpoints
- `app/api/exercises/route.ts` - Exercise API endpoints
- `app/api/progress/route.ts` - Progress API endpoint
- `app/api/export/route.ts` - Export API endpoint
- `components/` - React components (wizard, forms, lists, etc.)
- `lib/prisma.ts` - Prisma client setup

## Linear Issues

The following Linear issues have been created for this plan:

1. **AGE-10**: Initialize Next.js project with App Router and TypeScript
2. **AGE-11**: Set up Vercel project and create Vercel Postgres database
3. **AGE-12**: Configure Prisma with database connection and create schema
4. **AGE-13**: Create /api/workouts route with POST and GET endpoints
5. **AGE-14**: Create /api/exercises route with POST and GET endpoints
6. **AGE-15**: Build wizard UI component for step-by-step workout creation
7. **AGE-16**: Build workout list component to display past workouts
8. **AGE-17**: Build progress view component showing aggregated data
9. **AGE-18**: Create /api/progress route for aggregated progress data
10. **AGE-19**: Create /api/export route for exporting workout data
11. **AGE-20**: Add basic styling with Tailwind CSS

## Implementation Order

1. **Setup Phase**
   - AGE-10: Initialize Next.js project
   - AGE-11: Set up Vercel and database
   - AGE-12: Configure Prisma

2. **Backend API Phase**
   - AGE-13: Create workouts API
   - AGE-14: Create exercises API
   - AGE-18: Create progress API
   - AGE-19: Create export API

3. **Frontend Phase**
   - AGE-15: Build wizard UI (depends on AGE-13, AGE-14)
   - AGE-16: Build workout list (depends on AGE-13)
   - AGE-17: Build progress view (depends on AGE-18)
   - AGE-20: Add styling

## Dependencies

- AGE-12 depends on AGE-11 (database setup)
- AGE-13, AGE-14, AGE-18, AGE-19 depend on AGE-12 (Prisma setup)
- AGE-15 depends on AGE-13 and AGE-14 (API endpoints)
- AGE-16 depends on AGE-13 (workouts API)
- AGE-17 depends on AGE-18 (progress API)
- AGE-20 can be done in parallel with frontend components

