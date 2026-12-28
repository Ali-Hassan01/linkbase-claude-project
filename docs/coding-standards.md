# Linkbase coding standards

Conventions for writing code in this repo. Follow them for every change.

## Language & tooling

- **TypeScript** with **strict mode** on.
- Formatted with **Prettier**.
- Linted with **ESLint** using the **Next.js config** (`eslint-config-next`). Run `npm run lint` before committing.

## Imports

Order imports in three groups:

1. External packages (e.g. `react`, `next`, `mongoose`).
2. Internal aliases (`@/lib`, `@/components`).
3. Relative imports (`./`, `../`).

## Components

- Write components as **function declarations** with **typed props**.
- **No default exports**, except for Next.js route files (e.g. `page.tsx`, `layout.tsx`) that require them.

## Async

- Use **`async`/`await`**. Never `.then()` chains.

## Errors

- Throw real **`Error`** objects (or subclasses), never strings.

## Type safety

- No **`any`**.
- No **`@ts-ignore`** without a comment explaining why it's needed.
