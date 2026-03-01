# Chapter 3: Planning Your Project

*From the e-book "Build a Real App with Claude Code — From Zero to Deploy"*

---

## Why Planning Matters

Before writing code, we need to know what we're building. In traditional development, this means writing specs, technical documents, and user stories.

With AI-assisted development, the planning phase becomes even more important. The better you understand what you want, the better prompts you can write.

---

## Our Project: Task Tracker

Let's build a Task Tracker — a simple app to manage daily tasks.

### Core Features

1. **Create tasks** — Add a new task with a title
2. **Mark complete** — Toggle tasks as done
3. **Delete tasks** — Remove tasks you don't need
4. **Categories** — Organize tasks (Work, Personal, Shopping, Other)
5. **Priority** — Set priority (Low, Medium, High)
6. **Due dates** — Add optional due dates
7. **Dark mode** — Toggle between light and dark themes

### Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Database:** SQLite with Prisma ORM
- **Deployment:** Vercel (free)

---

## Writing the SPEC.md

Every project should have a specification document. Create a file called `SPEC.md` in your project root:

```markdown
# Task Tracker — Specification

## Project Overview

A simple Task Tracker web application for managing daily tasks.

## Tech Stack

- Next.js 14
- TypeScript
- Tailwind CSS
- Prisma + SQLite

## Features

### Core
- Create task with title
- Toggle task completion
- Delete task

### Extended
- Categories: Work, Personal, Shopping, Other
- Priority: Low, Medium, High
- Due dates (optional)
- Dark mode

## Data Model

### Task
- id: string (cuid)
- title: string
- category: string (default: "Other")
- priority: string (default: "Medium")
- completed: boolean (default: false)
- dueDate: DateTime (optional)
- createdAt: DateTime
- updatedAt: DateTime

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/tasks | List all tasks |
| POST | /api/tasks | Create task |
| PATCH | /api/tasks/[id] | Update task |
| DELETE | /api/tasks/[id] | Delete task |

## Acceptance Criteria

- [ ] Can create a task with title
- [ ] Can toggle task completion
- [ ] Can delete a task
- [ ] Can filter by category
- [ ] Can set priority
- [ ] Can add due date
- [ ] Dark mode works and persists
```

---

## How Claude Code Helps

Once you have a spec, you can paste it directly into Claude Code:

> "Here is the specification for my Task Tracker project. Build it according to this spec."

Claude will read the spec and plan the implementation.

---

## Summary

- Defined the project: Task Tracker
- Listed features (4 core + 4 extended)
- Chose tech stack
- Wrote a SPEC.md document
- Understood how to feed the spec to Claude Code

In the next chapter, we'll scaffold the project and build the core features.

---

*Next: Chapter 4 — Scaffolding the Project*
