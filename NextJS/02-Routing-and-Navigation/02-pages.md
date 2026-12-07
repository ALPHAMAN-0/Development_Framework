# 2.2 Pages

> **In one line:** A **page** is the UI for one route. In the App Router it is the default export of a `page.js` file. In the **Pages Router (older)**, every file inside `pages/` is a page.

## Simple idea

A street has many shops, and each shop window faces one address. A page is the shop window for one URL: whoever walks to that address sees that window.

## Key points

- A page is a React component that is the **default export** of `page.js` (also `.jsx` or `.tsx`).
- Pages are **Server Components** by default. They can be `async` and fetch data directly. Add `'use client'` only if the page needs state, effects or browser events.
- A page gets two props: **`params`** (dynamic values from the URL) and **`searchParams`** (the query string). Both are **Promises**, so you `await` them.
- A folder without a `page.js` is not visitable. A page is always the last part (the **leaf**) of its route.
- GfG's three kinds of routes: **static pages**, **dynamic pages** (a name in square brackets) and **API routes** (`pages/api/...` in the Pages Router, `route.js` in the App Router).

## Pages Router (older) vs App Router

| What | Pages Router (older) | App Router |
|---|---|---|
| Home page `/` | `pages/index.js` | `app/page.js` |
| Static page `/gfg` | `pages/gfg.js` | `app/gfg/page.js` |
| Dynamic page `/users/1` | `pages/users/[user].js` | `app/users/[user]/page.js` |
| API `/api/hello` | `pages/api/hello.js` | `app/api/hello/route.js` |
| Build-time data | `getStaticProps` | An async Server Component with `fetch` |

## Example: a static page

```jsx
// app/gfg/page.js
export default function GfgPage() {
  return <div>Welcome to the GFG Page!</div>;
}
```

Output: `/gfg` shows "Welcome to the GFG Page!". To see it in production mode, run `npm run build`, then `npm start`. The build output marks this route `○` (Static), because it has no dynamic data.

## Example: a dynamic page that shows its route

GfG makes `pages/route/[gfg].js` and prints `useRouter().asPath` (from `next/router`, Pages Router only). In the App Router, read the value from `params`:

```jsx
// app/route/[gfg]/page.js
export default async function DynamicPage({ params, searchParams }) {
  const { gfg } = await params;
  const { tab } = await searchParams;
  return (
    <div>
      <h1>GeeksforGeeks</h1>
      <p>Current route: /route/{gfg}</p>
      <p>Tab: {tab ?? 'none'}</p>
    </div>
  );
}
```

Output: `/route/123?tab=info` shows "Current route: /route/123" and "Tab: info".

**Correction:** GfG's second example calls `usePathname()` inside a `pages/` file and calls it an App Router API. `usePathname` belongs to `next/navigation` and is meant for Client Components in the App Router (2.9). A Server Component page should use `params` instead.

## Remember for interviews

- `pages/about.js` and `app/about/page.js` both give `/about`. Only the second is the App Router.
- In the App Router, other files in a route folder (like `Button.js`) are **not** pages. In the Pages Router, every file in `pages/` becomes a page.
- `params` and `searchParams` are Promises in Next.js 15 and 16: `await` them in a Server Component, or use `useParams()` / `useSearchParams()` in a Client Component.

---

Source: [Next.js Pages](https://www.geeksforgeeks.org/nextjs/nextjs-pages/)

Previous: [2.1 Routing Basics](01-routing-basics.md) | [Chapter 2 home](README.md) | Next: [2.3 Nested Routes](03-nested-routes.md)
