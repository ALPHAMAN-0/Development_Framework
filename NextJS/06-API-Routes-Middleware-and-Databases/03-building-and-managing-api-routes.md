# 6.3 Building and Managing API Routes

> **In one line:** **Building an API** in Next.js means grouping endpoints by resource inside `app/api/`, reading the request body, checking it, and answering with the right **status code** and a clear error.

## Simple idea

A library puts books on shelves by subject, so anyone finds them fast. Put API routes in folders by resource the same way: everything about users in `api/users/`, everything about posts in `api/posts/`.

## Key points

- One folder per resource. `app/api/users/route.js` handles the whole list, and `app/api/users/[id]/route.js` handles one user (6.4). With a `src` folder, the path is `src/app/api/`.
- One file can export several methods, so one URL, `/api/users`, can list users (`GET`) and add a user (`POST`).
- Read a JSON body with `await request.json()`. It throws an error if the body is not valid JSON, so wrap it in `try...catch`.
- **Validate** every input on the server. Never trust what the browser sends.
- Send a matching **status code** with every answer, plus a small JSON error such as `{ error: 'Name is required' }`.
- Keep shared code (database, checks) in a `lib/` folder and import it into the routes.

## Folder structure

```text
app/
└── api/
    ├── hello/route.js       -> GET           /api/hello
    └── users/
        ├── route.js         -> GET, POST     /api/users
        └── [id]/route.js    -> GET, DELETE   /api/users/1
```

## Example: a small users API

```js
// app/api/users/route.js
const users = [{ id: 1, name: 'John' }, { id: 2, name: 'Alice' }]

export async function GET() {
  return Response.json(users)
}

export async function POST(request) {
  let body
  try {
    body = await request.json()
  } catch {
    return Response.json({ error: 'Invalid JSON' }, { status: 400 })
  }
  if (!body.name) {
    return Response.json({ error: 'Name is required' }, { status: 400 })
  }
  const user = { id: users.length + 1, name: body.name }
  users.push(user)
  return Response.json(user, { status: 201 })
}
```

Call it from a Client Component (or a tool like Postman):

```js
// app/users/page.js ('use client'), inside a click handler
await fetch('/api/users', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name: 'Riya' }),
})
```

Output: `GET /api/users` shows John and Alice. The POST answers `{"id":3,"name":"Riya"}` with status 201.

The array lives in memory, so it is lost when the server restarts, and in production a GET that reads nothing dynamic may be prerendered at build time. A real app saves to a database (6.9).

## Status codes to use

| Code | Meaning | When |
|---|---|---|
| 200 | OK | A normal successful answer (the default) |
| 201 | Created | A POST made a new item |
| 204 | No Content | Deleted, nothing to send back |
| 400 | Bad Request | Missing or wrong input |
| 401 / 403 | Unauthorized / Forbidden | Not logged in / logged in but not allowed |
| 404 | Not Found | No item with that id |
| 405 | Method Not Allowed | Next.js sends it when the method is not exported |
| 500 | Internal Server Error | Your code or the database failed |

## Remember for interviews

- Group routes by resource: `route.js` for the list, `[id]/route.js` for one item.
- A POST that creates returns **201**. Bad input returns **400**, not 500.
- Wrap `request.json()` and database calls in `try...catch`, and return a JSON error with a status.
- Do not send internal error details (stack traces, database messages) to the browser. Log them on the server.

---

Source: [Building and Managing API Routes in Next.js](https://www.geeksforgeeks.org/nextjs/building-and-managing-api-routes-in-next-js/)

Previous: [6.2 Route Handlers (route.js)](02-route-handlers.md) | [Chapter 6 home](README.md) | Next: [6.4 Dynamic API Routes](04-dynamic-api-routes.md)
