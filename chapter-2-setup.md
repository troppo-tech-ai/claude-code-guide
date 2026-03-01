# Chapter 2: Installation & Setup

*From the e-book "Build a Real App with Claude Code — From Zero to Deploy"*

---

## Installing Claude Code

Claude Code runs in your terminal. Here's how to install it.

### macOS / Linux

Open your terminal and run:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

### Windows

Open PowerShell and run:

```powershell
irm https://claude.ai/install.ps1 | iex
```

### Verify Installation

```bash
claude --version
```

You should see something like `2.1.63 (Claude Code)`.

---

## First-Time Setup

When you first run Claude Code, you'll be prompted to log in:

```bash
claude
```

It will ask you to authenticate with your Anthropic account. If you don't have one, sign up at [anthropic.com](https://anthropic.com).

**Note:** Claude Code works with the free tier for most tasks. Heavy usage may require a paid plan.

---

## Your First Conversation

Once logged in, try this:

```bash
cd your-project-directory
claude
```

Then type:

```
Hello Can you list! the files in this directory?
```

Claude will read the directory and respond. Congratulations — you've had your first conversation with your new coding partner.

---

## Connecting to Your Editor

Claude Code works best when integrated with your code editor.

### VS Code

1. Install the Claude Code extension
2. Open the Command Palette (Cmd+Shift+P / Ctrl+Shift+P)
3. Type "Claude Code" and select "Open in New Tab"

Now you can use Claude alongside your code, with inline diffs and conversation history.

---

## The CLAUDE.md File

This is one of Claude Code's most powerful features.

`CLAUDE.md` is a markdown file in your project root that gives Claude context about your project. When Claude starts, it reads this file first.

### Example CLAUDE.md

```markdown
# My Project

A Next.js task tracker app with Prisma and SQLite.

## Tech Stack

- Next.js 14 (App Router)
- TypeScript
- Tailwind CSS
- Prisma + SQLite

## Commands

- `npm run dev` — Start development server
- `npx prisma studio` — Open database GUI
```

We'll create a detailed CLAUDE.md for our Task Tracker in the next chapter.

---

## Summary

- Installed Claude Code (terminal, CLI-based)
- Logged in with Anthropic account
- Verified it works
- Learned about CLAUDE.md

In the next chapter, we'll plan our Task Tracker project and create the specification.

---

*Next: Chapter 3 — Planning Your Project*
