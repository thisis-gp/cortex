# Brain — shared context for AI tools

One folder of Markdown that any AI tool (Cursor, Claude CLI, Gemini CLI, Copilot) can use. No API keys, no orchestrator. You run the tools; the brain gives them shared instructions and context.

## Layout (as of 2026)

- **AGENTS.md** — Who each AI is, Think/Build/Review modes, shared behaviour.
- **WORKFLOW.md** — High-level pipeline and where to look.
- **workflows/** — think.md, build.md, review.md (step-by-step per mode).
- **skills/** — Shared knowledge: architecture, code_review, security, debugging, data_investigation, ai_agents, api_design.
- **memory/** — index.md, decisions.md, sessions/ (past context and key decisions).
- **instructions/** — Tool-specific prompts: claude.md, gemini.md, cursor.md, copilot.md (templates for aliases and repo instructions).

## Per-project (in each repo)

- **.brain/project.md** — What this project is, stack, goals.
- **.brain/current_task.md** — What you're working on right now.
- **.cursor/rules/brain.mdc** — Tells Cursor to use this brain and .brain/.

## How tools load the brain

- **Cursor:** Project rule `.cursor/rules/brain.mdc` points at `brain/` and `.brain/`. Optionally add a short “brain pointer” in Cursor Settings → Rules for AI.
- **Claude CLI:** Alias with `--append-system-prompt-file <path-to-brain>/instructions/claude.md`. Replace `<path-to-brain>` when you move this folder (e.g. to OneDrive).
- **Gemini CLI:** Same idea: alias with system prompt file pointing at `instructions/gemini.md`.
- **Copilot:** Copy or symlink `instructions/copilot.md` into the repo as `.github/copilot-instructions.md`.

## Current location

This brain was created inside this project (`project002/brain/`) for convenience. Plan: move the whole **brain** folder to OneDrive later and update paths below.

## Moving this brain to OneDrive

1. Move the whole **brain** folder to the new location (e.g. `C:\Users\am400\OneDrive\brain`).
2. Update aliases and any hardcoded paths (e.g. in Cursor User Rules) to the new path.
3. In each project, keep **.brain/** and **.cursor/rules/brain.mdc**. This project's rule uses relative path `brain/`; once brain lives outside the repo, edit brain.mdc to point at the new absolute path (e.g. `C:\Users\am400\OneDrive\brain`).

## Windows: Claude CLI alias

In PowerShell, add to your profile (`$PROFILE`). The function must call the actual `claude.exe` via `Get-Command` to avoid calling itself:

```powershell
function claude {
    $exe = (Get-Command claude -CommandType Application -ErrorAction Stop).Source
    & $exe --append-system-prompt-file "C:\Users\am400\OneDrive\Desktop\Projects\project002\brain\instructions\claude.md" @args
}
```

After you move the brain to OneDrive, update the path inside the function to the new brain location.

## Git: what to exclude

Add these to `.gitignore` to keep personal notes and session logs out of source control:

```
.brain/
brain/memory/sessions/
```

`brain/AGENTS.md`, `brain/workflows/`, `brain/skills/`, and `brain/memory/decisions.md` are useful to commit if you want to version-control your standards across time.
