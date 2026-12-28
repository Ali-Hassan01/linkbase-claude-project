# Linkbase auth

Authentication and authorization for Linkbase, handled by **NextAuth** (sign-in, sessions, and security following industry best practices).

## Route protection

- All routes under `app/(dashboard)/*` are **protected by default** and require an authenticated session.
- **Middleware enforces access** — unauthenticated requests to protected routes are redirected to sign-in.
- The public profile at `/user/[handle]` stays **open to everyone** (no session required).

## Authorization — users touch only their own data

Protecting the route is not enough; identity is enforced on every write path:

- **Server-side in every Server Action** — resolve the signed-in user from the session on the server and act only on their behalf. Never trust a user id sent from the client.
- **At the database level** — ownership checks on `userId` (see [database.md](./database.md)): every read/write is scoped so a user can only read and write their own links.

Both layers enforce the same rule, so a bypassed client or a forged request still cannot reach another user's data.
