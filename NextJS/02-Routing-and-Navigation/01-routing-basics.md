# 2.1 Routing Basics

> **In one line:** Next.js uses **file-based routing**: the folders inside `app/` become URL paths, and a `page.js` file makes a path visible to users.

## Simple idea

Think of a big office building. The address "floor users, room about" leads you to one room. In Next.js the folder tree is the building map: `app/users/about/` is that room, and nobody has to keep a separate list of rooms at the front desk.

## Key points

- No routing library (like React Router) is needed. The file system is the router.
- Each **folder** is one **route segment** (one part of the URL). The `app/` folder itself is the root `/`.
- A **`page.js`** file gives a segment its UI and makes it public. A **`route.js`** file makes it an API endpoint instead.
- Move between pages with the **`<Link>`** component (2.7). Change pages in code with **`useRouter`**, and read the path with **`usePathname`**. Both hooks come from `next/navigation` (2.8, 2.9).
- The App Router also has advanced patterns: **route groups**, **parallel routes** and **intercepting routes** (see [Chapter 3](../03-Layouts-Components-and-File-Conventions/README.md)).

## Types of routes

| Type | File | URL |
|---|---|---|
| Static | `app/page.js` | `/` |
| Nested | `app/users/about/page.js` | `/users/about` (2.3) |
| Dynamic | `app/users/[id]/page.js` | `/users/1`, `/users/abc` (2.4) |
| Catch-all | `app/docs/[...slug]/page.js` | `/docs/a`, `/docs/a/b` (2.5) |
| Optional catch-all | `app/docs/[[...slug]]/page.js` | `/docs`, `/docs/a/b` (2.6) |
| Route handler | `app/api/hello/route.js` | `/api/hello` (returns JSON) |
| Route group | `app/(marketing)/about/page.js` | `/about` (the group name is left out) |
| Parallel routes | `app/dashboard/@team/page.js` | A named slot, shown at the same time as other slots in `/dashboard` |
| Intercepting route | `app/feed/(..)photo/[id]/page.js` | Opens `/photo/1` as a modal over `/feed` |

## Example

GfG builds a home page that links to three routes:

```jsx
// app/page.js
import Link from 'next/link';

export default function Home() {
  return (
    <ul>
      <li><Link href="/users">Users</Link></li>
      <li><Link href="/users/about">About Users</Link></li>
      <li><Link href="/users/1">User with id 1</Link></li>
    </ul>
  );
}
```

```jsx
// app/users/[id]/page.js
export default async function UserPage({ params }) {
  const { id } = await params;
  return <h1>User with id {id}</h1>;
}
```

```js
// app/api/hello/route.js
import { NextResponse } from 'next/server';

export async function GET() {
  return NextResponse.json({ message: 'Hello World' });
}
```

Output: `/users/1` shows "User with id 1". `/api/hello` returns `{"message":"Hello World"}`. Add `app/users/page.js` and `app/users/about/page.js` for the other two links.

## Where routing helps

- Landing pages and static sites (static routes).
- Blogs with categories and posts (nested and dynamic routes).
- Shops with one page per product (dynamic routes).
- Dashboards with several panels (layouts and parallel routes).
- Full-stack apps (route handlers), with fast moves between pages thanks to prefetching.

## Remember for interviews

- A folder alone is not a route. It needs a `page.js` (UI) or a `route.js` (API).
- `page.js` and `route.js` cannot sit in the same folder.
- In the App Router, navigation hooks come from **`next/navigation`**. `next/router` is the Pages Router (older).
- `params` is a **Promise** since Next.js 15, so write `const { id } = await params`.

---

Source: [Routing in Next.js](https://www.geeksforgeeks.org/reactjs/next-js-routing/)

[Chapter 2 home](README.md) | Next: [2.2 Pages](02-pages.md)
