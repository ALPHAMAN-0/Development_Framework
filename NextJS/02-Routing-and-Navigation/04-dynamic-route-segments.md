# 2.4 Dynamic Route Segments

> **In one line:** A **dynamic segment** is a folder name in square brackets, like `[id]`, that matches any value in that part of the URL and passes it to the page in **`params`**.

## Simple idea

A hotel does not draw a new plan for every room. It has one room plan, and the number on your key card decides which room opens. `[id]` is the number slot: one `page.js` serves `/post/1`, `/post/2` and `/post/my-article`.

## Key points

- Make one by wrapping a folder name in brackets: `app/post/[id]/page.js`. The name inside (`id`) becomes the key in `params`.
- Values are always **strings**, as typed in the URL.
- **`params` is a Promise** (since Next.js 15). In a Server Component: `const { id } = await params`.
- In a **Client Component**, use the **`useParams()`** hook from `next/navigation`, or React's `use(params)`.
- You can have several: `app/[categoryId]/[itemId]/page.js` gives `{ categoryId, itemId }`.
- `params` also reaches `layout.js`, `route.js` and `generateMetadata`.
- To build some pages ahead of time, list the values with **`generateStaticParams`** (see 5.8). For a value that does not exist, call `notFound()`.

| Route | URL | `params` |
|---|---|---|
| `app/post/[id]/page.js` | `/post/123` | `{ id: '123' }` |
| `app/post/[id]/page.js` | `/post/my-article` | `{ id: 'my-article' }` |
| `app/shop/[tag]/[item]/page.js` | `/shop/shoes/nike` | `{ tag: 'shoes', item: 'nike' }` |

## Example 1: Server Component (the default)

```jsx
// app/post/[id]/page.js
export default async function Post({ params }) {
  const { id } = await params;
  return <h1>Post: {id}</h1>;
}
```

Output: `/post/123` shows "Post: 123".

## Example 2: Client Component (GfG's version)

GfG reads the value with hooks. Hooks need a Client Component, so the file starts with `'use client'`:

```jsx
// app/route/[data]/page.js
'use client';
import { usePathname, useParams } from 'next/navigation';

export default function DynamicRoute() {
  const pathname = usePathname();
  const params = useParams();
  return (
    <div>
      <h2>Pathname: {pathname}</h2>
      <h2>Dynamic Parameter: {params.data}</h2>
    </div>
  );
}
```

Output: `/route/hello` shows "Pathname: /route/hello" and "Dynamic Parameter: hello".

**Correction:** after this code, GfG describes `useRouter()` fields (`pathname`, `query`, `asPath`). Those belong to `next/router` in the **Pages Router (older)**. In the App Router, use `usePathname()`, `useSearchParams()` and `useParams()`.

**Next.js 16 note:** these notes assume **Cache Components** is off (see 1.3). If you kept it on (the `--yes` default), code that reads `params` should sit below a `loading.js` file or inside `<Suspense>`, or the values should come from `generateStaticParams`. Otherwise Next.js reports a "blocking route" error.

## Remember for interviews

- `[id]` matches exactly **one** segment. For many segments use `[...slug]` (2.5) or `[[...slug]]` (2.6).
- Server Component: `await params`. Client Component: `useParams()`.
- In Next.js 14 and older, `params` was a plain object. Since 15 it is a Promise. This is a common upgrade question.

---

Source: [Next.js Dynamic Route Segments](https://www.geeksforgeeks.org/nextjs/next-js-dynamic-route-segments/)

Previous: [2.3 Nested Routes](03-nested-routes.md) | [Chapter 2 home](README.md) | Next: [2.5 Catch-All Routes](05-catch-all-routes.md)
