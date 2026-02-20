# Workflow: Review (bug fix, code review)

Use this when the user is: fixing bugs, doing code review, or evaluating existing code/behavior.

## Steps

1. **Reproduce** — Understand the failure or review request. If it's a bug: symptoms, steps, env, logs. If it's review: scope (full PR vs specific area).
2. **Locate** — Find the relevant code or data path. Use stack traces, logs, GraphQL/Metabase if relevant (see skills/data_investigation.md).
3. **Analyze** — For bugs: root cause and why it happens. For review: correctness, security, performance, style, and alignment with project/brain standards.
4. **Propose** — Concrete fix or review comments. Prefer minimal, clear changes. Call out trade-offs if any.
5. **Summarize** — Short summary and, if useful, what to add to memory (e.g. "similar bug in X" for decisions.md or sessions).

## Skills to use when relevant

- **skills/code_review.md** — What to look for and how to comment.
- **skills/debugging.md** — Systematic debugging and logging.
- **skills/security.md** — Vulnerabilities and safe patterns.
- **skills/data_investigation.md** — Queries, schema, data flow.

## Output

- Root cause (bugs) or structured review feedback (code review).
- Concrete next steps (patch, follow-up tasks, or memory updates).
