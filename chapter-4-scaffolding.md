# Chapter 4: Scaffolding the Project

*From the e-book "Build a Real App with Claude Code — From Zero to Deploy"*

---

## Creating the Next.js App

Let's start by creating our Next.js project. We'll use `create-next-app` which sets up everything for us.

### The Prompt

Here's how you'd ask Claude Code to do this:

```
Create a new Next.js 14 project with TypeScript and Tailwind CSS. Use the App Router. Include ESLint. Use npm.
```

### What Happens

Claude will run:

```bash
npx create-next-app@latest task-tracker \
  --typescript \
  --tailwind \
  --eslint \
  --app \
  --src-dir \
  --no-import-alias \
  --use-npm
```

This creates:
- A new directory `task-tracker/`
- Next.js 14 with App Router
- TypeScript configured
- Tailwind CSS set up
- ESLint for code quality

---

## Setting Up the Database

We need somewhere to store tasks. We'll use SQLite with Prisma — it's simple, requires no setup, and works great for small projects.

### The Prompt

```
Set up Prisma with SQLite. Create a Task model with fields: id (cuid), title (string), category (string, default Other), priority (string, default Medium), completed (boolean, default false), dueDate (optional DateTime), createdAt, updatedAt.
```

### What Claude Does

1. Installs Prisma: `npm install prisma @prisma/client`
2. Initializes Prisma: `npx prisma init --datasource-provider sqlite`
3. Updates `prisma/schema.prisma` with the Task model
4. Runs migration: `npx prisma migrate dev --name init`
5. Generates client: `npx prisma generate`

### The Schema

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

model Task {
  id        String    @id @default(cuid())
  title     String
  category  String    @default("Other")
  priority  String    @default("Medium")
  completed Boolean   @default(false)
  dueDate   DateTime?
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
}
```

---

## Creating the API

Now let's build the backend API to handle our tasks.

### The Prompt

```
Create API routes for the Task model:
- GET /api/tasks - list all tasks
- POST /api/tasks - create a task
- PATCH /api/tasks/[id] - update a task
- DELETE /api/tasks/[id] - delete a task
```

### The Result

Here's what gets created in `src/app/api/tasks/route.ts`:

```typescript
import { NextResponse } from 'next/server'
import { prisma } from '@/lib/prisma'

// GET /api/tasks
export async function GET() {
  const tasks = await prisma.task.findMany({
    orderBy: { createdAt: 'desc' }
  })
  return NextResponse.json(tasks)
}

// POST /api/tasks
export async function POST(request: Request) {
  const body = await request.json()
  const task = await prisma.task.create({
    data: {
      title: body.title,
      category: body.category || 'Other',
      priority: body.priority || 'Medium',
      completed: false
    }
  })
  return NextResponse.json(task)
}
```

---

## Creating the Frontend

Now the UI. We'll build a simple form and task list.

### The Prompt

```
Create a TaskTracker component in src/app/page.tsx that:
- Has a form to add new tasks with title input
- Lists all tasks with checkboxes
- Has delete buttons for each task
- Shows a count of completed vs total tasks
- Uses Tailwind CSS for styling
```

### The Result

A clean UI component with:
- Input field for new tasks
- Submit button
- Task list with checkboxes
- Delete buttons
- Progress counter

---

## Running the App

Let's see it work!

### The Prompt

```
Start the development server and tell me when it's running.
```

### Run It Yourself

```bash
cd task-tracker
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and you should see your Task Tracker!

---

## Summary

- Scaffoled Next.js 14 with TypeScript + Tailwind
- Set up Prisma + SQLite database
- Created API routes (GET, POST, PATCH, DELETE)
- Built the basic UI
- Started the development server

In the next chapter, we'll add more features: categories, priority, due dates, and dark mode.

---

*Next: Chapter 5 — Adding Features with Claude Code*
