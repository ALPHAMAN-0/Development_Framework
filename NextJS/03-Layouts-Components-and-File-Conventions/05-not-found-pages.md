# 3.5 Not-Found Pages (not-found.js)

> **In one line:** **`not-found.js`** is the UI Next.js shows when a URL matches no route, or when your code calls the **`notFound()`** function.

## Simple idea

You ask a librarian for a book the library does not have. Instead of silence, you get a polite card: "Sorry, we do not have this book. Try the main catalog." `not-found.js` is that card.

## Key points

- The **root `app/not-found.js`** handles every unmatched URL in the app, like `/abcd`.
- A **nested** `not-found.js` (for example `app/admin/not-found.js`) shows when `notFound()` is called inside that segment.
- Import `notFound` from `next/navigation`. Calling it stops rendering and shows the nearest `not-found.js`.
- `not-found.js` takes **no props**.
- It is a Server Component by default, so it can be `async` and fetch data. If you need hooks like `usePathname`, use a Client Component and fetch on the client.
- Status code: **404** if the response has not started streaming. After streaming starts, the status stays **200**, and Next.js adds a `noindex` meta tag so search engines skip the page.
- With no file of your own, Next.js shows a plain default 404 page.

## Example 1: custom 404 page

```jsx
// app/not-found.js
import Link from 'next/link'

export default function NotFound() {
  return (
    <div>
      <h2>Sorry! Looks like you are on a wrong page.</h2>
      <Link href="/">Go back to home</Link>
    </div>
  )
}
```

Output: `http://localhost:3000/abcd` shows this message and a link to the home page.

## Example 2: calling notFound()

GfG hides an admin page from users whose role is not `admin`:

```jsx
// app/admin/page.js
import { notFound } from 'next/navigation'

export default async function AdminPage({ searchParams }) {
  const { role } = await searchParams
  if (role !== 'admin') {
    notFound()
  }
  return <p>You are on admin page.</p>
}
```

Output: with an `app/admin/not-found.js` that says "not authorized", `/admin?role=user` shows that message. `/admin?role=admin` shows the page.

A common real use: `const post = await getPost(slug)`, then `if (!post) notFound()`.

**Next.js 16 note:** `searchParams` is a Promise, so await it (GfG reads `searchParams["role"]` directly). In GfG's async not-found example, `headers()` must be awaited too: `const headersList = await headers()`.

## Remember for interviews

- Unknown URL: root `app/not-found.js`. `notFound()` call: the nearest `not-found.js`.
- `notFound()` comes from `next/navigation`.
- In the Pages Router (older), the custom 404 page is `pages/404.js`.
- `global-not-found.js` (experimental) is one 404 page for apps with several root layouts.

---

Source: [Next JS File Conventions: not-found.js](https://www.geeksforgeeks.org/reactjs/next-js-file-conventions-not-found-js/)

Previous: [3.4 Loading UI (loading.js)](04-loading-ui.md) | [Chapter 3 home](README.md) | Next: [3.6 Custom Error Pages (error.js)](06-custom-error-pages.md)
