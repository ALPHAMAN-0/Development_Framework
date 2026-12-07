# 5.4 Server-Side Rendering (SSR)

> **In one line:** **Server-Side Rendering (SSR)** builds a page's HTML on the server **for every request**, so each visitor gets fresh content.

## Simple idea

A made-to-order sandwich shop. The cook makes your sandwich only after you order, with today's bread. It takes a little longer than grabbing a packed one, but it is always fresh and can be made just for you.

## Key points

- Flow: the browser asks for a page, the server fetches the data and builds the HTML, the browser shows it, then **hydrates** the interactive parts.
- In the App Router, a page becomes dynamic (SSR) when it:
  - fetches with `cache: 'no-store'`,
  - reads request data: `cookies()`, `headers()`, `searchParams` or `draftMode()`, or
  - sets `export const dynamic = 'force-dynamic'`.
- Full HTML is sent, so SSR is good for **SEO** and a fast first paint.
- The page can be **personal**, for example built from the user's login cookie.
- The cost: work on every request. It is slower than a static file and puts more load on the server.
- The build output marks these routes `ƒ (Dynamic)`. Add `loading.js` or `<Suspense>` to **stream** a quick first view while data loads (3.4).

## Example (from GfG)

```jsx
// app/users/page.js
export default async function Users() {
  const res = await fetch('https://jsonplaceholder.typicode.com/users', {
    cache: 'no-store', // fetch on every request = SSR
  })
  const users = await res.json()
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name} ({user.email})</li>
      ))}
    </ul>
  )
}
```

Output: `/users` shows 10 names with their emails, fetched fresh on each request.

Reading request data also makes a page dynamic:

```jsx
// app/search/page.js
import { cookies } from 'next/headers'

export default async function Search({ searchParams }) {
  const { q } = await searchParams // /search?q=next gives "next"
  const theme = (await cookies()).get('theme')?.value
  return <p>Results for {q} (theme: {theme ?? 'light'})</p>
}
```

**Next.js 16 note:** `params`, `searchParams`, `cookies()` and `headers()` are Promises (since Next.js 15), so always `await` them.

## Pages Router (older): getServerSideProps

```jsx
// pages/users.js (Pages Router)
export async function getServerSideProps(context) {
  const res = await fetch('https://jsonplaceholder.typicode.com/users')
  return { props: { users: await res.json() } }
}

export default function Users({ users }) {
  return <p>{users.length} users</p>
}
```

`getServerSideProps` runs on the server on every request. Its `context` has `params`, `query`, `req` and `res`.

## Remember for interviews

- SSR = HTML made per request: fresh, can be personal, SEO-friendly. SSG = HTML made once at build: fastest.
- `cache: 'no-store'` or any request-time API (`cookies()`, `headers()`, `searchParams`) switches an App Router page to dynamic rendering.
- SSR is not CSR. SSR sends HTML that already has the data. CSR (5.6) fetches the data in the browser after the page loads.

---

Source: [Server-Side Rendering in Next.js](https://www.geeksforgeeks.org/nextjs/what-is-ssr-in-nextjs/)

Previous: [5.3 Static Site Generation (SSG)](03-static-site-generation.md) | [Chapter 5 home](README.md) | Next: [5.5 SSG, SSR and ISR in Practice](05-ssg-ssr-and-isr-in-practice.md)
