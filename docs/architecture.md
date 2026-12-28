# Linkbase architecture

How the codebase is organized and the conventions to follow when adding to it.

## Rendering model

- Built on the Next.js **App Router**.
- **Server Components are the default.** Use Client Components (`"use client"`) only where interactivity is needed — state, effects, event handlers, or browser-only APIs.
- Push client boundaries as far down the tree as possible: keep pages and layouts on the server and isolate interactive pieces into small Client Components.

## Directory structure

- `src/app/` — routes, layouts, and pages (App Router).
- `src/lib/` — shared, non-UI code. Each concern gets its own folder:
  - `lib/db/` — database client.
  - `lib/auth/` — auth helpers.
  - `lib/types/` — shared TypeScript types.
- `src/components/`
  - `components/ui/` — generic UI primitives (buttons, inputs, cards) with no feature knowledge.
  - `components/[feature]/` — components specific to a feature, grouped by feature name.

## Naming conventions

- **Files:** kebab-case (e.g. `profile-card.tsx`, `use-session.ts`).
- **Components:** PascalCase (e.g. `ProfileCard`).
- **Server Actions:** verb-first (e.g. `createLink`, `updateProfile`, `deleteLink`).
