# 6.6 NextResponse

> **In one line:** **NextResponse** extends the Web `Response` with helpers to send JSON, **redirect**, **rewrite**, continue with **`next()`**, and set **cookies** and **headers**.

## Simple idea

A traffic officer at a crossing can do four things. Wave you on (`next`). Send you down another road, so you see the new street sign (`redirect`). Quietly take you somewhere else while the street sign stays the same (`rewrite`). Or stop you and hand you a note (`json`).

## Key points

- Import it with `import { NextResponse } from 'next/server'`.
- Use it in **Route Handlers** (6.2) and in **Proxy** (6.7).
- `response.cookies.set(name, value, options)`, `get`, `getAll`, `has` and `delete` change the `Set-Cookie` header that the browser receives.
- `response.headers.set('X-Custom-Header', 'value')` adds a response header.
- URLs given to `redirect()` and `rewrite()` must be **absolute**: `new URL('/new-path', request.url)`. A bare `'/new-path'` throws an error.
- `NextResponse.next()` works **only in Proxy**. A Route Handler is the end of the line, so it must return a real response.

## The methods

| Method | What it does | Address bar |
|---|---|---|
| `NextResponse.json(data, { status })` | Sends JSON (status 200 by default) | unchanged |
| `NextResponse.redirect(url)` | Tells the browser to go to another URL (307 by default) | **changes** |
| `NextResponse.rewrite(url)` | Shows the content of another URL | **stays the same** |
| `NextResponse.next()` | Lets the request continue to the page or route | unchanged |

## Example (from GfG): redirect with a cookie and a header

```js
// proxy.js
import { NextResponse } from 'next/server'

export function proxy(request) {
  const response = NextResponse.redirect(new URL('/new-path', request.url))
  response.cookies.set('user', 'nikunj sonigara')
  response.headers.set('X-Custom-Header', 'example-value')
  return response
}

export const config = { matcher: ['/old-path'] }
```

Output: visiting `/old-path` lands on `/new-path` ("Welcome to New Path"). DevTools shows the `user` cookie and the custom header.

## Example: JSON with a status in a Route Handler

```js
// app/api/status/route.js
import { NextResponse } from 'next/server'

export async function GET() {
  return NextResponse.json({ error: 'Internal Server Error' }, { status: 500 })
}
```

The Web standard `Response.json()` works the same here. Pick `NextResponse` when you also want its `cookies` helper.

**Next.js 16 note:** GfG puts the redirect, rewrite, next and cookie examples in `middleware.js` with `export function middleware`. In Next.js 16 the file is **`proxy.js`** and the function is named `proxy` (6.7). Everything else stays the same.

## Remember for interviews

- **Redirect** changes the URL in the address bar. **Rewrite** keeps the URL and serves other content.
- `next()` means "carry on". Use it only in Proxy, never in a Route Handler.
- Set cookies on the response. Read them from the request (6.5).
- `redirect()` and `rewrite()` need absolute URLs.

---

Source: [NextResponse in Next.js](https://www.geeksforgeeks.org/reactjs/nextjs-functions-nextresponse/)

Previous: [6.5 NextRequest](05-nextrequest.md) | [Chapter 6 home](README.md) | Next: [6.7 Middleware (Proxy in Next.js 16)](07-middleware-and-proxy.md)
