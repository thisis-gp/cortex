# Skill: Debugging

Systematic approach to finding and fixing bugs. Use in Review mode when investigating failures.

## Flow

1. **Reproduce** — Same steps, env, and data if possible. If not, narrow to "when it happens" vs "when it doesn't".
2. **Isolate** — Which component or layer fails? Use logs, stack traces, and minimal repros.
3. **Hypothesize** — One or two likely causes. Check code path and data flow for each.
4. **Verify** — Log, test, or trace to confirm. Fix the root cause, not only the symptom.
5. **Sanity-check** — Could this happen elsewhere? Add a test or note if it's a class of bug.

## Helpful habits

- Add targeted logs rather than "print everything".
- Use the same tools the app uses (DB client, GraphQL, etc.) to inspect state.
- Record "what we tried" in current_task.md or a session note so the next session can continue.

## Reference

- For data/query investigation: skills/data_investigation.md.
