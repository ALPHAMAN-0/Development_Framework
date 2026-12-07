# 5.7 Fetching Data from an API

> **In one line:** To show API data on a page, make the page an **async Server Component**, `await fetch(url)`, turn the response into JSON, and render it.

## Simple idea

A shopkeeper orders stock. They call the supplier (the API), wait for the box (the response), unpack it (`res.json()`) and fill the shelf (the JSX). The customer only ever sees the full shelf.

## Key points

- Next.js extends the web **`fetch()`** API. Server Components call it directly with `async` / `await`.
- The fetch runs on the server, so API keys and the fetching code never reach the browser.
- `fetch` only fails on network errors. A 404 or 500 response still resolves, so check **`res.ok`** yourself.
- The same `fetch` (same URL and options) in many components of one render runs **once** (**memoization**). So each component can fetch what it needs.
- Start independent requests together with `Promise.all`, to avoid a slow chain of waits (a **waterfall**).
- Add `loading.js` for a loading screen (3.4) and `error.js` for failures (3.6).
- Do not call your own Route Handler (`/api/...`) from a Server Component: call the database or the outside API directly. Route Handlers are for Client Components and other apps ([Chapter 6](../06-API-Routes-Middleware-and-Databases/README.md)).

## Steps (from GfG)

1. `npx create-next-app@latest api-fetch-app`, then `cd api-fetch-app`.
2. Create `app/posts/page.js` (and, if you like, `app/posts/loading.js`).
3. Run `npm run dev` and open `http://localhost:3000/posts`.

```jsx
// app/posts/page.js
async function getPosts() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts')
  if (!res.ok) throw new Error('Failed to fetch posts') // shown by error.js
  return res.json()
}

export default async function Posts() {
  const posts = await getPosts()
  return (
    <main>
      <h1>Latest Posts</h1>
      <ol>
        {posts.slice(0, 10).map((post) => (
          <li key={post.id}>{post.title}</li>
        ))}
      </ol>
    </main>
  )
}
```

```jsx
// app/posts/loading.js
export default function Loading() {
  return <p>Loading posts...</p>
}
```

Output: the page shows "Latest Posts" and a numbered list of 10 post titles.

## Two requests at once

```jsx
// app/users/[id]/page.js
export default async function Page({ params }) {
  const { id } = await params
  const api = 'https://jsonplaceholder.typicode.com'
  const [user, posts] = await Promise.all([
    fetch(`${api}/users/${id}`).then((r) => r.json()),
    fetch(`${api}/posts?userId=${id}`).then((r) => r.json()),
  ])
  return <h1>{user.name} wrote {posts.length} posts</h1>
}
```

**Next.js 16 note:** GfG's `fetch` has no cache option. Since Next.js 15 that means "not cached", but the page is still prerendered once at `next build` if it reads no request data. Add `cache: 'no-store'` for fresh data on every request, or `next: { revalidate: 60 }` for ISR (5.1). With Cache Components on, put an uncached fetch under `<Suspense>` or a `loading.js`, or cache it with `'use cache'`.

## Remember for interviews

- Server Components fetch with plain `async` / `await`. No `useEffect` and no `getServerSideProps`.
- `fetch` does not throw on HTTP errors: check `res.ok`.
- Use `Promise.all` for independent requests. Identical `fetch` calls in one render are deduplicated.

---

Source: [Fetching data from API](https://www.geeksforgeeks.org/nextjs/next-js-data-fetching/)

Previous: [5.6 Client-Side Data Fetching (CSR)](06-client-side-data-fetching.md) | [Chapter 5 home](README.md) | Next: [5.8 generateStaticParams](08-generatestaticparams.md)
