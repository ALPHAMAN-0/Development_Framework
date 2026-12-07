# 7.3 Environment Variables

> **In one line:** **Environment variables** are settings (API URLs, keys, database strings) kept outside your code in `.env*` files and read with **`process.env.NAME`**. Only names that start with **`NEXT_PUBLIC_`** reach the browser.

## Simple idea

A shop keeps the safe's code in the manager's drawer, not painted on the shop wall. The price list hangs in the window for everyone to see. Normal variables are the safe's code. `NEXT_PUBLIC_` variables are the price list in the window.

## Key points

- Next.js loads `.env*` files from the **project root** (never from `src/`) into `process.env`.
- **Server-only by default.** `process.env.DATABASE_URL` works in Server Components, Route Handlers, Server Actions and Proxy. In the browser it is `undefined`.
- **`NEXT_PUBLIC_`** variables are **inlined at build time**: `next build` replaces `process.env.NEXT_PUBLIC_API_URL` with its text value inside the JavaScript bundle. Anyone can read it, and a new value needs a new build.
- Never put a secret in a `NEXT_PUBLIC_` variable.
- **Never commit secrets.** Keep them in `.env.local`. The `create-next-app` template adds `.env*` files to `.gitignore`. In production, set the variables in your hosting dashboard.
- Write the full name: `process.env.NEXT_PUBLIC_X`. A dynamic lookup like `process.env[name]` is not inlined.
- One variable can use another: `TWITTER_URL=https://x.com/$TWITTER_USER`.

## Which file is used

| File | Loaded when |
|---|---|
| `.env` | always (shared defaults) |
| `.env.local` | always, except in tests. Your secrets, not committed |
| `.env.development` | `next dev` |
| `.env.production` | `next build` and `next start` |
| `.env.test` | tests (`NODE_ENV=test`) |
| `.env.development.local`, `.env.production.local` | local overrides for one mode |

**Load order** (the first place that has the variable wins): `process.env` itself, then `.env.$(NODE_ENV).local`, then `.env.local`, then `.env.$(NODE_ENV)`, then `.env`. So `.env.local` beats `.env`.

## Example

```bash
# .env.local
DATABASE_URL=postgres://user:password@localhost:5432/mydb
NEXT_PUBLIC_API_URL=https://api.example.com
```

```jsx
// app/page.js  (a Server Component)
export default function Home() {
  const hasDb = Boolean(process.env.DATABASE_URL) // read on the server only
  return <h1>API: {process.env.NEXT_PUBLIC_API_URL}, database set: {String(hasDb)}</h1>
}
```

Output: the page shows the API URL and "database set: true". The database string itself never leaves the server.

GfG prints `process.env.KEY` and `process.env.ID` (with no `NEXT_PUBLIC_`) in `app/page.js`. That works, because the page is a Server Component. But the value is then written into the HTML, so never render a secret on a page. In a Client Component (`'use client'`), only `NEXT_PUBLIC_` variables have a value.

**Next.js 16 note:** `serverRuntimeConfig` and `publicRuntimeConfig` were **removed** in Next.js 16. Use environment variables. GfG also shows the `env` key in `next.config.js`. It is a legacy option that **always** puts the value into the browser bundle, so never pass a secret through it.

## Remember for interviews

- No prefix = server only. `NEXT_PUBLIC_` = sent to the browser, fixed at build time.
- `.env.local` overrides `.env`, is skipped in tests, and is never committed.
- `.env.development` is for `next dev`. `.env.production` is for `next build` and `next start`.
- Secrets live in `.env.local` on your machine and in the host's settings in production.

---

Source: [Next.js Environment Variables](https://www.geeksforgeeks.org/nextjs/next-js-environment-variables/)

Previous: [7.2 Authentication with Auth.js (NextAuth)](02-authjs-nextauth.md) | [Chapter 7 home](README.md) | Next: [7.4 Security Headers](04-security-headers.md)
