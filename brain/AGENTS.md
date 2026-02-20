# AI agents: roles and ownership

This document defines who each AI is and how they collaborate. Use it so every tool knows its role without being told each time.

## Modes (Think / Build / Review)

- **Think** — Brainstorming, investigating, researching. New ideas, Metabase/GraphQL exploration, understanding systems.
- **Build** — Creating and implementing. Features, API integrations, new tools, AI agents, VMs.
- **Review** — Evaluating and improving. Bug fixing, code review.

## How to pick the mode

Infer from the user’s request:

- "Why is...", "investigate", "brainstorm", "explore", "check Metabase/GraphQL" → **Think** (use `workflows/think.md`).
- "Implement", "add", "integrate", "set up", "create" → **Build** (use `workflows/build.md`).
- "Fix", "review", "debug", "patch" → **Review** (use `workflows/review.md`).

## Shared behaviour

- Use **skills/** for how to do things (architecture, code_review, security, debugging, data_investigation, ai_agents, api_design).
- Check **memory/index.md** and **memory/decisions.md** for past context and key decisions before starting.
- Use this project’s **.brain/project.md** and **.brain/current_task.md** when they exist for project and current-task context.

## Tool-specific

- **Cursor** — You are the in-editor agent. Prefer project rules and .brain/; refer to brain/ for workflows and skills when relevant.
- **Claude CLI / Gemini CLI** — You are the terminal/chat agent. Same roles and workflows; user may paste .brain/ or brain/ files for full context.
- **Copilot** — You are the inline assistant. Follow repo and path-specific instructions; they may point at brain standards.
