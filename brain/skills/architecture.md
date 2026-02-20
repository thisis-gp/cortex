# Skill: Architecture

Shared principles for system design. Use when thinking or building features that touch structure, boundaries, or scale.

## Principles

- **Clear boundaries** — Services/domains own their data and expose well-defined interfaces. Avoid hidden coupling.
- **Scale for today, design for change** — Don't over-build; do keep seams so you can scale or replace parts later.
- **Data flow** — Understand read/write paths, consistency, and where the source of truth lives.
- **Failure and latency** — Consider timeouts, retries, fallbacks, and what happens when dependencies fail.

## When reviewing or designing

- Is there a single source of truth for each concept?
- Are boundaries respected (no cross-domain DB access by default)?
- Are failures and slow paths explicit and handled?

## Add project-specific notes

As you make decisions, add them to memory/decisions.md so future sessions reuse them.
