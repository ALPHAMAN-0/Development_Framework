# 5.11 Summary and Practice

## Quick summary

- Four ways to get data (5.1): **static** (`cache: 'force-cache'`, at build), **dynamic** (`cache: 'no-store'`, every request), **revalidated** (`next: { revalidate: N }`) and **client-side** (in the browser).
- `fetch` is **not cached by default** since Next.js 15. New apps with **Cache Components** cache with `'use cache'` plus `cacheLife()` instead of fetch options.
- Files in `app/` are **Server Components** by default (5.2): they can be `async`, fetch data, use secrets and add no JavaScript. `'use client'` makes a **Client Component** for state, effects, events and browser APIs.
- `'use client'` marks a **boundary**: its imports become client code too. Pass data down as serializable props, and Server Components as `children`.
- **SSG** (5.3): HTML made at build time. It is the App Router default when a page reads no request data. Build output `○` or `●`. Pages Router: `getStaticProps`.
- **SSR** (5.4): HTML made per request, caused by `no-store`, `cookies()`, `headers()` or `searchParams`. Build output `ƒ`. Pages Router: `getServerSideProps`.
- **ISR** (5.5): static pages with `revalidate`. The stale page is served while a new one is built in the background. On demand: `revalidatePath()` or `revalidateTag()`.
- **CSR** (5.6): `'use client'` plus `useEffect`, or **SWR** / **TanStack Query**. The data is not in the first HTML, so it is weak for SEO.
- Fetching from an API (5.7): async Server Component, `await fetch()`, check `res.ok`, add `loading.js` and `error.js`, use `Promise.all` for parallel requests.
- **`generateStaticParams`** (5.8) returns the `params` to prerender and replaces `getStaticPaths`. `dynamicParams = false` makes unlisted paths 404.
- `params`, `searchParams`, `cookies()`, `headers()` and `draftMode()` are **async**: always `await` them.
- **Server Actions** (5.9): `'use server'` functions called from `<form action>`. They get `FormData`, use POST, refresh data with `revalidatePath()`, and pair with `useActionState` for state and `pending`.
- **Draft Mode** (5.10): a `__prerender_bypass` cookie, set in a secret-protected Route Handler, lets editors see CMS drafts on static pages.

## Practice questions

1. `app/users/page.js` calls `fetch(url, { cache: 'no-store' })`. How is the page rendered?
   **Answer:** Dynamically (SSR). The data is fetched and the HTML is built on every request.
2. A blog post page must load fast and show edits within 10 minutes. What do you add?
   **Answer:** ISR: `export const revalidate = 600` in the page (or `next: { revalidate: 600 }` on the fetch). Visitors get the cached page, and it is rebuilt in the background at most every 10 minutes.
3. What is wrong? `app/counter.js` imports `useState` and uses it, and the file has nothing above the imports.
   **Answer:** It needs `'use client'` at the top. Files in `app/` are Server Components by default, and hooks do not work there.
4. True or false: a Client Component is rendered only in the browser.
   **Answer:** **False.** It is prerendered to HTML on the server for the first load, then hydrated in the browser.
5. Spot the bug: `export default async function Page({ params }) { const { slug } = params }`.
   **Answer:** `params` is a Promise since Next.js 15. Write `const { slug } = await params`.
6. `app/shop/[id]/page.js` returns ids 1, 2 and 3 from `generateStaticParams` and sets `export const dynamicParams = false`. What does `/shop/7` show?
   **Answer:** A **404** page. Only listed paths are served. With the default `true`, `/shop/7` would be built on its first visit.
7. Give the App Router way for `getStaticProps`, `getServerSideProps` and `getStaticPaths`.
   **Answer:** An async Server Component (static by default, or with `force-cache`). A Server Component with `cache: 'no-store'` or a request-time API. `generateStaticParams`.
8. A Server Action saves a comment, but the comment list on `/comments` does not change. What is missing?
   **Answer:** `revalidatePath('/comments')` inside the action, after saving. It tells Next.js to rebuild the cached page with the new data.
9. Why should a page that must rank in Google not load its main text in `useEffect`?
   **Answer:** `useEffect` runs only in the browser after hydration, so the text is not in the first HTML that crawlers read. Fetch it in a Server Component.
10. Spot the bug in an App Router page: `const { isEnabled } = draftMode()`.
    **Answer:** `draftMode()` is async. Write `const { isEnabled } = await draftMode()` inside an async Server Component.

---

Source: [Next.js Tutorial](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)

Previous: [5.10 Draft Mode](10-draft-mode.md) | [Chapter 5 home](README.md) | Next chapter: [Chapter 6: API Routes, Middleware and Databases](../06-API-Routes-Middleware-and-Databases/README.md)
