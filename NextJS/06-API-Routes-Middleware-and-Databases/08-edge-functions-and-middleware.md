# 6.8 Edge Functions and Middleware

> **In one line:** **Edge functions** are small server functions that run in many locations close to the user, on the limited **Edge runtime**. In Next.js 16, the default and recommended runtime is **Node.js**.

## Simple idea

A big company has one head office (a Node.js server in one region) and small kiosks in every city (the edge). A kiosk is close and opens fast, so quick jobs like checking a ticket happen there. But a kiosk has few tools, so the real work still goes to the head office.

## Key points

- **Low latency:** the code is copied to many locations, so it runs near each user.
- **Fast start:** almost no "cold start" wait, unlike a normal serverless function that must boot first.
- **Limited APIs:** only Web APIs (`fetch`, `Request`, `Response`, `URL`, `crypto`...). No file system, no native Node.js modules, no `require`, no `eval`. Some npm packages do not work.
- **No ISR** on the Edge runtime.
- Good for: small checks before a page loads (a cookie, a redirect, an A/B test). Bad for: database drivers and heavy work.
- GfG's idea: Middleware runs on the edge and guards a page with a secret.

## Node.js vs Edge runtime

| | Node.js runtime | Edge runtime |
|---|---|---|
| Default | **Yes** | No |
| APIs | All Node.js APIs and npm packages | A small set of Web APIs |
| Where it runs | your server or region | many locations near users |
| ISR, `fs`, database drivers | Yes | No |
| In Next.js 16.5 | Recommended | `export const runtime = 'edge'` is **deprecated** |

## Example: guard a page (GfG's idea, updated)

```js
// proxy.js
import { NextResponse } from 'next/server'

export function proxy(request) {
  const secret = request.nextUrl.searchParams.get('secret')
  if (secret && secret === process.env.PAGE_SECRET) {
    return NextResponse.next()
  }
  return NextResponse.redirect(new URL('/', request.url))
}

export const config = { matcher: '/protected' }
```

Output: `/protected?secret=<the right value>` shows "Secret Data". Any other visit goes back to the home page.

Fixes to GfG's code:
- GfG saves it as `pages/middleware.js` with a default export. The file must sit in the project **root** (or `src/`), next to `app/` or `pages/`.
- GfG redirects to `'http://localhost:3000/'`. Build the URL from the request instead: `new URL('/', request.url)`.
- GfG's last line, `NextResponse.next()`, has no `return`.
- GfG writes the secret in the code. Keep it in an environment variable (see [Chapter 7](../07-Authentication-and-Security/README.md)). A secret in a URL can also leak through browser history and server logs, so use this only as a demo.

**Next.js 16 note:** Proxy **always** runs on Node.js. Setting `runtime` in `proxy.js` makes the build fail. If this code really must run on the Edge, keep the old `middleware.js`, which still runs on the Edge by default but is deprecated. In pages, layouts and Route Handlers, `export const runtime = 'edge'` is deprecated: remove it and use the default Node.js runtime. With Cache Components on, the `runtime` export is not allowed at all.

## Remember for interviews

- Edge = close to users and fast to start, but limited APIs and no ISR.
- Node.js is the **default** runtime, and the one to choose in Next.js 16.
- `proxy.js` is Node.js only. Edge code before a request means keeping the deprecated `middleware.js`.
- Do not use database drivers or heavy libraries in edge code.

---

Source: [Edge Functions and Middleware in Next JS](https://www.geeksforgeeks.org/reactjs/edge-functions-and-middleware-in-next-js/)

Previous: [6.7 Middleware (Proxy in Next.js 16)](07-middleware-and-proxy.md) | [Chapter 6 home](README.md) | Next: [6.9 Connecting MongoDB](09-mongodb.md)
