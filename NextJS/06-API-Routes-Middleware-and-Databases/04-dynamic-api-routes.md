# 6.4 Dynamic API Routes

> **In one line:** A **dynamic API route** puts a folder name in square brackets, like `[id]`, so one `route.js` answers many URLs and reads the changing part from **`params`**.

## Simple idea

A hotel has one front desk for all its rooms. You say "room 25", and the desk looks up room 25. Nobody builds a separate desk for each room. `[studentId]` is that front desk: one file, any student number.

## Key points

- `app/api/students/[studentId]/route.js` matches `/api/students/1`, `/api/students/25`, `/api/students/100` and so on.
- The handler gets the value from its second argument: `GET(request, { params })`, then `const { studentId } = await params`.
- `params` is a **Promise** in Next.js 15 and 16, so you must `await` it.
- Param values are always **strings**. Convert with `Number(id)` before you compare them with numbers.
- The same file can export `GET`, `PUT`, `PATCH` and `DELETE` for that one item.
- A **static** folder wins over a dynamic one: `api/students/top/route.js` answers `/api/students/top`, not `[studentId]`.

## Example (from GfG)

```js
// app/api/students/[studentId]/route.js
export async function GET(request, { params }) {
  const { studentId } = await params
  return Response.json({
    message: 'Student details fetched successfully',
    studentId,
  })
}
```

Output: `/api/students/25` shows `{"message":"Student details fetched successfully","studentId":"25"}`.

## Example: one item, with 404 and DELETE

```js
// app/api/users/[id]/route.js
const users = [{ id: 1, name: 'John' }, { id: 2, name: 'Alice' }]

export async function GET(request, { params }) {
  const { id } = await params
  const user = users.find((u) => u.id === Number(id))
  if (!user) return Response.json({ error: 'User not found' }, { status: 404 })
  return Response.json(user)
}

export async function DELETE(request, { params }) {
  const { id } = await params
  const index = users.findIndex((u) => u.id === Number(id))
  if (index === -1) return Response.json({ error: 'User not found' }, { status: 404 })
  users.splice(index, 1)
  return new Response(null, { status: 204 }) // 204 must have no body
}
```

## Kinds of dynamic segments

| Folder | Example URL | `params` (after `await`) |
|---|---|---|
| `api/users/[id]` | `/api/users/7` | `{ id: '7' }` |
| `api/shop/[tag]/[item]` | `/api/shop/1/2` | `{ tag: '1', item: '2' }` |
| `api/docs/[...slug]` (catch-all) | `/api/docs/a/b` | `{ slug: ['a', 'b'] }` |
| `api/docs/[[...slug]]` (optional catch-all) | `/api/docs` | `{ slug: undefined }` |

The catch-all `[...slug]` does not match `/api/docs` itself. The optional one, `[[...slug]]`, does. Auth.js uses a catch-all, `app/api/auth/[...nextauth]/route.js`, to answer every `/api/auth/*` URL (see [Chapter 7](../07-Authentication-and-Security/README.md)).

**Pages Router (older):** `pages/api/post/[pid].js` reads the value with `const { pid } = req.query`. There it is a plain object, not a Promise.

## Remember for interviews

- Square brackets = dynamic segment. `[...x]` = catch-all. `[[...x]]` = optional catch-all.
- In a Route Handler, params come from the second argument and must be awaited: `const { id } = await params`.
- Params are strings. Return **404** when the item does not exist.
- Static routes beat dynamic routes, and dynamic routes beat catch-all routes.

---

Source: [Dynamic API Routes in Next.js](https://www.geeksforgeeks.org/reactjs/next-js-dynamic-api-routes/)

Previous: [6.3 Building and Managing API Routes](03-building-and-managing-api-routes.md) | [Chapter 6 home](README.md) | Next: [6.5 NextRequest](05-nextrequest.md)
