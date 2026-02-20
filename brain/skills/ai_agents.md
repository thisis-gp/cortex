# Skill: AI agents and tools

When building or configuring AI agents, CLI tools (e.g. OpenClaw), or agent-like workflows.

## Design

- **Clear role** — Each agent has a defined scope and output. Document in AGENTS.md or project docs.
- **Context** — Agents need the right files or instructions; prefer a small "brain" or rules over one giant prompt.
- **Orchestration** — You can be the orchestrator (you run the next step and pass context). No need for a heavy framework unless you want automation.

## Setup

- Prefer markdown and files over code wrappers when possible (readable, tool-agnostic).
- Keep instructions in version-controlled files (e.g. brain/, .cursor/rules/) so they improve over time.
- When adding a new "agent", add a markdown file or rule, not necessarily a new class or service.

## Reference

- This brain is an example: shared markdown, per-project .brain/, tools load via rules or system prompts.
