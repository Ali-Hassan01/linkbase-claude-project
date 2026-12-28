# Linkbase data mutations

How writes work. See [data-fetching.md](./data-fetching.md) for reads, [errors-and-validation.md](./errors-and-validation.md) for the result/validation model, and [auth.md](./auth.md) for identity enforcement.

## All writes go through Server Actions

- Every write is a **Server Action**. Never write through `app/api/` Route Handlers.

## Every action follows the same order

1. **Check the session** first — resolve the signed-in user on the server; reject if unauthenticated.
2. **Validate input** with the matching Zod schema (from `src/lib/validation`).
3. **Scope the query** to the signed-in user's id (`userId`) so it can only touch that user's data.
4. **Perform the write.**
5. **Revalidate** — call `revalidatePath` or `revalidateTag` to refresh the affected views.

## Return a typed result, don't throw for expected failures

- Actions return a **typed result**: either the resulting **data** or a **validation error**.
- Do **not** throw for expected failures (validation, not-found, unauthorized) — return them in the result so the UI can render inline. Only genuinely unexpected errors throw (see [errors-and-validation.md](./errors-and-validation.md)).
