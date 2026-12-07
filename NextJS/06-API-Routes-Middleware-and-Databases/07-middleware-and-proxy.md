# 6.7 Middleware (Proxy in Next.js 16)

> **In one line:** **Proxy** (called **Middleware** before Next.js 16) is one function in `proxy.js` that runs **before** a request reaches a page or route, so it can redirect, rewrite, change headers and cookies, or answer at once.

## Simple idea

A security guard stands at the door of an office building. Before you reach any office, the guard checks your badge. The guard may send you to another door, stamp your hand, or turn you away. The offices never see the visitors the guard stops.

## Key points

- **Next.js 16 note:** `middleware.js` is **deprecated** and renamed to **`proxy.js`**, and `export function middleware` becomes `export function proxy`. It works the same way. GfG still uses the old names. A codemod renames both: `npx @next/codemod@canary middleware-to-proxy .`
- Make **one** `proxy.js` in the project root (or in `src/`), next to `app/`. Export the function as `proxy` (or as the default export), plus an optional `config` with a **matcher**.
- Without a matcher, it runs on **every request**, even CSS, JavaScript and images. Narrow it.
- It can redirect, rewrite, call `next()`, set request and response headers, read and set cookies, add CORS headers, or return a `Response` directly (6.6).
- Use it for **quick** checks: is there a login cookie, which language, which A/B test. Do not run slow work like database queries in it.
- **Next.js 16 note:** GfG says Middleware runs on the Edge runtime. **Proxy always runs on the Node.js runtime**, and you cannot set `runtime` in it (6.8).

## Example: protect pages with a cookie

```js
// proxy.js
import { NextResponse } from 'next/server'

export function proxy(request) {
  const token = request.cookies.get('token')?.value
  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url))
  }
  return NextResponse.next()
}

export const config = {
  matcher: ['/dashboard/:path*', '/profile/:path*'],
}
```

Output: a visitor with no `token` cookie who opens `/dashboard/settings` lands on `/login`.

Matcher rules: `'/about/:path*'` matches `/about` and everything under it (`*` = zero or more parts). An array matches several paths. To run everywhere except API routes and static files, use `'/((?!api|_next/static|_next/image|favicon.ico).*)'`.

## Example: headers, and answering directly

```js
// proxy.js
import { NextResponse } from 'next/server'

export function proxy(request) {
  if (!request.headers.get('authorization')) {
    return Response.json({ message: 'authentication failed' }, { status: 401 })
  }
  const requestHeaders = new Headers(request.headers)
  requestHeaders.set('x-from-proxy', 'hello') // the route can read this
  const response = NextResponse.next({ request: { headers: requestHeaders } })
  response.headers.set('x-checked', 'yes') // the browser sees this
  return response
}

export const config = { matcher: '/api/:path*' }
```

GfG's last example checks a username and password from a form inside middleware. Do not do real logins in Proxy. Log users in with a Route Handler or Server Action ([Chapter 7](../07-Authentication-and-Security/README.md)), and let Proxy make only **optimistic** checks (is there a session cookie?).

**Order of work for each request:** `headers` and `redirects` from `next.config.js`, then Proxy, then `rewrites`, then the matching file route (`public/`, pages, Route Handlers).

## Remember for interviews

- Middleware = Proxy since Next.js 16: file `proxy.js` at the root, function `proxy`, optional `config.matcher`.
- It runs before the route is rendered, on every request that the matcher allows.
- Proxy runs on Node.js only. To stay on the Edge runtime, you must keep the deprecated `middleware.js`.
- Proxy is not full security: check the user again in the Route Handler, Server Action or data layer.

---

Source: [Middlewares in Next.js](https://www.geeksforgeeks.org/reactjs/middlewares-in-next-js/)

Previous: [6.6 NextResponse](06-nextresponse.md) | [Chapter 6 home](README.md) | Next: [6.8 Edge Functions and Middleware](08-edge-functions-and-middleware.md)
