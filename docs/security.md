# Linkbase security

Baseline security practices. See [auth.md](./auth.md) for authn/authz and [errors-and-validation.md](./errors-and-validation.md) for input validation.

## Secrets

- Secrets live in **environment variables**, never in code or committed to the repo.
- **`.env.local` is gitignored**; **`.env.example`** is checked in as a template listing the required variable names (no real values).

## Security headers

- Set security headers in **`next.config.ts`** (the project uses TypeScript config): **CSP**, **X-Frame-Options**, and **Referrer-Policy**.

## Rate limiting

- **Rate limit sign-in attempts** and **link creation** to stop abuse (brute-force and spam).

## User-generated content

- Treat link URLs and titles as untrusted. **Escape on render** so UGC can't inject markup or scripts.
- Outbound links open with **`rel="noopener noreferrer"`** (and typically `target="_blank"`).
