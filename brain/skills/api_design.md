# Skill: API design

Guidelines for APIs (REST, GraphQL, or other). Use when building or reviewing endpoints and contracts.

## Consistency

- Naming: same style (e.g. camelCase or snake_case) and same semantics for similar operations.
- Errors: predictable shape (e.g. code + message); use HTTP status or GraphQL errors consistently.
- Versioning: if you version, do it explicitly (path, header, or field); avoid breaking changes without notice.

## Contracts

- Document request/response shape and errors. Prefer schema (OpenAPI, GraphQL schema) when possible.
- Consider backward compatibility: new optional fields are safer than removing or renaming.

## Security and performance

- Auth and rate limits on public or sensitive endpoints.
- Avoid N+1 in GraphQL; consider pagination and field selection for large responses.
