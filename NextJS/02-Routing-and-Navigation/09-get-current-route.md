# 2.9 Getting the Current Route

> **In one line:** The **`usePathname()`** hook from `next/navigation` returns the current URL path (like `/blog/hello`) inside a Client Component.

## Simple idea

A shopping mall map has a red dot that says "You are here". `usePathname()` is that dot for your app: it tells a component which page the user is on right now.

## Key points

- It works only in **Client Components**, so add `'use client'` at the top of the file.
- It returns a **string**, without the query string: on `/dashboard?v=2` it returns `'/dashboard'`.
- It updates by itself when the user moves to another page.
- Uses: highlight the **active link** in a menu, build breadcrumbs, or show something only on certain pages.
- A Server Component cannot read the current URL directly. A page uses its `params` and `searchParams` props instead (2.2).

## Which tool reads what

| You need | App Router | Pages Router (older), `next/router` |
|---|---|---|
| The path, e.g. `/blog/hello` | `usePathname()` | `router.asPath` (includes the query) |
| The query, e.g. `?page=2` | `useSearchParams()` | `router.query` |
| Dynamic values, e.g. `{ slug: 'hello' }` | `useParams()`, or `await params` in a page | `router.query` |
| The route pattern, e.g. `/blog/[slug]` | (not needed) | `router.pathname` |

## Example: show the current route

```jsx
// app/current-route/page.js
'use client'; // needed: usePathname is a client hook

import { usePathname } from 'next/navigation';

export default function CurrentRoute() {
  const pathname = usePathname();
  return (
    <main>
      <h1>Current Route</h1>
      <p>{pathname}</p>
    </main>
  );
}
```

Output: `http://localhost:3000/current-route` shows "Current Route" and "/current-route".

## Example: an active nav link

```jsx
// app/components/NavLink.js
'use client';

import Link from 'next/link';
import { usePathname } from 'next/navigation';

export default function NavLink({ href, children }) {
  const pathname = usePathname();
  const active = pathname === href;
  return (
    <Link href={href} style={{ fontWeight: active ? 'bold' : 'normal' }}>
      {children}
    </Link>
  );
}
```

Output: in a menu of `NavLink`s, the link for the current page is bold.

**Next.js 16 note:** if Cache Components is on (the `--yes` default, see 1.3), a Client Component that calls `usePathname()` or `useParams()` on a dynamic route (or `useSearchParams()` on any route) should be wrapped in `<Suspense>`, as in 2.4.

## Remember for interviews

- `usePathname()` = the path only, no `?query`. Use `useSearchParams()` for the query.
- All four App Router hooks (`useRouter`, `usePathname`, `useSearchParams`, `useParams`) come from **`next/navigation`** and need a Client Component.
- In the Pages Router, `router.pathname` is the pattern (`/post/[id]`) and `router.asPath` is the real URL (`/post/5?x=1`).

---

Source: [Get Current Route In Next.js](https://www.geeksforgeeks.org/nextjs/how-to-get-current-route-in-next-js/)

Previous: [2.8 Navigating in Code with useRouter](08-navigating-with-userouter.md) | [Chapter 2 home](README.md) | Next: [2.10 Redirects](10-redirects.md)
