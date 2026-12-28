# Linkbase data fetching

How reads work. For writes see [errors-and-validation.md](./errors-and-validation.md); for scoping rules see [database.md](./database.md).

## Read in Server Components, query the DB directly

- Reads happen in **Server Components** by calling the database directly.
- **Do not `fetch` internal API routes** for reads — there's no round-trip through `app/api/`.

## Scope every query

- **Private data** — scoped to the signed-in user's id (`userId`).
- **Public profile pages** — scoped to the `handle`.

## Caching

- Cache with the Next.js fetch cache or `unstable_cache` where it helps.
- **Tag** cached reads so `revalidateTag` can clear them after a mutation.

> Note: this project runs Next.js 16 with `cacheComponents` enabled — confirm the current caching API in `node_modules/next/dist/docs/` before relying on a specific helper.

## Client Components receive data as props

- Client Components **never query the database directly**.
- They receive data as **props from a Server Component**.
