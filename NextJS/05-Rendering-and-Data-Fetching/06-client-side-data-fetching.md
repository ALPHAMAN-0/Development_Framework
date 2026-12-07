# 5.6 Client-Side Data Fetching (CSR)

> **In one line:** **Client-side data fetching** gets data **in the browser, after the page loads**, inside a Client Component, with `useEffect` or a library like **SWR**.

## Simple idea

A restaurant seats you and gives you the table first (the page). Then you order, and the food comes a bit later (the data). You see your table at once, but you wait at your seat for the food.

## Key points

- It needs a **Client Component**: put `'use client'` at the top so hooks like `useState` and `useEffect` work.
- The first HTML shows the page shell and a **loading state**. The data comes later, and React updates the UI with no page reload.
- Good for **user-specific**, **interactive** or **often-changing** data: a live feed, a search box, a like count.
- Weak for **SEO**: the data is not in the first HTML. For content that must rank, fetch in a Server Component (5.3, 5.4).
- Never put secret keys in client code. Only `NEXT_PUBLIC_` variables reach the browser ([Chapter 7](../07-Authentication-and-Security/README.md)). When a secret is needed, call your own Route Handler ([Chapter 6](../06-API-Routes-Middleware-and-Databases/README.md)).
- Always handle three states: **loading**, **error** and **data**.

## With useEffect and fetch

```jsx
// app/posts/page.js
'use client' // needs useState and useEffect
import { useEffect, useState } from 'react'

export default function Posts() {
  const [posts, setPosts] = useState([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/posts')
      .then((res) => res.json())
      .then((data) => {
        setPosts(data.slice(0, 10))
        setLoading(false)
      })
  }, []) // [] = run once, after the first render

  if (loading) return <p>Loading posts...</p>
  return <ul>{posts.map((p) => <li key={p.id}>{p.title}</li>)}</ul>
}
```

Output: "Loading posts..." shows first, then 10 post titles appear.

## With SWR

**SWR** (stale-while-revalidate) is a hook library from Vercel, the team behind Next.js. It adds caching, removes duplicate requests and fetches again when you come back to the tab. Install it with `npm install swr`.

```jsx
// app/feed/page.js
'use client' // useSWR is a hook
import useSWR from 'swr'

const fetcher = (url) => fetch(url).then((res) => res.json())

export default function Feed() {
  const { data, error, isLoading } = useSWR('https://jsonplaceholder.typicode.com/posts', fetcher)
  if (isLoading) return <p>Loading...</p>
  if (error) return <p>Failed to load data</p>
  return <ul>{data.slice(0, 5).map((p) => <li key={p.id}>{p.title}</li>)}</ul>
}
```

**React Query**, now named **TanStack Query** (`useQuery`), does the same job.

**Next.js 16 note:** if a Client Component only needs server data once, the docs suggest a library-free way: fetch in the parent Server Component without `await`, pass the Promise as a prop, and read it in the Client Component with React's `use()` inside `<Suspense>`.

## Remember for interviews

- CSR data is fetched after hydration. It is not in the page source, so search engines may miss it.
- `useEffect` never runs on the server. A Client Component's first HTML shows only its starting state (for example "Loading...").
- Pages Router (older): the same `useEffect` or SWR code works in a `pages/` file. It was the CSR choice next to `getStaticProps` and `getServerSideProps`.

---

Source: [Client-Side Data Fetching in Next.js](https://www.geeksforgeeks.org/nextjs/client-side-data-fetching/)

Previous: [5.5 SSG, SSR and ISR in Practice](05-ssg-ssr-and-isr-in-practice.md) | [Chapter 5 home](README.md) | Next: [5.7 Fetching Data from an API](07-fetching-data-from-an-api.md)
