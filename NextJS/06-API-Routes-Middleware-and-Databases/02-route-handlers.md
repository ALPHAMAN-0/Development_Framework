# 6.2 Route Handlers (route.js)

> **In one line:** A **Route Handler** is a `route.js` file inside `app/` that exports one function per HTTP method (`GET`, `POST`...) and returns a Web **`Response`**.

## Simple idea

A post office counter has one window per job: one for sending letters, one for picking up parcels. `route.js` is the counter for one address, and each exported function (`GET`, `POST`) is a window. If you ask for a window that does not exist, the clerk says "not here" (status 405).

## Key points

- Supported methods: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD` and `OPTIONS`. Any other method gets **405 Method Not Allowed**. If you skip `OPTIONS`, Next.js adds it for you.
- **First argument:** `request`, a **NextRequest** (a Web `Request` plus `nextUrl` and `cookies`, see 6.5). Read the body with `await request.json()`, `request.formData()` or `request.text()`.
- **Second argument:** a context object `{ params }`. **`params` is a Promise**, so write `const { id } = await params` (6.4).
- Return `Response.json(data)` or `NextResponse.json(data, { status })` (6.6). For HTML, XML or plain text, return `new Response(text, { headers })`.
- A `route.js` and a `page.js` **cannot sit in the same folder**, because both want to answer the same URL. `app/page.js` with `app/api/route.js` is fine.
- Route Handlers do not use layouts and are not part of client-side navigation. They only send data.
- **Not cached by default** (since Next.js 15). `POST`, `PUT`, `DELETE` and the others are never cached.

## Example: read a query string

GfG builds a form that sends a course name to `/api`.

```jsx
// app/page.js
export default function Home() {
  return (
    <form method="GET" action="/api">
      <input name="course" placeholder="Enter Course Name" />
      <button type="submit">Submit</button>
    </form>
  )
}
```

```js
// app/api/route.js
export async function GET(request) {
  const course = request.nextUrl.searchParams.get('course')
  return Response.json({ course })
}
```

Output: typing "Next.js" and submitting opens `/api?course=Next.js`, which shows `{"course":"Next.js"}`.

**Next.js 16 note:** four fixes to the GfG code:
- GfG puts the file at `app/[api]/route.js`. Square brackets make a *dynamic* segment that matches any word. Use a plain `app/api/` folder.
- GfG writes `GET(req, res)`. There is no `res` in a Route Handler. The second argument is the context with `params`.
- GfG reads `context.params.team` directly. Since Next.js 15, `params` is a Promise: `const { team } = await params`.
- GfG puts the user's text straight into an HTML response. That allows **XSS** (script injection), so return JSON, or escape the text first.

GfG also says `route.js` manages layouts and middleware. It does not: it is only an endpoint.

## Caching a GET handler

```js
// app/api/settings/route.js
export const dynamic = 'force-static' // build this GET response once, at build time

export async function GET() {
  return Response.json({ theme: 'dark' })
}
```

With **Cache Components** (on in new apps), the `dynamic` export is not allowed. There, a GET handler that reads no request data and no uncached data is prerendered by itself, and you cache data inside a helper function with `'use cache'`.

## Remember for interviews

- `route.js` is the API endpoint of the App Router. It replaces `pages/api` (6.1).
- Each method is a **named export**. A missing method gives 405.
- The request is a `NextRequest`. `params` comes in the second argument and must be awaited.
- `route.js` and `page.js` cannot share a folder.

---

Source: [Next JS File Conventions: route.js](https://www.geeksforgeeks.org/reactjs/next-js-file-conventions-route-js/)

Previous: [6.1 API Routes](01-api-routes.md) | [Chapter 6 home](README.md) | Next: [6.3 Building and Managing API Routes](03-building-and-managing-api-routes.md)
