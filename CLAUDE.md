# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Next.js 16 — read the bundled docs before writing code

The app uses **Next.js 16.5.3**, which has breaking changes versus most training data (APIs, conventions, and file structure differ). Before writing or changing app code, consult the version-exact docs shipped in `node_modules/next/dist/docs/` (e.g. `app/getting-started/`, `app/api-reference/`). This matters most for App Router APIs, caching, and the experimental features enabled below. Honor any deprecation/upgrade reminders emitted during `next dev`/`next build`.

`AGENTS.md` is generated and re-added by `next dev` (see `node_modules/next/dist/server/lib/generate-agent-files.js`). Don't fight it in diffs — commit it alongside your work to keep the tree clean.

## Project status

This repo (`linkbase`) is currently the unmodified `create-next-app` scaffold — the linktree feature is not yet built. Source lives under `src/app/`.

## Commands

- `npm run dev` — dev server (Turbopack) at http://localhost:3000
- `npm run build` — production build
- `npm run start` — serve the production build
- `npm run lint` — ESLint (flat config, `eslint-config-next` core-web-vitals + typescript)

No test runner is configured.

## Architecture

- **App Router** under `src/app/` (`layout.tsx` is the root layout, `page.tsx` the home route). Server Components by default.
- **Tailwind CSS v4**, configured entirely in `src/app/globals.css` via `@import "tailwindcss"` and `@theme inline` — there is **no `tailwind.config.*` file**. Theme tokens (`--background`, `--foreground`, Geist fonts) and dark mode (via `prefers-color-scheme`) are defined there.
- **Path alias**: `@/*` → `src/*`.
- **Experimental features enabled** in `next.config.ts` — be aware these change runtime/build behavior; check the bundled docs when touching affected code:
  - `reactCompiler` (React 19 compiler; also wired via `babel-plugin-react-compiler`)
  - `cacheComponents`
  - `partialPrefetching`
  - Turbopack rule routing `*.css` through `@tailwindcss/turbopack`

## Doc convention

Whenever you create a new file in `docs/`, add a bullet for it under **Project docs** below: one line on what it covers and when to read it. Keep that list in sync with the folder.

### Project docs

- `docs/architecture.md` — code organization and conventions: App Router rendering model (Server Components default), `src/lib` / `src/components` layout, and file/component/Server Action naming rules. Read before adding files or deciding where code goes.
- `docs/database.md` — data layer: MongoDB + Mongoose, the single cached connection in `src/lib/db`, models in `src/lib/db/models`, schema conventions (strict mode, timestamps, `userId`/`handle` indexes), and the rule that every query is scoped to the signed-in user's id. Read before writing models or queries.
- `docs/auth.md` — authentication/authorization: NextAuth, middleware-protected `app/(dashboard)/*` routes, the public `/user/[handle]` profile, and enforcing user identity in every Server Action and via `userId` ownership checks. Read before touching auth, protected routes, or write paths.
- `docs/coding-standards.md` — TypeScript (strict), Prettier + ESLint (Next.js config), import ordering, component/export rules, async/await, Error objects, and `any`/`@ts-ignore` bans. Read before writing or reviewing code.
- `docs/routing.md` — route map: public `/` and `/user/[handle]`, the `(dashboard)` and `(auth)` route groups, per-route `layout`/`loading`/`error` files, and the rule that `app/api/` Route Handlers are only for webhooks/callbacks (everything else uses Server Actions). Read before adding routes or API handlers.
- `docs/errors-and-validation.md` — Zod validation at the Server Action boundary (shared schemas in `src/lib/validation`), returning typed validation results for inline field errors vs. throwing unexpected errors to the nearest `error.tsx`, and never leaking raw messages/stack traces to the client. Read before writing Server Actions or form handling.
- `docs/data-fetching.md` — reads happen in Server Components querying the DB directly (no fetch to internal API routes), scoped by `userId`/`handle`, cached with tags for `revalidateTag`, and Client Components receive data as props rather than querying. Read before writing read paths or components that display data.
- `docs/data-mutations.md` — all writes go through Server Actions (never API routes), each following the order check session → validate with Zod → scope to `userId` → write → `revalidatePath`/`revalidateTag`, and returning a typed result (data or validation error) rather than throwing for expected failures. Read before writing any mutation.
- `docs/security.md` — secrets in env vars (`.env.local` gitignored, `.env.example` checked in), security headers (CSP, X-Frame-Options, Referrer-Policy) in `next.config.ts`, rate limiting sign-in and link creation, escaping user-generated content on render, and `rel="noopener noreferrer"` on outbound links. Read before handling secrets, headers, or UGC.
- `docs/git-conventions.md` — Conventional Commits (feat/fix/docs/refactor/test/chore, imperative subject), `type/feature` branch naming, and merging via pull request with required human review (never commit straight to `main`). Read before committing, branching, or opening a PR.
- `docs/testing.md` — Vitest unit tests (pure functions, Zod schemas) as `*.test.ts` next to the file; end-to-end QA via Playwright MCP driven by the `run-qa-suite` skill (no `/e2e` folder, `playwright.config.ts`, or committed `.spec.ts`); QA runs against a separate test DB (`MONGODB_URI_TEST` in `.env.test`); Server Actions tested through MCP QA, not mocked; tests are independent. Read before writing tests.
- `docs/design-system.md` — design foundations (color, type, spacing, radius, shadows, breakpoints, motion) and the Tailwind 4 theme setup for Linkbase. Read before styling any screen or defining tokens.
- `docs/ui.md` — components, layout patterns, and accessibility built on the design system (shared/app/profile/marketing component specs in Tailwind 4). Read before building or changing UI components.
