# 6.1 API Routes

> **In one line:** **API routes** are server-side endpoints inside your Next.js app: a URL like `/api/hello` that runs code on the server and sends back data (usually JSON) instead of a page.

## Simple idea

A restaurant has a dining room (the pages) and a kitchen (the API). Guests never walk into the kitchen. The waiter takes the order, the kitchen cooks, and the waiter brings back the plate. API routes are a kitchen built into the same restaurant, so you do not need a second building (a separate Express server).

## Key points

- An API route runs **only on the server**. Its code never goes to the browser, so it can safely use secret keys and databases.
- It handles HTTP methods: **GET** (read), **POST** (create), **PUT/PATCH** (update) and **DELETE** (remove).
- In the **App Router**, an API route is a **Route Handler**: a `route.js` file, usually inside `app/api/`. Each folder is one part of the URL (6.2).
- In the **Pages Router (older)**, every file inside `pages/api/` is an endpoint.
- Square brackets make **dynamic API routes**: `app/api/users/[id]/route.js` answers `/api/users/1`, `/api/users/2` and so on (6.4).
- GfG returns data with `NextResponse.json()`. The Web standard `Response.json()` works the same (6.6).
- Common uses: login and sign-up, database CRUD, form handling, webhooks, and calling a third-party API without showing its key.

## Pages Router vs App Router

| | Pages Router (older) | App Router |
|---|---|---|
| File | `pages/api/hello.js` | `app/api/hello/route.js` |
| Export | one `default` function `handler(req, res)` | one named function per method: `GET`, `POST`... |
| Choosing the method | `if (req.method === 'POST')` | Next.js calls the matching export |
| Request and response | Node.js `req` and `res`: `res.status(200).json(...)` | Web `Request` and `Response`: `Response.json(...)` |
| Query and params | `req.query` | `request.nextUrl.searchParams`, `await params` |

```js
// pages/api/hello.js  (Pages Router, older)
export default function handler(req, res) {
  res.status(200).json({ hello: 'GeeksforGeeks' })
}
```

```js
// app/api/hello/route.js  (App Router)
export async function GET() {
  return Response.json({ hello: 'GeeksforGeeks' })
}
```

Output: both make `http://localhost:3000/api/hello` show `{"hello":"GeeksforGeeks"}`.

## Calling the API from a component

A Client Component can call the endpoint with `fetch` (or Axios). It needs `'use client'` because it uses state and an effect.

```jsx
// app/page.js
'use client'
import { useEffect, useState } from 'react'

export default function Home() {
  const [data, setData] = useState(null)

  useEffect(() => {
    fetch('/api/hello').then((res) => res.json()).then(setData)
  }, [])

  return <h1>{data ? data.hello : 'Loading...'}</h1>
}
```

**Next.js 16 note:** a **Server Component** should not call your own API route. It already runs on the server, so it should read the database or service directly. A call to your own route adds an extra HTTP trip, and it fails at build time, because no server is running then.

## Remember for interviews

- API routes make Next.js **full-stack**: the front end and the back end live in one project.
- `pages/api/*` uses `req`/`res` and one default export. `app/**/route.js` exports `GET`, `POST`... and returns a Web `Response`.
- New apps use `route.js`. You do not need both styles in one app.

---

Source: [API Routes in Next.js](https://www.geeksforgeeks.org/reactjs/how-to-use-next-js-api-routes/)

[Chapter 6 home](README.md) | Next: [6.2 Route Handlers (route.js)](02-route-handlers.md)
