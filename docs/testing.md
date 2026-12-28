# Linkbase testing

How the project is tested. Two layers: Vitest unit tests and MCP-driven end-to-end QA.

## Unit tests — Vitest

- Use **Vitest** for **pure functions** and **Zod schemas**.
- Tests live **next to the file they test** as `*.test.ts`.

## End-to-end QA — Playwright MCP

- E2E QA uses **Playwright MCP**, driven by the **`run-qa-suite` skill**.
- There is **no `/e2e` folder**, **no `playwright.config.ts`**, and **no committed `.spec.ts` files** — QA is driven through MCP, not from checked-in Playwright specs.
- **Server Actions are tested through MCP-driven QA**, not mocked.

## Test database

- QA runs against a **separate test database** (`MONGODB_URI_TEST` in `.env.test`).
- **Never** run tests against the dev or prod database.

## Independence

- Every test is **independent**: no shared state, no test-order dependencies. Each test sets up and tears down what it needs.
