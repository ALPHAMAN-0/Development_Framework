# 2.12 Summary and Practice

## Quick summary

- **File-based routing**: folders in `app/` are URL segments. A `page.js` makes a route visible, and a `route.js` makes an API endpoint.
- A **page** is the default export of `page.js`. It is a Server Component by default and gets `params` and `searchParams` (both **Promises**).
- Pages Router (older): every file in `pages/` is a page (`pages/index.js` is `/`), and API routes live in `pages/api/`.
- **Nested routes** come from nested folders. Each level needs its own `page.js`, and layouts nest the same way.
- **Dynamic segment** `[id]`: matches one segment. Read it with `await params` (server) or `useParams()` (client).
- **Catch-all** `[...slug]`: one or more segments as an array. `/docs` alone does not match `app/docs/[...slug]`.
- **Optional catch-all** `[[...slug]]`: zero or more segments. The base path matches too, with `slug` as `undefined`.
- Matching order: static routes first, then dynamic, then catch-all.
- **`<Link>`** from `next/link`: client-side navigation and prefetching (production only). No child `<a>` since Next.js 13.
- **`useRouter`** from `next/navigation` (Client Components): `push`, `replace`, `back`, `forward`, `refresh`, `prefetch`. `next/router` is the Pages Router.
- **`usePathname()`** gives the current path without the query. `useSearchParams()` gives the query. `useParams()` gives dynamic values.
- **Redirects**: `redirects()` in `next.config.js` (308 permanent, 307 temporary), `redirect()` / `permanentRedirect()` in server code, `NextResponse.redirect()` in proxy, `router.push()` in the browser.
- **i18n**: App Router uses `app/[lang]/`, dictionaries and a proxy that reads `Accept-Language`. The Pages Router has an `i18n` key in `next.config.js`.
- These notes assume **Cache Components** is off. If it is on, code that reads `params` (or URL hooks on dynamic routes) should sit inside `<Suspense>` or below `loading.js`.

## Practice questions

1. Which URL does each file make? `app/page.js`, `app/shop/page.js`, `app/shop/[id]/page.js`, `app/(admin)/users/page.js`.
   **Answer:** `/`, `/shop`, `/shop/anything` (one segment), and `/users` (the route group name is left out).
2. You have `app/blog/2024/post/page.js` but no other `page.js` under `blog`. What does `/blog/2024` show?
   **Answer:** A **404**. Middle folders without `page.js` are only path steps.
3. What is wrong with this page in Next.js 16?
   ```jsx
   export default function Post({ params }) {
     return <h1>{params.id}</h1>;
   }
   ```
   **Answer:** `params` is a **Promise**. Make the component `async` and write `const { id } = await params`.
4. For `app/docs/[...slug]/page.js`, what is `slug` on `/docs/a/b`? What happens on `/docs`?
   **Answer:** `['a', 'b']`. `/docs` gives a 404, because a catch-all needs at least one segment.
5. Same question for `app/docs/[[...slug]]/page.js`.
   **Answer:** `['a', 'b']` on `/docs/a/b`, and `undefined` on `/docs` (it matches).
6. Spot the bug: `import { useRouter } from 'next/router'` in `app/dashboard/page.js` with `'use client'` at the top.
   **Answer:** In the App Router, import `useRouter` from **`next/navigation`**. `next/router` is for the Pages Router only.
7. After a successful login, the user should go to `/dashboard`, and "Back" should not return to the login page. Which method?
   **Answer:** `router.replace('/dashboard')`. It does not add a history entry, unlike `push`.
8. True or false: `usePathname()` on `/search?q=next` returns `/search?q=next`.
   **Answer:** **False.** It returns `/search`. Read `q` with `useSearchParams().get('q')`.
9. You moved `/old-blog/:slug` to `/blog/:slug` for good. Write the redirect and name the status code.
   **Answer:** In `next.config.js`, `redirects()` returns `{ source: '/old-blog/:slug', destination: '/blog/:slug', permanent: true }`. Status **308**.
10. Why does `redirect()` inside a `try` block not work as expected?
    **Answer:** `redirect()` works by throwing a special error. The `catch` block swallows it, so call `redirect()` outside `try/catch`.

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)

Previous: [2.11 Internationalization (i18n) Routing](11-internationalization.md) | [Chapter 2 home](README.md) | Next chapter: [Chapter 3: Layouts, Components and File Conventions](../03-Layouts-Components-and-File-Conventions/README.md)
