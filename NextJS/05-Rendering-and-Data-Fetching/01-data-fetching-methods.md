# 5.1 Data Fetching Methods: An Overview

> **In one line:** Next.js can get a page's data at **build time** (static), on **every request** (dynamic), at build time and **again after a set time** (revalidated), or **in the browser** after the page loads (client-side).

## Simple idea

A bakery. Bread baked in the morning is ready at once (static). A cake made after you order is fresh but slow (dynamic). Bread baked again every hour is fast and fairly fresh (revalidated). A smoothie you blend at your table is made in front of you (client-side).

## Key points

- In the App Router, a page can be an **async Server Component** (5.2). It calls `fetch()` with `await`. No special data function is needed.
- The **fetch options** pick the method: `cache: 'force-cache'`, `cache: 'no-store'` or `next: { revalidate: N }`.
- **Client-side fetching** runs in a **Client Component** (`'use client'`) with `useEffect` or a library like **SWR** (5.6).
- The three server methods send full HTML, so they help **SEO**. Client-side data is not in the first HTML.
- You can mix methods. Each page, and even each `fetch`, can choose its own.
- **Next.js 16 note:** `fetch` is **not cached by default** (since Next.js 15). Caching is opt-in: ask for it with `force-cache` or `revalidate`.

## The four methods side by side

| Method | When data is fetched | How (App Router) | Pages Router (older) name | Best for |
|---|---|---|---|---|
| **Static** | Once, at build time | `fetch(url, { cache: 'force-cache' })` | SSG, `getStaticProps` | Docs, marketing pages, catalogs |
| **Dynamic** | On every request | `fetch(url, { cache: 'no-store' })` | SSR, `getServerSideProps` | Dashboards, profiles, live reports |
| **Revalidated** | At build, then again after N seconds | `fetch(url, { next: { revalidate: 60 } })` | ISR, `revalidate` in `getStaticProps` | Blogs, news, product lists |
| **Client-side** | In the browser, after load | `useEffect` + `fetch`, or SWR | CSR | User-specific, interactive, real-time data |

```jsx
// app/page.js (Server Component: pick ONE option per fetch)
export default async function Page() {
  const res = await fetch('https://api.example.com/data', {
    cache: 'force-cache',          // static
    // cache: 'no-store',          // dynamic
    // next: { revalidate: 60 },   // revalidated every 60 seconds
  })
  const data = await res.json()
  return <h1>{data.title}</h1>
}
```

```jsx
// app/live/page.js
'use client' // needs useState and useEffect, which run in the browser
import { useEffect, useState } from 'react'

export default function Page() {
  const [data, setData] = useState(null)
  useEffect(() => {
    fetch('https://api.example.com/data').then((res) => res.json()).then(setData)
  }, [])
  return <h1>{data ? data.title : 'Loading...'}</h1>
}
```

## When to use each

- Same for everyone, rarely changes: **static** (5.3).
- Fresh on every visit, or depends on the user's cookies: **dynamic** (5.4).
- Mostly static, but updates now and then: **revalidated** (5.5).
- Changes while the user watches: **client-side** (5.6).

**Next.js 16 note:** new apps from `create-next-app` turn on **Cache Components**: data is dynamic by default, and you cache with the `'use cache'` directive plus `cacheLife()`. These notes use GfG's fetch-option model, which still works. To follow along, pick "customize settings" in `create-next-app` and answer **No** to Cache Components.

## Remember for interviews

- Static = build time. Dynamic = every request. Revalidated = cached, then refreshed after N seconds. Client-side = in the browser after load.
- The App Router has no `getStaticProps` or `getServerSideProps`. The `fetch` options, and the request data a page reads, decide how it renders.
- Since Next.js 15, `fetch` is not cached unless you ask for it.

---

Source: [Data Fetching Methods in Next.js](https://www.geeksforgeeks.org/reactjs/next-js-data-fetching-methods/)

[Chapter 5 home](README.md) | Next: [5.2 Server and Client Components](02-server-components.md)
