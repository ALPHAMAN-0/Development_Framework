# 2.10 Redirects

> **In one line:** A **redirect** sends a user who asks for one URL to a different URL. Next.js can redirect in `next.config.js`, in server code with `redirect()`, in proxy, or in the browser with `useRouter`.

## Simple idea

A shop moves to a new street and hangs a sign on the old door: "We have moved, go to number 12". If the move is for good, it is a **permanent** redirect. If the shop is only closed for repairs, it is a **temporary** one.

## Key points

- In `next.config.js`, **`redirects()`** is an async function that returns an array of objects with **`source`** (the old path), **`destination`** (the new path) and **`permanent`**.
- `permanent: true` sends status **308**: browsers and search engines remember it. `permanent: false` sends **307**: temporary, not remembered.
- Paths can have parameters: `source: '/blog/:slug'` to `destination: '/news/:slug'`.
- **`has`** and **`missing`** add conditions on a `header`, `cookie`, `query` or `host`.
- Config redirects run first: before proxy, pages and `public/` files.
- Typical uses: a page moved, a site under maintenance, old URLs after a redesign.

## Example 1: /home to /contact

```js
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  async redirects() {
    return [
      { source: '/home', destination: '/contact', permanent: true },
    ];
  },
};

module.exports = nextConfig;
```

Output: visiting `/home` lands on `/contact` (status 308).

**Correction:** GfG defines `nextConfig` but then exports a different object (`module.exports = { redirects }`), so `reactStrictMode` is lost. Put `redirects` inside `nextConfig` and export that.

## Example 2: only for one host

```js
// inside the array returned by redirects()
{
  source: '/home',
  has: [{ type: 'host', value: 'localhost' }],
  destination: '/contact',
  permanent: false,
}
```

**Correction:** GfG writes `{ type: 'host', key: 'localhost', value: '' }`. A `host` check uses only `value` (the host name).

## Other ways to redirect

| Tool | Where | Status |
|---|---|---|
| `redirect('/login')` from `next/navigation` | Server Components, Server Actions, route handlers | 307 (303 in a Server Action) |
| `permanentRedirect('/new')` | Same places | 308 |
| `router.push('/path')` | Event handlers in Client Components (2.8) | Client-side move |
| `NextResponse.redirect(url)` | `proxy.js` (before the page runs, see 6.7) | Any |
| `notFound()` | Server code | Shows `not-found.js` (404) |

```jsx
// app/old-profile/page.js
import { redirect } from 'next/navigation';

export default function OldProfile() {
  redirect('/profile');
}
```

## GfG's 404 example

GfG makes `pages/404.js` (**Pages Router, older**) that calls `router.replace('/contact')` from `next/router`, so every unknown URL jumps to the contact page. The App Router version of a 404 page is `app/not-found.js`. Sending every 404 to another page confuses users and search engines, so a better 404 page shows a message and a `<Link>` home.

## Remember for interviews

- 307 = temporary, 308 = permanent. Next.js uses these (not 302 and 301) because they keep the request method (a POST stays a POST).
- `redirect()` works by throwing an error, so call it **outside** a `try/catch` block.
- `redirect()` is for server code. In a click handler, use `useRouter().push()`.
- Order: `next.config.js` redirects, then proxy, then rendering.

---

Source: [Next.js Redirects](https://www.geeksforgeeks.org/nextjs/next-js-redirects/)

Previous: [2.9 Getting the Current Route](09-get-current-route.md) | [Chapter 2 home](README.md) | Next: [2.11 Internationalization (i18n) Routing](11-internationalization.md)
