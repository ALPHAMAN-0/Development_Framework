# 6.5 NextRequest

> **In one line:** **NextRequest** is the incoming request object in Route Handlers and Proxy. It is the Web `Request` plus two helpers: **`nextUrl`** (the parsed URL) and **`cookies`**.

## Simple idea

A letter arrives at your office. The plain envelope (the Web `Request`) has everything inside, but you must open and sort it yourself. NextRequest is the same letter after a clerk has sorted it: the address, the query and the cookies each sit in their own labelled tray.

## Key points

- You do not create it. Next.js passes it as the first argument: `GET(request)` in `route.js`, `proxy(request)` in `proxy.js` (6.7).
- **`request.nextUrl`** extends the URL API: `pathname`, `searchParams`, `origin`, `basePath`, `buildId`, and `clone()` to make a copy you can change.
- **`request.cookies`**: `get(name)` returns `{ name, value }` or `undefined`, `getAll()` returns a list, `has(name)` returns true or false. `set`, `delete` and `clear` change only the request copy.
- The normal Web `Request` features still work: `request.headers.get('user-agent')`, `request.method`, `request.url`, `await request.json()`, `await request.formData()`.
- To make the **browser** store or delete a cookie, set it on the **response** (6.6).
- In JavaScript you do not need to import `NextRequest`. GfG imports it, but the import is only useful for TypeScript types.

**Next.js 16 note:** `request.ip` and `request.geo` were removed in Next.js 15. Your hosting platform gives this data in another way, for example in request headers.

## Example: in a Route Handler

```js
// app/api/hello/route.js
export async function GET(request) {
  const name = request.nextUrl.searchParams.get('name') || 'World'
  const userAgent = request.headers.get('user-agent')
  const theme = request.cookies.get('theme')?.value

  return Response.json({ message: `Hello, ${name}!`, userAgent, theme })
}
```

Output: `/api/hello?name=Geek` shows `"message":"Hello, Geek!"` and your browser's user agent.

## Example: in Proxy

GfG sends visitors of `/dashboard?name=guest` to the login page. GfG writes it in `middleware.js`. In Next.js 16, the file is `proxy.js` (6.7).

```js
// proxy.js
import { NextResponse } from 'next/server'

export function proxy(request) {
  const { pathname, searchParams } = request.nextUrl
  const name = searchParams.get('name') || 'guest'

  if (pathname === '/dashboard' && name === 'guest') {
    return NextResponse.redirect(new URL('/login', request.url))
  }
  return NextResponse.next()
}

export const config = { matcher: '/dashboard' }
```

Output: `/dashboard` (or `/dashboard?name=guest`) goes to `/login`. `/dashboard?name=riya` opens the dashboard.

GfG's matcher is `'/:path*'` (every path). A narrow matcher is better, so Proxy runs only where it is needed.

## nextUrl vs url

| | `request.url` | `request.nextUrl` |
|---|---|---|
| Type | a plain string | a URL object with Next.js extras |
| Read the query | parse it yourself | `nextUrl.searchParams.get('q')` |
| Change it | build a new URL | `const u = request.nextUrl.clone()`, then `u.pathname = '/new'` |

## Remember for interviews

- NextRequest = Web Request + `nextUrl` + `cookies`.
- Read a query string with `request.nextUrl.searchParams.get('key')`.
- Read cookies from the request. Write cookies on the response.
- `ip` and `geo` are gone since Next.js 15.

---

Source: [NextRequest in Next.js](https://www.geeksforgeeks.org/reactjs/next-js-functions-nextrequest/)

Previous: [6.4 Dynamic API Routes](04-dynamic-api-routes.md) | [Chapter 6 home](README.md) | Next: [6.6 NextResponse](06-nextresponse.md)
