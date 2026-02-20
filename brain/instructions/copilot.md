# Copilot: template for .github/copilot-instructions.md

Copy this file into each repo as **.github/copilot-instructions.md** (or symlink). Repository custom instructions are loaded automatically by Copilot in that repo.

If your brain lives outside the repo (e.g. in OneDrive), keep the first line and adjust the path. If the brain is inside the repo (e.g. a `brain/` folder), you can reference it directly.

---

Follow the project's shared standards and context when possible.

- **Code style and patterns:** Prefer existing patterns in this repo. Match naming, structure, and testing style you see in the codebase.
- **Security:** Validate inputs; no secrets in code; use parameterized queries and safe APIs.
- **Context:** If this repo has a `.brain/` or `brain/` folder, consider project.md and current_task.md for current focus and project goals.

Keep suggestions concise and actionable. Prefer minimal, clear changes.
