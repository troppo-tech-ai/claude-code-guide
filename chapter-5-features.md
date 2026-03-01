# Chapter 5: Adding Features with Claude Code

*From the e-book "Build a Real App with Claude Code — From Zero to Deploy"*

---

This is where Claude Code really shines. Instead of manually adding features one by one, we can describe what we want and let Claude do the heavy lifting.

In this chapter, we'll add four features to our Task Tracker:
1. Categories
2. Priority
3. Due dates
4. Dark mode

---

## Feature 1: Categories

Let's add the ability to categorize tasks.

### The Prompt

```text
Add a 'category' field to the Task model in Prisma. Categories should be: Work, Personal, Shopping, Other. Default to 'Other'. Then update the API routes and frontend to support selecting a category when creating a task and filtering tasks by category.
```

### What Claude Does

1. Updates `prisma/schema.prisma` — adds `category` field
2. Runs migration — `npx prisma migrate dev --name add_category`
3. Updates API — modifies POST to accept category, GET to filter
4. Updates frontend — adds category dropdown and filter buttons

### Result

```typescript
// Frontend: Category selector
const CATEGORIES = ['All', 'Work', 'Personal', 'Shopping', 'Other']

<select value={category} onChange={(e) => setCategory(e.target.value)}>
  {CATEGORIES.filter(c => c !== 'All').map(cat => (
    <option key={cat} value={cat}>{cat}</option>
  ))}
</select>

// Filter buttons
{CATEGORIES.map(cat => (
  <button onClick={() => setFilter(cat)}>{cat}</button>
))}
```

---

## Feature 2: Priority

Now let's add priority levels.

### The Prompt

```text
Add a priority field to tasks with values: Low, Medium, High. Default to 'Medium'. On the frontend, add a priority selector when creating a task and display priority with color-coded badges (green for Low, yellow for Medium, red for High).
```

### What Claude Does

1. Updates schema — adds `priority` field
2. Runs migration
3. Updates API to accept priority
4. Adds dropdown and color-coded badges

### Result

```typescript
const PRIORITY_STYLES = {
  Low: 'bg-green-100 text-green-700',
  Medium: 'bg-yellow-100 text-yellow-700',
  High: 'bg-red-100 text-red-700',
}

<span className={`text-sm px-2 py-1 rounded ${PRIORITY_STYLES[task.priority]}`}>
  {task.priority}
</span>
```

---

## Feature 3: Due Dates

Let's add deadlines.

### The Prompt

```text
Add a dueDate field to tasks. It should be optional. Update the API to accept and return the dueDate. On the frontend, add a date picker when creating a task, display the due date on each task, and highlight overdue tasks in red.
```

### What Claude Does

1. Adds `dueDate` field (optional)
2. Updates API
3. Adds date picker input
4. Adds overdue detection logic

### Result

```typescript
// Date picker
<input type="date" value={dueDate} onChange={(e) => setDueDate(e.target.value)} />

// Overdue check
const isOverdue = (dueDate: string | null) => {
  if (!dueDate) return false
  return new Date(dueDate) < new Date(new Date().toDateString())
}

// Overdue display
<span className={isOverdue(task.dueDate) ? 'text-red-600' : 'text-muted'}>
  {new Date(task.dueDate).toLocaleDateString()}
</span>
```

---

## Feature 4: Dark Mode

Finally, let's add a dark mode toggle.

### The Prompt

```text
Add a dark mode toggle to the Task Tracker. It should persist the user's preference in localStorage and also respect the system preference on first load.
```

### What Claude Does

1. Adds dark mode CSS variables
2. Creates dark mode state
3. Adds localStorage persistence
4. Checks system preference
5. Adds toggle button

### Result

```typescript
const [darkMode, setDarkMode] = useState(false)

useEffect(() => {
  const saved = localStorage.getItem('darkMode')
  if (saved) {
    setDarkMode(saved === 'true')
  } else {
    setDarkMode(window.matchMedia('(prefers-color-scheme: dark)').matches)
  }
}, [])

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

## Key Lessons

1. **Be specific** — Tell Claude exactly what you want (colors, defaults, values)

2. **One feature at a time** — It's easier to manage and debug

3. **Review the changes** — Always check what Claude generated

4. **Test each feature** — Run the app and verify it works

---

## Summary

- Added categories with filter buttons
- Added priority with color-coded badges
- Added optional due dates with overdue highlighting
- Added dark mode with localStorage + system preference
- Learned how to prompt Claude Code effectively

In the next chapter, we'll deploy to Vercel.

---

*Next: Chapter 6 — Deployment*
