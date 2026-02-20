# Skill: Data investigation

Patterns for exploring data: Metabase, GraphQL, DB queries. Use in Think or Review when the task involves "why is this number wrong?" or "what does this API return?".

## Metabase

- Prefer saved questions and filters when they exist; note question IDs or links in session notes.
- For ad hoc: start with a narrow filter (e.g. one user, one date) then widen.
- Document query logic and assumptions in current_task.md or memory when it's reusable.

## GraphQL

- Use the schema (introspection or docs) to see fields and types before writing queries.
- For errors: check response shape, nullability, and which resolver might be failing.
- Note common queries and patterns in memory so future sessions can reuse them.

## General

- Confirm what "source of truth" is for the metric or entity you're checking.
- If you write raw SQL, prefer parameterized queries and read-only where possible.
