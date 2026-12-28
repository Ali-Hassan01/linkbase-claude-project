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

- `docs/design-system.md` — design foundations (color, type, spacing, radius, shadows, breakpoints, motion) and the Tailwind 4 theme setup for Linkbase. Read before styling any screen or defining tokens.
- `docs/ui.md` — components and layouts built on the design system (currently a placeholder/empty). Read before building or changing UI components.
