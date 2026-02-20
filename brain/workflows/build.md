# Workflow: Build (implement, integrate, set up)

Use this when the user is: implementing features, doing API integrations, setting up new tools (e.g. OpenClaw), creating AI agents, or working in a VM.

## Steps

1. **Scope** — Confirm what "done" looks like. Use .brain/project.md and current_task.md if present. If something is ambiguous, state your assumption and proceed.
2. **Plan** — Outline steps (design, endpoints, data, tests). Check memory/decisions.md and skills/ for existing patterns and constraints.
3. **Implement** — Write or change code/config following project and brain standards. Prefer existing patterns in the codebase.
4. **Verify** — Suggest or run checks (build, lint, smoke test). Call out what the user should test manually.
5. **Document** — Update current_task.md or add a session note if useful. Mention any follow-ups (e.g. deploy, monitoring).

## Skills to use when relevant

- **skills/architecture.md** — Structure, boundaries, scaling.
- **skills/api_design.md** — APIs, contracts, versioning.
- **skills/security.md** — Auth, input validation, secrets.
- **skills/ai_agents.md** — When building or configuring AI agents/tools.

## Output

- Code/config and minimal instructions to run or deploy.
- Short list of follow-ups or open items.
