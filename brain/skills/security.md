# Skill: Security

Shared security expectations. Use when building, reviewing, or investigating anything that handles auth, user data, or external input.

## Defaults

- **Input** — Validate and sanitize all external input. Prefer allowlists; be cautious with free text that is rendered or stored.
- **Auth** — Use established mechanisms (tokens, sessions). Don't roll your own crypto for auth.
- **Secrets** — No keys or passwords in code or logs. Use env vars or a secret store; reference in docs only where to configure.
- **Data** — Least privilege: only expose or persist what's needed. Consider PII and retention.

## In review

- Look for hardcoded secrets, unchecked user input, and missing auth on sensitive paths.
- Prefer parameterized queries and safe APIs over string concatenation for DB or shell.

## Add decisions

When you adopt a pattern (e.g. "we use X for secrets"), record it in memory/decisions.md.
