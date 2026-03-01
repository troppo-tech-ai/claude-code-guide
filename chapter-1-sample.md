# Chapter 1: Why Claude Code?

*From the e-book "Build a Real App with Claude Code — From Zero to Deploy"*

---

## What is Claude Code?

Claude Code is an AI-powered coding assistant that lives in your terminal. Unlike chatbots where you paste code and get a response, Claude Code works *with* you on your actual project — reading your files, running commands, editing code, and managing git.

Think of it as a senior developer who:
- Never gets tired
- Knows your entire codebase (not just what you paste in)
- Can execute commands, not just suggest them
- Works at your prompt

It was built by Anthropic, the same people behind Claude (the AI assistant).

---

## Claude Code vs GitHub Copilot vs ChatGPT

You've probably heard of other AI coding tools. Here's the difference:

| Tool | How it works | Best for |
|---|---|---|
| **GitHub Copilot** | Autocomplete in your IDE | Quick suggestions while typing |
| **ChatGPT** | Paste code, get response | Explaining code, brainstorming |
| **Claude Code** | Terminal-based, reads your whole project | Building features end-to-end |

**The key difference:** Claude Code is *agentic*. Give it a task, and it will:
1. Read the relevant files
2. Plan an approach
3. Write the code
4. Run tests
5. Tell you what it did

Copilot suggests *lines*. Claude Code builds *features*.

---

## When to Use Each

**Use GitHub Copilot when:**
- You're deep in a file and need a quick suggestion
- You want to complete a repetitive pattern
- You're already in flow and just need a nudge

**Use ChatGPT when:**
- You need to explain existing code
- You're brainstorming architecture
- You want to learn a concept

**Use Claude Code when:**
- You're starting something new
- You need to make changes across multiple files
- You want to offload a whole task ("add user authentication")
- You're stuck on a bug and need help tracing it

---

## The AI-Assisted Development Workflow

Here's how you'll work with Claude Code throughout this guide:

1. **You plan** — Figure out what you want to build
2. **You prompt** — Tell Claude what to do in plain English
3. **Claude builds** — Reads files, writes code, runs commands
4. **You review** — Check what Claude did
5. **You refine** — Ask for tweaks or do them manually
6. **You deploy** — Ship it

You're the captain. Claude is your first mate.

---

## What We'll Build

By the end of this guide, you'll have built a **Task Tracker** application — a simple but real web app where you can:

- Create tasks
- Mark tasks complete
- Delete tasks
- See your tasks persist in a database

It sounds simple, but along the way you'll learn:
- How to scaffold a Next.js project
- How to prompt effectively
- How to handle errors (because errors will happen)
- How to connect a database
- How to deploy

Let's get started.

---

## TL;DR

- Claude Code is a terminal-based AI coding assistant
- It's agentic — give it a task, it executes it
- Different from Copilot (autocomplete) and ChatGPT (chat)
- You'll use it to build a real Task Tracker app
- You're the captain; Claude is the first mate

---

*Next: Chapter 2 — Installation & Setup*
