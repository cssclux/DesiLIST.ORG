# Listings Service (stub)

Purpose:
- Responsible for creating, updating, searching, and managing listings.
- Stores metadata (title, description, price, currency, location, images).
- Emits events for analytics, moderation, and search indexing.

Suggested stack:
- Language: TypeScript (Node.js) or Go
- Framework: Fastify / NestJS (TypeScript) or minimal Go HTTP
- DB: PostgreSQL
- Search indexing: OpenSearch / Elasticsearch
- Authentication: JWT via Auth service

Next work:
- Create OpenAPI spec for listings endpoints (CRUD + search).
- Add DB migrations and example schema.
- Add unit + integration tests and CI config.