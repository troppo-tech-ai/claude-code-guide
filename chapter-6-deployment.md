# Chapter 6: Deployment

*From the e-book "Build a Real App with Claude Code — From Zero to Deploy"*

---

We're almost there. In this chapter, we'll deploy our Task Tracker to Vercel — the same platform that built Next.js, and it's free for hobby projects.

---

## Why Vercel?

- Free for hobby projects
- Automatic deployments from GitHub
- Built-in support for Next.js
- Global CDN for fast loading
- One-click deployment

---

## Step 1: Push to GitHub

First, let's put our code on GitHub.

### The Prompt

```
Initialize a git repository, create a .gitignore file, and commit all our code.
```

### What to Do Manually

1. Create a new repository on GitHub (github.com/new)
2. Name it "task-tracker"
3. Run these commands:

```bash
git init
git add .
git commit -m "Initial commit: Task Tracker with Next.js, Prisma, SQLite"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/task-tracker.git
git push -u origin main
```

---

## Step 2: Deploy to Vercel

1. Go to [vercel.com](https://vercel.com) and sign up
2. Click "Add New..." → "Project"
3. Import your GitHub repository
4. Configure the project:

| Setting | Value |
|---------|-------|
| Framework Preset | Next.js |
| Build Command | `npx prisma generate && next build` |
| Output Directory | `.next` |

5. Click "Deploy"

That's it! Vercel will build and deploy your app in a few minutes.

---

## Step 3: Set Up Environment Variables

Our app uses a database. For production, we need to set up the environment variable.

### The Prompt

```
What environment variables do I need for deploying a Next.js app with Prisma SQLite to Vercel?
```

### What You Need

In your Vercel project settings, add:

| Variable | Value |
|----------|-------|
| `DATABASE_URL` | (we'll use a different approach for production) |

---

## SQLite on Vercel? Here's the Catch

SQLite doesn't work on Vercel's serverless platform — the database file would need to be stored somewhere permanent.

**Options:**

1. **Use Vercel Postgres** (recommended) — Free tier available
2. **Use Supabase** — Free tier with PostgreSQL
3. **Use a separate host** — Railway, Render, Fly.io

### Switching to Vercel Postgres

The easiest option:

```bash
npx prisma generate
```

Then in Vercel:
1. Go to Storage → Create Database → Postgres
2. Copy the connection string
3. Add as `DATABASE_URL` environment variable

Update `prisma/schema.prisma`:

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

Run migration on production:

```bash
npx prisma migrate deploy
```

---

## Custom Domain (Optional)

Want your own domain?

1. Go to Vercel Project Settings → Domains
2. Add your domain
3. Update DNS records as instructed
4. Wait for propagation (usually a few minutes)

---

## Continuous Deployment

Every time you push to GitHub, Vercel automatically rebuilds and deploys.

### The Prompt

```
I've made changes to add a new feature. How do I deploy the updates?
```

### The Process

```bash
git add .
git commit -m "Add dark mode feature"
git push origin main
```

Vercel automatically:
1. Detects the push
2. Runs the build
3. Deploys to production
4. Shows you the URL

---

## Summary

- Pushed code to GitHub
- Deployed to Vercel
- Set up environment variables
- Learned about SQLite limitations and switched to Postgres
- Set up continuous deployment
- (Optional) Added custom domain

Your app is live!

---

*Next: Chapter 7 — What's Next?*
