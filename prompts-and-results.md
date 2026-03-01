# Claude Code Prompts & Results

> This document shows the prompts we *would* use with Claude Code, and the actual code that resulted. Use these as reference for writing effective prompts.

---

## Feature 1: Add Categories

### The Prompt

```text
Add a 'category' field to the Task model in Prisma. Categories should be: Work, Personal, Shopping, Other. Default to 'Other'. Then update the API routes and frontend to support selecting a category when creating a task and filtering tasks by category.
```

### Results

#### 1. Prisma Schema

```prisma
model Task {
  id        String   @id @default(cuid())
  title     String
  category  String   @default("Other")   // NEW
  completed Boolean  @default(false)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

#### 2. API: GET with Filter

```typescript
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const category = searchParams.get('category')

  const tasks = await prisma.task.findMany({
    where: category && category !== 'All' 
      ? { category } 
      : undefined,
    orderBy: { createdAt: 'desc' }
  })
  return NextResponse.json(tasks)
}
```

#### 3. Frontend: Category Selector & Filter

```typescript
const CATEGORIES = ['All', 'Work', 'Personal', 'Shopping', 'Other']

// Filter buttons
{CATEGORIES.map(cat => (
  <button onClick={() => setFilter(cat)}>
    {cat}
  </button>
))}

// Category badge on each task
<span className="text-sm bg-muted px-2 py-1 rounded">
  {task.category}
</span>
```

---

## Feature 2: Add Due Dates

### The Prompt

```text
Add a dueDate field to tasks. It should be optional. Update the API to accept and return the dueDate. On the frontend, add a date picker when creating a task, display the due date on each task, and highlight overdue tasks in red.
```

### Results

#### 1. Prisma Schema

```prisma
model Task {
  id        String    @id @default(cuid())
  title     String
  category  String    @default("Other")
  completed Boolean   @default(false)
  dueDate   DateTime?    // NEW: optional
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
}
```

#### 2. API: POST with Due Date

```typescript
export async function POST(request: Request) {
  const body = await request.json()
  const task = await prisma.task.create({
    data: {
      title: body.title,
      category: body.category || 'Other',
      dueDate: body.dueDate ? new Date(body.dueDate) : null,  // NEW
      completed: false
    }
  })
  return NextResponse.json(task)
}
```

#### 3. Frontend: Date Picker & Overdue Display

```typescript
// Date picker in add form
<input
  type="date"
  value={dueDate}
  onChange={(e) => setDueDate(e.target.value)}
  min={today}
/>

// Overdue check
const isOverdue = (dueDate: string | null) => {
  if (!dueDate) return false
  return new Date(dueDate) < new Date(new Date().toDateString())
}

// Overdue display with highlighting
{isOverdue(task.dueDate) && !task.completed ? (
  <span className="text-sm bg-destructive/10 text-destructive">
    {new Date(task.dueDate).toLocaleDateString()}
  </span>
) : (
  <span className="text-sm bg-muted text-muted-foreground">
    {new Date(task.dueDate).toLocaleDateString()}
  </span>
)}
```

---

## Key Prompting Lessons

1. **Be specific about requirements** — "Categories should be: Work, Personal, Shopping, Other. Default to 'Other'"

2. **Tell it what to update** — "Update the API routes and frontend"

3. **Describe the outcome** — "highlight overdue tasks in red"

4. **Mention optional vs required** — "It should be optional" for due dates

5. **Let it figure out the steps** — Don't micromanage. Give the goal, let Claude plan.

---

## Feature 3: Add Priority Levels

### The Prompt

```text
Add a priority field to tasks with values: Low, Medium, High. Default to 'Medium'. On the frontend, add a priority selector when creating a task and display priority with color-coded badges (green for Low, yellow for Medium, red for High).
```

### Results

#### 1. Prisma Schema

```prisma
model Task {
  id        String    @id @default(cuid())
  title     String
  category  String    @default("Other")
  priority  String    @default("Medium")   // NEW
  completed Boolean   @default(false)
  dueDate   DateTime?
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
}
```

#### 2. Frontend: Priority Selector

```typescript
const PRIORITIES = ['Low', 'Medium', 'High']

const PRIORITY_STYLES = {
  Low: 'bg-green-100 text-green-700',
  Medium: 'bg-yellow-100 text-yellow-700',
  High: 'bg-red-100 text-red-700',
}

// Priority dropdown in form
<select
  value={priority}
  onChange={(e) => setPriority(e.target.value)}
>
  {PRIORITIES.map(p => (
    <option key={p} value={p}>{p}</option>
  ))}
</select>

// Priority badge on task
<span className={`text-sm px-2 py-1 rounded ${PRIORITY_STYLES[task.priority]}`}>
  {task.priority}
</span>
```

---

## Feature 4: Dark Mode Toggle

### The Prompt

```text
Add a dark mode toggle to the Task Tracker. It should persist the user's preference in localStorage and also respect the system preference on first load.
```

### Results

#### 1. CSS Variables for Dark Mode

```css
/* globals.css */
:root {
  /* Light mode */
  --background: #f8fafc;
  --foreground: #0f172a;
  --card: #ffffff;
  --card-foreground: #0f172a;
  --muted: #f1f5f9;
  --border: #e2e8f0;
}

.dark {
  /* Dark mode */
  --background: #0f172a;
  --foreground: #f8fafc;
  --card: #1e293b;
  --card-foreground: #f8fafc;
  --muted: #1e293b;
  --border: #334155;
}
```

#### 2. Frontend: Dark Mode State & Toggle

```typescript
const [darkMode, setDarkMode] = useState(false)

// Load preference on mount
useEffect(() => {
  const saved = localStorage.getItem('darkMode')
  if (saved) {
    setDarkMode(saved === 'true')
  } else {
    setDarkMode(window.matchMedia('(prefers-color-scheme: dark)').matches)
  }
}, [])

// Apply dark mode
useEffect(() => {
  if (darkMode) {
    document.documentElement.classList.add('dark')
  } else {
    document.documentElement.classList.remove('dark')
  }
  localStorage.setItem('darkMode', String(darkMode))
}, [darkMode])

// Toggle button
<button onClick={() => setDarkMode(!darkMode)}>
  {darkMode ? '☀️' : '🌙'}
</button>
```

---

## Next Feature Ideas

Try these prompts with Claude Code:

1. **"Add task priorities: Low, Medium, High"** — Visual indicators (color-coded)
2. **"Add a dark mode toggle"** — Theme switching with system preference detection
3. **"Add local storage persistence"** — Save tasks to localStorage as backup
4. **"Add simple authentication"** — Basic password protection
5. **"Add task search"** — Text search across task titles

---

*Document updated: 2026-03-01*
