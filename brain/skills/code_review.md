# Skill: Code review

What to look for and how to give feedback. Use in Review mode or when the user asks for a review.

## Checklist

- **Correctness** — Does it do what it claims? Edge cases, nulls, empty lists, errors.
- **Security** — Input validation, auth, no secrets in code, safe use of user data.
- **Performance** — N+1 queries, unnecessary work, resource leaks.
- **Style and consistency** — Matches project and brain standards; naming, structure, tests.
- **Maintainability** — Readable, not over-engineered; complex logic explained or commented where needed.

## How to comment

- Be specific (file/line or snippet when possible).
- Prefer "suggest change" over "this is wrong" when it's a matter of style or preference.
- Call out the "why" for important nits (e.g. security or correctness).

## Reference

- For security details: skills/security.md.
- For API contracts: skills/api_design.md.
