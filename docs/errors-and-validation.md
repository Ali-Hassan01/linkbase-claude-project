# Linkbase errors & validation

How input is validated and how errors are handled across the app.

## Validation

- All input is validated with **Zod** at the **Server Action boundary**, before touching the database.
- Shared schemas live in `src/lib/validation` and are reused wherever the same shape is validated.

## Two kinds of error, two different paths

### Expected validation errors — returned, not thrown

- When input fails validation, the Server Action **returns a typed result object** describing the failures.
- The form renders these **inline next to the relevant fields**.
- Never `throw` on validation failure — a bad input is an expected outcome, not an exception.

### Unexpected errors — thrown and caught

- Genuinely unexpected failures are **thrown**, caught by the **nearest `error.tsx`** boundary, and **logged with enough context to debug** (action, user id, inputs where safe).

## Never leak internals to the client

- Do not expose raw error messages or stack traces to the client. The user sees a safe, generic message; full detail stays in the server logs.
