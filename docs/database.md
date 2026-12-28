# Linkbase database

Data layer for Linkbase: **MongoDB** accessed through **Mongoose**. Mongoose owns the schema definitions, validation, and connection pooling.

## Connection

- A **single cached connection** is reused across Server Actions in both development and production. Never open a new connection per request — reuse the cached one so the pool isn't exhausted (and so Next.js hot-reload in dev doesn't spawn duplicate connections).
- The connection helper lives in `src/lib/db` and returns the established, cached connection.

## Models

- Models live in `src/lib/db/models`, one file per model.
- Defined with Mongoose schemas.

## Schema conventions

- **Strict mode** — reject fields not declared in the schema.
- **Timestamps** — enabled (`createdAt` / `updatedAt`).
- **Indexes** — on `userId` and `handle`.

## Access rule — always scope to the signed-in user

Every query is scoped to the signed-in user's id (`userId`). A user can only ever read or write their own data. Include the current user's id in the filter of every find/update/delete — never run an unscoped query that could reach another user's documents.
