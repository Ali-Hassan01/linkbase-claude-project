# Linkbase routing

How routes are organized under the App Router. See [auth.md](./auth.md) for how protection is enforced.

## Public routes

- `/` — landing page.
- `/user/[handle]` — public profile, open to everyone.

## Authenticated routes

- Live under a **`(dashboard)` route group**, covering the dashboard, add-links, and other signed-in screens.
- Protected by **middleware** that redirects unauthenticated users to sign-in.

## Auth routes

- Sit under an **`(auth)` route group** (sign-in and related screens).

## Per-route files

Each route owns its own `layout.tsx`, `loading.tsx`, and `error.tsx` where needed, rather than sharing one global set.

## Route Handlers vs Server Actions

- **Route Handlers in `app/api/`** are reserved for **webhooks and third-party callbacks only**.
- **Everything else goes through Server Actions** — do not add API routes for internal reads/writes.
