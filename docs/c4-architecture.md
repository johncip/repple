# Repple - C4 Model Architecture Diagrams

This document shows the architecture diagrams for Repple at four different levels of abstraction: System Context, Containers, Components, Code.

## Level 1: System Context

This level shows how a user interacts with Repple.

```mermaid
graph TB
    User[User]
    
    Repple[Repple Web App]
    
    User -->|Tracks workouts and views progress using| Repple
    Repple -->|Displays workout data| User
```

**Description:**
- **User**: End users who track their own workouts
- **Repple**: The workout tracking web application that provides low-friction data entry and progress tracking

---

## Level 2: Container

This diagram shows the high-level technical building blocks of Repple.

```mermaid

graph TB
  subgraph Container[**Repple Web App**]
    
    WebApp[Repple Front End<br/>Next.js<br/>React + TypeScript]
    
    API[Repple Back End<br/>Next.js API Routes<br/>RESTful API]
    
    Database[(SQL<br/>Likely Vercel Postgres)]
    
    WebApp -->|API Requests| API
    API -->|JSON Responses| WebApp
    API -->|SQL Queries via Prisma| Database
    Database -->|Query Results| API
  end
```

**Description:**
- **Web Application (Next.js)**: Frontend React application providing the user interface
- **API Layer (Next.js API Routes)**: Backend API endpoints handling business logic and data operations
- **Vercel Postgres Database**: PostgreSQL database storing workout data

---

## Level 3: Component

This diagram shows how the containers are broken down into components.

```mermaid
graph TB
    subgraph "Web Application (Next.js)"
        UI[UI Components<br/>React Components]
        Router[Routing<br/>Next.js Router]
        State[State Management<br/>React Hooks/Context]
    end
    
    subgraph "API Layer (Next.js API Routes)"
        WorkoutAPI[Workout API<br/>/api/workouts]
        ExerciseAPI[Exercise API<br/>/api/exercises]
        ProgressAPI[Progress API<br/>/api/progress]
        ExportAPI[Export API<br/>/api/export]
        PrismaClient[Prisma Client<br/>Database ORM]
    end
    
    subgraph "Database (Vercel Postgres)"
        Tables[(Database Tables<br/>Workouts, Exercises, Sets, Reps)]
    end
    
    User[User] --> UI
    UI --> Router
    UI --> State
    Router --> WorkoutAPI
    Router --> ExerciseAPI
    Router --> ProgressAPI
    Router --> ExportAPI
    
    WorkoutAPI --> PrismaClient
    ExerciseAPI --> PrismaClient
    ProgressAPI --> PrismaClient
    ExportAPI --> PrismaClient
    
    PrismaClient --> Tables
    Tables --> PrismaClient
```

**Description:**

**Web Application Components:**
- **UI Components**: React components for wizard UI, workout views, progress visualization
- **Routing**: Next.js routing for navigation between views
- **State Management**: React hooks/context for managing application state

**API Layer Components:**
- **Workout API**: Endpoints for creating, reading, updating workouts
- **Exercise API**: Endpoints for managing exercises within workouts
- **Progress API**: Endpoints for retrieving aggregated progress data
- **Export API**: Endpoints for exporting workout data
- **Prisma Client**: ORM layer for database interactions

**Database:**
- **Database Tables**: PostgreSQL tables for workouts, exercises, sets, and reps

---

## Level 4: Code

This diagram shows how components are implemented as classes/modules.

```mermaid
graph TB
    subgraph "UI Components"
        WizardForm[WizardForm Component<br/>Step-by-step workout creation]
        WorkoutList[WorkoutList Component<br/>Display past workouts]
        ProgressView[ProgressView Component<br/>Aggregated progress charts]
        ExerciseForm[ExerciseForm Component<br/>Add exercises to workout]
        SetRepForm[SetRepForm Component<br/>Add sets and reps]
    end
    
    subgraph "API Routes"
        WorkoutHandler[workoutHandler<br/>POST /api/workouts<br/>GET /api/workouts]
        ExerciseHandler[exerciseHandler<br/>POST /api/exercises<br/>GET /api/exercises]
        ProgressHandler[progressHandler<br/>GET /api/progress]
        ExportHandler[exportHandler<br/>GET /api/export]
    end
    
    subgraph "Services/Utils"
        WorkoutService[WorkoutService<br/>Business logic for workouts]
        ExerciseService[ExerciseService<br/>Business logic for exercises]
        ProgressService[ProgressService<br/>Aggregation logic]
        ExportService[ExportService<br/>Data export formatting]
    end
    
    subgraph "Data Access Layer"
        WorkoutRepository[WorkoutRepository<br/>Prisma workout queries]
        ExerciseRepository[ExerciseRepository<br/>Prisma exercise queries]
        SetRepository[SetRepository<br/>Prisma set queries]
        RepRepository[RepRepository<br/>Prisma rep queries]
    end
    
    subgraph "Database Schema"
        WorkoutModel[(Workout Model<br/>id, name, date, userId)]
        ExerciseModel[(Exercise Model<br/>id, name, workoutId)]
        SetModel[(Set Model<br/>id, exerciseId, setNumber)]
        RepModel[(Rep Model<br/>id, setId, repNumber, weight)]
    end
    
    WizardForm --> WorkoutHandler
    ExerciseForm --> ExerciseHandler
    SetRepForm --> ExerciseHandler
    WorkoutList --> WorkoutHandler
    ProgressView --> ProgressHandler
    
    WorkoutHandler --> WorkoutService
    ExerciseHandler --> ExerciseService
    ProgressHandler --> ProgressService
    ExportHandler --> ExportService
    
    WorkoutService --> WorkoutRepository
    ExerciseService --> ExerciseRepository
    ExerciseService --> SetRepository
    ExerciseService --> RepRepository
    
    WorkoutRepository --> WorkoutModel
    ExerciseRepository --> ExerciseModel
    SetRepository --> SetModel
    RepRepository --> RepModel
```

**Description:**

**UI Components:**
- **WizardForm**: Step-by-step form for creating workouts (one question at a time)
- **WorkoutList**: Component displaying past workouts
- **ProgressView**: Component showing aggregated progress data
- **ExerciseForm**: Component for adding exercises to a workout
- **SetRepForm**: Component for adding sets and reps to an exercise

**API Route Handlers:**
- **workoutHandler**: Handles HTTP requests for workout operations
- **exerciseHandler**: Handles HTTP requests for exercise operations
- **progressHandler**: Handles requests for progress/analytics data
- **exportHandler**: Handles data export requests

**Service Layer:**
- **WorkoutService**: Business logic for workout operations
- **ExerciseService**: Business logic for exercise operations
- **ProgressService**: Logic for aggregating and calculating progress metrics
- **ExportService**: Logic for formatting data for export

**Repository Layer:**
- **WorkoutRepository**: Database queries for workouts using Prisma
- **ExerciseRepository**: Database queries for exercises using Prisma
- **SetRepository**: Database queries for sets using Prisma
- **RepRepository**: Database queries for reps using Prisma

**Database Models:**
- **Workout Model**: Stores workout metadata (id, name, date, userId)
- **Exercise Model**: Stores exercise information (id, name, workoutId)
- **Set Model**: Stores set information (id, exerciseId, setNumber)
- **Rep Model**: Stores rep information (id, setId, repNumber, weight)

---

## Data Model

### Entity Relationship

```
Workout (1) ──── (many) Exercise
Exercise (1) ──── (many) Set
Set (1) ──── (many) Rep
```

### Schema Overview

**Workout**
- id (primary key)
- name/description
- date
- userId (for future multi-user support)
- createdAt, updatedAt

**Exercise**
- id (primary key)
- name
- workoutId (foreign key)
- createdAt, updatedAt

**Set**
- id (primary key)
- exerciseId (foreign key)
- setNumber (order within exercise)
- createdAt, updatedAt

**Rep**
- id (primary key)
- setId (foreign key)
- repNumber (order within set)
- weight (optional)
- createdAt, updatedAt

---

## Technology Stack Summary

- **Frontend Framework**: Next.js 14+ (React 18+, TypeScript)
- **Backend**: Next.js API Routes
- **Database**: Vercel Postgres (PostgreSQL)
- **ORM**: Prisma
- **Hosting**: Vercel (free tier)
- **Styling**: TBD (Tailwind CSS recommended for rapid development)

