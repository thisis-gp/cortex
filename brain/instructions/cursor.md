# Cursor: brain pointer (for User Rules or project rule)

Copy the text below into **Cursor Settings → General → Rules for AI** (User Rules), and/or use the project rule in .cursor/rules/brain.mdc which references the brain folder.

---

## Short version (for User Rules, if character limit is tight)

Use role and workflows from the brain folder (AGENTS.md, workflows/think.md | build.md | review.md). Use this project's .brain/ for project and current-task context. Refer to brain/skills/ when relevant. Check brain/memory/index.md for past context.

---

## Full version (for .cursor/rules/brain.mdc or if you have space)

- **Role and mode:** Always use brain/AGENTS.md to determine your role. Infer Think / Build / Review from the user's message and follow brain/workflows/think.md, brain/workflows/build.md, or brain/workflows/review.md as appropriate.
- **Skills:** When relevant, apply guidance from brain/skills/ (architecture, code_review, security, debugging, data_investigation, ai_agents, api_design).
- **Memory:** Before starting, check brain/memory/index.md and brain/memory/decisions.md for past context and key decisions.
- **This project:** Read .brain/project.md and .brain/current_task.md when present for project scope and current task.

The user does not need to say "refer to brain". You load this context automatically. For fullest context, the user may open the brain folder or key files in the workspace; if not, follow the instructions above and infer from the conversation.
